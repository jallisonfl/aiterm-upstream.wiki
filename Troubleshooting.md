# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Diffs or transcripts stop refreshing in a big workspace | inotify watch limit | raise `fs.inotify.max_user_watches` (see [[Install]]) |
| OpenCode sessions missing from the sidebar | `sqlite3` binary not installed | `apt install sqlite3` / `dnf install sqlite` |
| Vite overlay "Failed to resolve import" after a pull | new npm package | `npm install` |
| `tsc` fails on a missing module after a pull | same | `npm install` |
| Phone says "working" forever on a brought-in agent | it's parked on an approval dialog | answer it on the desktop or from the phone's permission card |
| Remote access off after relaunch | it's off by default and on-disk config only writes once enabled | Settings → Remote access → Turn on |
| Local-model session resumes with "Invalid API Key" | provider mismatch on resume (fixed in 0.11) | update; the recorded provider is restored |
| Desktop sluggish with hundreds of sessions | sidebar renders every row | keep the recent window (default 80); "Show all" is the slow path |
| `cargo test` flakes when run in parallel | some tests set `HOME` | `-- --test-threads=1` |
