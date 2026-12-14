# SmartIDE downloads

Installers and the auto-update feed for SmartIDE. Source code and the licence signer are kept private.

SmartIDE is a compact desktop coding workspace for Windows, macOS and Linux: a small IDE with a project tree, editor, terminal and git panel, a floating assistant overlay summoned with one shortcut, repository chat that reads your code and asks for approval before every edit, parallel plan runs in isolated worktrees, and a live session another machine can join from one link. API keys stay encrypted on the machine that saved them.

## What's new in 0.1.23

- Auto-merge: a finished run, or a completed plan, can now be merged back into your current branch with one click in the Runs panel. SmartIDE checkpoints the work, merges with a merge commit, removes the run's worktrees and branches, and leaves your branch untouched if the merge conflicts.
- Remote sessions: on Windows the floating overlay now stays visible inside Remote Desktop sessions, so whoever is remoting in sees it instead of clicking an invisible window that steals focus and keystrokes.
- Click-through is remembered: the overlay's mouse mode survives restarts and has a toggle in Settings → Overlay window (Interactive / Click-through). Ctrl+Alt+M still toggles it anywhere.

## Demo

[![SmartIDE demo: the floating overlay answers, then a plan runs with two parallel agents while the floating monitor shows pause and per-command approvals](docs/media/smartide-demo.gif)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)

The preview above plays inline (silent). **[Watch the 2-minute walkthrough with voice-over (MP4)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)** — one real take, recorded on Windows; to keep a copy, [download the MP4](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.23/smartide-demo.mp4).

The walkthrough shows the whole loop: press one shortcut and the answer streams into a floating panel beside your editor; open a small IDE with a project tree, editor, terminal and git panel; ask the repository chat to summarize the code; hand it a plan and watch two agents work in parallel while a floating monitor shows each step and lets you pause, approve or stop it; start a live session and have a second laptop join over a one-time link, edit the same files and download the project as a zip; and the licence card — 3 months free, then $20 once, verified offline. API keys stay encrypted on the machine that saved them.

### Why this instead of Antigravity?

They are different tools. Antigravity is a heavyweight agentic IDE: it plans and executes long autonomous coding sessions and verifies its work in a browser — great for shipping a feature unattended. SmartIDE is deliberately smaller: one shortcut opens a floating assistant beside your editor, the repo chat asks for approval before every edit, a one-link session brings in a second pair of eyes, and your API keys never leave your machine. Use Antigravity for long unattended runs; reach for SmartIDE for hands-on work.

**Windows:** download [SmartIDE-Setup.exe](https://github.com/mahi80/smartide-downloads/releases/latest/download/SmartIDE-Setup.exe) and run it. SmartScreen may warn once because the build is not code-signed — choose **More info → Run anyway**.

macOS DMGs and Ubuntu AppImage/deb files are attached to each release.

The app checks this repository for new versions at launch and every six hours. Windows installs updates in the background and applies them on restart; macOS/Linux open the release page.

## Licence

SmartIDE is free for a 3-month trial. After that, enter a licence key in the app (Settings → Licence). A key costs $20, is bound to one machine, and is activated offline. Send the Machine ID shown in the app to get a key.
