# SmartIDE downloads

Installers and the auto-update feed for SmartIDE. Source code and the licence signer are kept private.

## What is SmartIDE?

SmartIDE is a compact desktop coding workspace for Windows, macOS and Linux: a small IDE — project tree, editor, terminal and git panel — plus a floating assistant that opens over any app with one shortcut. It is built for hands-on work: the assistant reads your repository, edits files with backups, waits for your approval before it runs commands, and every change can be undone. What you get:

- **Answers beside your code, not in a browser tab.** One shortcut summons the overlay; ask about a screenshot or your selection and the reply streams in place, without switching windows.
- **Review-first repository chat.** The chat agent scans the whole project, edits files with backups (Undo), and asks before it runs anything on your machine. Nothing touches your disk silently.
- **Parallel work that stays reversible.** Up to two background agents run in isolated git worktrees; each run shows its own diff, and you merge it into your branch or discard it with one click.
- **A second pair of eyes in one link.** Share the live workspace and a guest joins from a browser — editing the same files, with the project downloadable as a zip. Sessions last fifteen minutes and allow up to eight guests.
- **Your credentials stay yours.** API keys are encrypted with the OS keychain (DPAPI on Windows) on the machine that saved them. Enterprise Claude seats without API keys work through the installed Claude Code CLI.
- **Skills attach themselves.** Repository chat and background runs pick up matching `SKILL.md` files from `~/.claude/skills`, `~/.agents/skills` and the open project, so a repo's own release-note rules or review checklist apply automatically.
- **One price.** Free for three months, then $20 once per machine, activated offline.

## How SmartIDE differs

|  | **SmartIDE** | **Heavyweight agentic IDE** (e.g. Antigravity) | **Editor + AI plugin** (e.g. VS Code + Copilot) |
| --- | --- | --- | --- |
| Everyday shape | Floating overlay on one shortcut, plus a compact IDE | Full IDE built around long autonomous sessions | Your existing editor with a chat sidebar |
| Who checks the work | You, as it happens: commands wait for approval, edits are undoable | The agent runs to completion, then verifies in a browser | You accept suggestions one at a time |
| Parallel agents | Up to two runs in isolated git worktrees; per-run diff, merge or discard | Agent manager for long missions (varies by vendor) | No built-in worktree isolation |
| Second pair of eyes | One link: a guest joins in a browser, edits land on your disk | Account-based collaboration | Extension-dependent |
| Credentials | Keys encrypted on-device, or a Claude subscription seat via Claude Code CLI | Vendor account | Vendor account |
| Model choice | Anthropic, OpenRouter fallback, Qoder CLI, Claude CLI | Vendor-selected | Vendor-selected |
| Price | 3-month trial, then $20 once per machine | Plan-dependent | Subscription per seat |

**Why that is better for hands-on work:** you review every step instead of auditing an unattended run — approvals before commands, Undo on edits, and a diff/merge/discard decision per background run. **Why it wins for enterprise seats:** the Claude CLI provider runs on a subscription seat with no API key, and your keys never leave the machine. **Why the price is different:** one $20 licence per machine instead of a per-seat subscription.

## What's new in 0.1.24

- Claude subscription seats: a new **Claude CLI** provider runs the floating assistant through the Claude Code CLI signed in with your Claude subscription, so enterprise seats without API keys work. API-key environment variables are stripped for the call so the seat login wins.
- Skills attach automatically: repository chat and background runs discover `SKILL.md` files from `~/.claude/skills`, `~/.agents/skills` and the open project, and attach up to two that match your request — a repo's own release-note rules or a code-review checklist, for example. Type `/skill-name` to force one in.

## Demo

[![SmartIDE demo: the floating overlay answers, then a plan runs with two parallel agents while the floating monitor shows pause and per-command approvals](docs/media/smartide-demo.gif)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)

The preview above plays inline (silent). **[Watch the 2-minute walkthrough with voice-over (MP4)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)** — one real take, recorded on Windows; to keep a copy, [download the MP4](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.24/smartide-demo.mp4).

The walkthrough shows the whole loop: press one shortcut and the answer streams into a floating panel beside your editor; open a small IDE with a project tree, editor, terminal and git panel; ask the repository chat to summarize the code; hand it a plan and watch two agents work in parallel while a floating monitor shows each step and lets you pause, approve or stop it; start a live session and have a second laptop join over a one-time link, edit the same files and download the project as a zip; and the licence card — 3 months free, then $20 once, verified offline. API keys stay encrypted on the machine that saved them.

### Why this instead of Antigravity?

They are different tools.

Antigravity is a heavyweight agentic IDE. It plans and executes long autonomous coding sessions and verifies its work in a browser. That is the right shape for shipping a feature while you do something else.

SmartIDE is deliberately smaller. One shortcut opens a floating assistant beside your editor, the repo chat reads your code, asks before it runs commands and makes every edit undoable, a one-link live session brings in a second pair of eyes, and your API keys never leave your machine.

Use Antigravity for long unattended runs; keep SmartIDE for the changes you want to review as they happen.

**Windows:** download [SmartIDE-Setup.exe](https://github.com/mahi80/smartide-downloads/releases/latest/download/SmartIDE-Setup.exe) and run it. SmartScreen may warn once because the build is not code-signed — choose **More info → Run anyway**.

macOS DMGs and Ubuntu AppImage/deb files are attached to each release.

The app checks this repository for new versions at launch and every six hours. Windows installs updates in the background and applies them on restart; macOS/Linux open the release page.

## Licence

SmartIDE is free for a 3-month trial. After that, enter a licence key in the app (Settings → Licence). A key costs $20, is bound to one machine, and is activated offline. Send the Machine ID shown in the app to get a key.
