# SmartIDE downloads

Installers and the auto-update feed for SmartIDE. Source code and the licence signer are kept private.

## Demo

[![SmartIDE answering in the floating overlay while the IDE sits behind](docs/media/smartide-demo.gif)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)

**[Watch the 2-minute walkthrough with voice-over (MP4)](https://cdn.jsdelivr.net/gh/mahi80/smartide-downloads@main/docs/media/smartide-demo.mp4)** — one real take, recorded on Windows. It opens in the browser player with sound; to keep a copy, [download the MP4](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.19/smartide-demo.mp4).

The walkthrough shows the whole loop: one shortcut answers in a floating panel that is excluded from screen capture; a small IDE with a project tree, editor, terminal and git panel; repository chat over your own code; a live session that a second laptop joins over a one-time link to edit the same files and download the project as a zip; and the licence card. API keys stay encrypted on the machine that saved them.

### Why this instead of Antigravity?

They are different tools. Antigravity is a heavyweight agentic IDE: it plans and executes long autonomous coding sessions and verifies its work in a browser — great for shipping a feature unattended. SmartIDE is deliberately smaller, an interview copilot built for performing live: the overlay stays out of screen sharing, the repo chat asks for approval before every edit, a one-link session brings in a second pair of eyes, and your API keys never leave your machine. Use Antigravity to build the project; use SmartIDE in the interview.

**Windows:** download [SmartIDE-Setup.exe](https://github.com/mahi80/smartide-downloads/releases/latest/download/SmartIDE-Setup.exe) and run it. SmartScreen may warn once because the build is not code-signed — choose **More info → Run anyway**.

macOS DMGs and Ubuntu AppImage/deb files are attached to each release.

The app checks this repository for new versions at launch and every six hours. Windows installs updates in the background and applies them on restart; macOS/Linux open the release page.

## Licence

SmartIDE is free for a 3-month trial. After that, enter a licence key in the app (Settings → Licence). A key costs $20, is bound to one machine, and is activated offline. Send the Machine ID shown in the app to get a key.
