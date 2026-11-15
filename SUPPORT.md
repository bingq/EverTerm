# EverTerm Support

To report a problem or ask a question, open an issue: https://github.com/bingq/EverTerm/issues

## How to report a problem

1. Search the existing issues first. Your problem may already be reported.
2. Open a new issue and choose the bug report template.
3. Include:
   - Edition: App Store or direct download
   - EverTerm version (EverTerm > About EverTerm)
   - macOS version (Apple menu > About This Mac)
   - What you did, what you expected, and what happened
   - Steps to reproduce the problem, if you can
4. Before you attach a file or paste output, check it. Session history can contain passwords, keys, tokens, or private text. Remove anything private.

## FAQ

**What is the setup dialog at first launch?**
This applies to the App Store edition. EverTerm asks once for access to your files so that your shell and the programs in it can work. Click Continue, then click Grant Access in the Apple window. This gives the shell the same file access that Terminal has. You can change this later with Shell > Remove File Access.

**Why does macOS ask about Apple Music, Desktop, Documents, or other folders?**
Programs you run in EverTerm, such as Claude Code, may look through your home folder. macOS asks on their behalf. EverTerm itself does not open these folders. Click Don't Allow if you do not need that program to use the folder. Click Allow if you do.

**How do I remove file access?**
In the App Store edition, choose Shell > Remove File Access. The next launch asks for access again.

**The connection dropped. How do I reconnect?**
Press ⌘R. EverTerm runs the saved `ssh`, `et`, or `mosh` command again in the same session. If the session has ended, ⌘R opens a new session in the same folder and runs the saved command. The first time, EverTerm shows the command before it runs.

**How do I get back to my Claude Code session?**
Press ⌃⌘R. EverTerm types the saved `claude --resume` command at the prompt without pressing Enter. Press Enter when you are ready.

**Where is my session history saved?**
In the direct download edition, sessions are saved in `~/Library/Application Support/EverTerm/sessions/`. In the App Store edition, they are saved in the app's container under `~/Library/Containers/`. Each session has three files: `output.raw` (all output), `output.txt` (the same text without colors or cursor codes), and `meta.json` (command, folder, times, exit code). To open the folder, choose Shell > Show Session Logs in Finder (⇧⌘L).

**How do I search my history?**
In Terminal, run: `grep -r "text" ~/Library/Application\ Support/EverTerm/sessions/*/output.txt` (direct download edition). Adjust the path for the App Store edition.

**The screen looks wrong after a full-screen program.**
Choose Shell > Reset Terminal (⌥⌘R). This clears stuck terminal modes. Text that was already drawn in the wrong character set stays until it is redrawn.

**How do I see the shell history from before EverTerm started?**
Hold ⇧ and scroll up in a full-screen app, or press ⇧⌘H. The history is read-only. Press Esc, scroll down past the end, or type to go back.
