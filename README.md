# AI Project Center for Windows

**Let AI code. Keep a way back.**

AI Project Center finds your AI coding projects across Windows folders, saves and restores snapshots of them, and frees the space that build folders and caches eat up.

- **Find:** size, last work time, live CPU/RAM and the ChatGPT, Gemini and Claude chats linked to each project (chats are listed after you turn on reading AI tool records)
- **Protect:** save snapshots and restore them into a new folder. Recovery is always free.
- **Clean up safely:** build output and dependencies go to a quarantine you can restore from first. Folders that contain files tracked by Git are refused, and nothing in quarantine is deleted for good without your confirmation. Shared developer caches (such as the npm cache) are emptied right away after you confirm.

Your projects, snapshots and code stay on your PC and are never uploaded, and the free app needs no account. The app uses the internet only for license checks, update checks, and the optional news feed and community. See the [privacy policy](https://ai-project-center.pages.dev/privacy).

## Download

Get the latest Windows installer (x64) from [Releases](https://github.com/netburg710-sudo/AI-Project-Center-Releases/releases/latest) or the [official website](https://ai-project-center.pages.dev). The installer is not code-signed yet, so Windows SmartScreen may show a warning. SHA-256 checksums are in each release note.

**Using 0.2.0 or older? Please update.** In some projects, such as Git worktrees, those versions could move build folders that contain files tracked by Git, and 0.2.0 deletes quarantined folders after 14 days by default.

## Free and PRO

The free app has no time limit. A 7-day PRO trial starts the first time you use the app, no card needed. Reinstalling does not restart it. PRO adds automatic snapshots when AI work is detected, scheduled snapshots, one-click and automatic cleanup, developer cache cleanup and file-content comparison: [Get PRO on Gumroad](https://netburg.gumroad.com/l/zalowf) (US$14.99, one-time, 30-day money-back guarantee). [Terms](https://ai-project-center.pages.dev/terms) · [Refunds](https://ai-project-center.pages.dev/refund)

This repository contains installers and release notes only. Source code and user data are not included.

Seller: JPwork (Jinpyo Hong, Republic of Korea) · Support: netburg710@gmail.com

Claude, Claude Code, Codex, ChatGPT and Gemini are trademarks of their owners. AI Project Center is not affiliated with Anthropic, OpenAI or Google.
