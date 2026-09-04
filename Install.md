# Install

Every build is on the [Releases page](https://github.com/jallisonfl/aiterm-upstream/releases). Pick a channel:

| Channel | Tag looks like | What it is |
|---|---|---|
| **Stable** | `v0.11.0` | Marked *latest*. Cut from `main`. |
| **Beta** | `v0.11.0-beta.2` | Release candidate; fixes only. |
| **Alpha** | `v0.11.0-alpha.1` | Feature-complete snapshot of development. |
| **Nightly** | `nightly-20260904` | That day's development branch, published every evening. |

Each release ships:

- `aiterm_<ver>_amd64.AppImage`: make it executable and run it, no install.
- `aiterm_<ver>_amd64.deb`: Debian / Ubuntu.
- `aiterm-<ver>-1.x86_64.rpm`: Fedora / RHEL.
- `aiterm-phone-<tag>.apk`: the Android phone app (see [[Phone]]).

## After installing

aiterm drives the real CLIs and reads their state from disk. Install and sign in to the ones you use:

| Engine | Where aiterm reads |
|---|---|
| Claude Code | `~/.claude/` |
| Codex | `~/.codex/` |
| Grok | `~/.grok/` |
| OpenCode | `~/.local/share/opencode/opencode.db` (needs the `sqlite3` binary) |
| Antigravity | `agy` on `PATH` |

An engine that isn't installed simply isn't offered.

## Large workspaces

Diffs, transcript tailing, and the changes ledger use inotify watches. A big tree can exhaust the default limit. If things stop refreshing, raise it once:

```
# /etc/sysctl.d/60-inotify-aiterm.conf
fs.inotify.max_user_watches=524288
fs.inotify.max_user_instances=1024
```
then `sudo sysctl --system`.
