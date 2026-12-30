<h1 align="center">SmartIDE</h1>
<p align="center"><strong>Write your first program. Run it. See what changed.</strong><br>
A desktop code editor with Python output, a terminal and an optional AI assistant beside your work.</p>

<p align="center">
  <a href="https://github.com/mahi80/smartide-downloads/releases/latest/download/SmartIDE-Setup.exe"><img src="demo/windows.svg" width="190" alt="Download SmartIDE for Windows"></a>
  <a href="#downloads"><img src="demo/mac.svg" width="158" alt="Choose a macOS download"></a>
  <a href="#downloads"><img src="demo/linux.svg" width="158" alt="Choose a Linux download"></a>
</p>
<p align="center"><a href="#your-first-project">Beginner walkthrough</a> · <a href="#feature-tour">Feature tour</a> · <a href="#pricing">Pricing</a> · <a href="https://github.com/mahi80/smartide-downloads/releases/latest">Latest release</a></p>

## Your first project

**Watch the 3:31 walkthrough:** Build a lunch bill calculator in four lines of Python. Follow each click as you split ₹1,200 between four friends, then change the group to six and run it again.

https://github.com/user-attachments/assets/0f4bf118-a3eb-4d73-89fc-7c08a056a00f

[Download the video (MP4)](demo/lunch-split.mp4?raw=true) · [English captions](demo/lunch-split.vtt) · [Open the finished example](sample/split.py)

Start with SmartIDE and Python 3 installed. The video shows Windows. No AI key, Git account or terminal commands are needed for this exercise.

1. Open SmartIDE. Click **Hide** next to **Terminal** and leave **Output** visible.
2. Click **Add Project → New project**. Name it `LunchSplit` and use the Desktop location. Uncheck **Initialize Git repository**, leave **Copy to GitHub** off and click **Create project**.
3. Click line 1 in **untitled.py**. Copy these four lines together and paste them into the editor:

```python
bill = 1200
people = 4
share = bill / people
print(f"Each person pays Rs {share:.2f}")
```

4. Click **Save** beside **Run**. Choose **Desktop → LunchSplit**, enter `split.py` and click **Save**.
5. Click **Run**. Under **Output**, look for `Each person pays Rs 300.00`.
6. Double-click the `4` on line 2 and type `6`. Click **Save**, then **Run**. You should now see `Each person pays Rs 200.00`.

![SmartIDE shows the saved calculator and the result for six friends in Output](demo/result.png)

**If you get stuck:** Press **Esc** to dismiss a typing suggestion. If only part of the program runs, click once in the editor to clear any selection, then click **Run**. If Python isn't found, install Python 3 and restart SmartIDE.

## Downloads

These installers are for **[v0.1.106](https://github.com/mahi80/smartide-downloads/releases/tag/v0.1.106)**. For newer builds, check the **[latest release](https://github.com/mahi80/smartide-downloads/releases/latest)**.

| Computer | Installer |
| --- | --- |
| Windows, 64-bit | [Windows setup (.exe)](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.106/SmartIDE-Setup.exe) |
| Mac with Apple silicon (M series) | [Apple silicon (.dmg)](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.106/SmartIDE-0.1.106-arm64.dmg) |
| Mac with Intel processor | [Intel Mac (.dmg)](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.106/SmartIDE-0.1.106-x64.dmg) |
| Ubuntu, 64-bit Intel or AMD | [Ubuntu package (.deb)](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.106/SmartIDE-0.1.106-amd64.deb) |
| Other Linux, 64-bit Intel or AMD | [Linux AppImage](https://github.com/mahi80/smartide-downloads/releases/download/v0.1.106/SmartIDE-0.1.106-x86_64.AppImage) |

On a Mac, check **Apple menu → About This Mac** for the chip or processor. The Windows installer for this version is unsigned and the Mac builds are not notarized. Your system may warn or block installation. Follow your device's security policy.

## Feature tour

https://github.com/user-attachments/assets/0a0a1d85-05fd-458e-b6af-f6ebecdbf8cd

[Download the 86-second tour](demo/smartide-demo.mp4?raw=true) · Recorded on v0.1.25, so some controls have moved.

- **Plan with Maya.** Describe what you want to build, review the design and decide how you'll know it works before starting implementation.
- **Work beside your code.** Ask the assistant to explain a file or suggest a change. Review edits and undo them when needed.
- **Undo a whole step.** Each change lands as a checkpoint that lists the files it touched, so you can roll the step back in one click.
- **See what a change breaks.** Open the code graph to follow imports, check a file's blast radius and export the result as a knowledge bundle.
- **Run QA before you ship.** QA mode drives the app in a separate copy of your project and reports what it actually saw, with screenshots.
- **Try alternatives.** Run tasks in separate Git workspaces and compare the changes before merging.
- **Invite a collaborator.** Start a Live session and choose when the invitation expires. Share only with people you trust to access your project.

## Pricing

**90 days free with v0.1.106, then US$20 once per machine.** AI provider usage is separate. You can complete the calculator without connecting a provider.

Already have a key? Open **Settings → Licence**, paste your key and activate it offline. To request a key, share the Machine ID shown there privately with the seller. Never post a Machine ID, licence key or payment details in a public issue.
