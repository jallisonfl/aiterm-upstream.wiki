# Releases and Versioning

Releases are **tags**, never branches. Push a tag and CI builds and publishes it.

| Tag | Cut from | Release |
|---|---|---|
| `nightly-YYYYMMDD` | `5lime-dev` | pre-release "Nightly YYYY-MM-DD" |
| `vX.Y.Z-alpha.N` | `5lime-dev` | pre-release |
| `vX.Y.Z-beta.N` | `release/X.Y` | pre-release |
| `vX.Y.Z` | `main` | release, marked *latest* |

## Day to day
Work lands directly on `5lime-dev`, one commit per feature, pushed as you go. Every push builds and keeps a 7-day artifact.

```bash
scripts/nightly.sh          # end of day: tag tonight's nightly from 5lime-dev
```
If nobody runs it, CI tags one at 23:40 America/New_York whenever `5lime-dev` moved.

## Staging a version
```bash
scripts/release.sh alpha 0.12.0   # v0.12.0-alpha.N from 5lime-dev
scripts/release.sh beta  0.12.0   # v0.12.0-beta.N from release/0.12 (created from 5lime-dev if missing)
scripts/release.sh final 0.12.0   # merges into main, tags v0.12.0, marked latest
```
Each bumps the version in `Cargo.toml`, `Cargo.lock`, `tauri.conf.json`, and `package.json`, commits, tags, and pushes.

`main` moves only when a final is cut.
