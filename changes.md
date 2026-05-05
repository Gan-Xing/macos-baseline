# changes

更新时间：2026-05-05

这个文件只记录公开 baseline 的变更原因。真正的版本历史也由 Git commit 保存。

| Date | Change | Reason |
| --- | --- | --- |
| 2026-03-19 | Split the monolithic baseline into public and private repos | Separate public sharing from private machine state |
| 2026-03-19 | Standardized the name to `macos baseline` | Cover MacBook and Mac mini under one baseline |
| 2026-03-19 | Kept `Chrome Dev`, `The Unarchiver`, and `IINA` as defaults | These are the user's actual long-term defaults |
| 2026-03-19 | Kept `Windows App` in the baseline | It is used for remote Windows desktop access |
| 2026-03-19 | Excluded `Keka` and `VLC` from the baseline | The user prefers `The Unarchiver` and `IINA` |
| 2026-04-09 | Added `ffmpeg` to the baseline | System-level media processing is useful for terminal workflows and AI automation |
| 2026-04-11 | Added `Claude app` and reaffirmed `Codex app` as core AI tools | They are now considered necessary daily tools in the baseline |
| 2026-05-05 | Added `LibreOffice` to the baseline | `soffice` is useful for batch document conversion, PDF export, and layout verification from the terminal |
