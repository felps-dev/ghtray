# GH Tray — Claude Instructions

## Onboarding
1. Read `PROGRESS.md` — current phase, next step, known issues
2. Read `IDEA.md` — full spec, architecture, PR lifecycle model, phased plan
3. Check `docs/` for detailed notes on completed phases

## Workflow
- Start every session by reading `PROGRESS.md`
- End every session by updating `PROGRESS.md`
- Document phase-specific findings in `docs/phaseN-*.md`
- Only touch `IDEA.md` if the plan diverges from what's written there
- **User tests the app** — never launch the binary yourself, just build
- Always run `cargo clippy --workspace --all-targets -- -D warnings` and `cargo fmt --all -- --check` before committing

## Stack
- Rust + Tauri v2 (system tray app, no dock icon)
- Frontend: HTML/CSS/JS in webview (settings window only)
- Tray popup: **native OS menu** (not webview)
- Data: `gh api graphql` subprocess calls (no direct OAuth)
- State: `~/Library/Application Support/ghtray/ghtray-state.json`
- Config: `~/Library/Application Support/ghtray/ghtray-config.json`

## Key Decisions
- Single GraphQL query with 4 aliased searches, plus 2 more (`assigned`, `assignedMerged`) when `include_assigned_prs` is on
- Assigned PRs (authored by someone else, e.g. a bot) get **no section of their own** — they are categorized exactly like authored PRs (`categorize_all` dedup order: review request → authored → assigned → reviewed-by-me → merged)
- `latestReviews` over `reviews` (deduplicated per reviewer)
- Dedup PRs by node ID across search results
- `@me` in search queries (no need to pass username)
- Repo filter uses **block-list** (`blocked_repos`) so new repos show by default; **org-level** block (`blocked_orgs`) mutes an entire owner incl. future repos
- `set_activation_policy(Accessory)` hides dock icon on macOS
- Settings window close is intercepted → hides instead of killing app
- `tauri-plugin-single-instance` prevents concurrent instances
- Badge count is **configurable** — user picks which sections count (`badge_buckets` in config)
- Section display order is **user-controlled** — drag & drop in settings (`bucket_order` in config)
- Notification sound uses `afplay /System/Library/Sounds/Glass.aiff` (tauri-plugin-notification `.sound()` is unreliable on macOS)
- `save_settings` uses a single `SaveSettingsPayload` struct (avoids Tauri's arg limit)
- gh CLI status is exposed in settings with a "Try Again" button; tray shows `✗` when gh is broken

## Building & Running
```
cargo build                    # build workspace
cargo clippy --workspace --all-targets -- -D warnings  # lint check
cargo fmt --all -- --check     # format check
target/debug/ghtray            # user runs manually to test
```

## CI/CD
- `.github/workflows/ci.yml` — runs on push to `main` + PRs: fmt, clippy, check, test
- `.github/workflows/release.yml` — triggers on GitHub Release: builds macOS aarch64 + x86_64 .dmg via `tauri-apps/tauri-action`
- To release: `gh release create v0.x.x --title "GH Tray v0.x.x" --generate-notes`

## Config Fields (AppConfig)
| Field | Type | Default | Description |
|---|---|---|---|
| `poll_interval_secs` | u64 | 120 | Polling interval (min 30) |
| `merged_window_days` | i64 | 7 | How far back to show merged PRs |
| `blocked_repos` | HashSet<String> | empty | Individual repos to hide (block-list) |
| `blocked_orgs` | HashSet<String> | empty | Whole orgs to hide — mutes current AND future repos under the owner |
| `notifications_enabled` | bool | true | Desktop notifications (master switch) |
| `notification_sound` | bool | true | Play sound with notifications (master switch) |
| `notification_sound_path` | String | empty | System sound name (e.g. "Pop") or file path (empty = Glass.aiff) |
| `hidden_buckets` | HashSet<String> | empty | Sections to hide from tray |
| `badge_buckets` | HashSet<String> | needs_your_review, returned_to_you | Sections that count in badge |
| `notify_buckets` | HashSet<String> | the 4 notifiable buckets | Buckets that fire desktop notifications |
| `sound_buckets` | HashSet<String> | the 4 notifiable buckets | Buckets that play a sound when notified |
| `bucket_order` | Vec<String> | empty (uses default) | Custom section display order |
| `bucket_sort` | HashMap<String,String> | empty (updated_desc) | Per-bucket sort key |
| `bucket_hidden_statuses` | HashMap<String,HashSet<String>> | empty (show all) | Per-bucket hidden PR statuses ("open"/"draft") — filters tray, badge, and notifications |
| `max_pr_age_days` | u64 | 0 | Hide PRs older than X days (0 = no limit) |
| `include_assigned_prs` | bool | true | Track PRs assigned to me (not authored by me) through the same sections as my own PRs |
| `gh_cli_path` | String | empty | Custom path to gh binary (empty = auto-detect) |

## Project Structure
```
IDEA.md                            — spec (source of truth)
PROGRESS.md                        — progress tracker (read first, update last)
docs/phase1-data-exploration.md    — API findings
Cargo.toml                         — workspace root
crates/ghtray-core/
  src/lib.rs                       — pub modules
  src/models.rs                    — GraphQL types, Bucket enum, CategorizedPr
  src/github.rs                    — fetch, categorize, filter, diff, avatars
  src/config.rs                    — AppConfig (poll, repos, buckets, badge, order)
  src/state.rs                     — AppState persistence
  src/logging.rs                   — Error logging to file
src-tauri/
  Cargo.toml                       — tauri app deps
  tauri.conf.json                  — app config (tray icon, no windows)
  capabilities/default.json        — permissions
  icons/tray.png, icon.png         — placeholder icons
  src/lib.rs                       — tray setup, menu builder, polling, settings commands
  src/main.rs                      — entry point (calls lib::run)
ui/
  settings.html                    — settings window (org/repo tree, bucket reorder, gh status)
.github/workflows/
  ci.yml                           — CI: fmt + clippy + check + test
  release.yml                      — Release: macOS binary builds
```

## Known Issues / Future Work
- Bot accounts (cursor, graphite-app) appear in `latestReviews` — need filtering strategy
- Very old PRs (years) clutter results — consider staleness cutoff
- `mergeable` field unreliable on first query (GitHub computes lazily)
- Pagination beyond 50 PRs per bucket not yet implemented
- Native menu lacks rich formatting — webview popup is the path for richer UI
- macOS-only for now — Linux/Windows support would need CI matrix expansion
