# EverTerm Support

To report a problem or ask a question, open an issue: https://github.com/bingq/EverTerm/issues

## How to report a problem

1. Search the existing issues first. Your problem may already be reported.
2. Open a new issue and choose the bug report template.
3. Include:
   - EverTerm version (EverTerm > About EverTerm)
   - macOS version (Apple menu > About This Mac)
   - What you did, what you expected, and what happened
   - Steps to reproduce the problem, if you can
4. Before you attach a file or paste output, check it. Session history can contain passwords, keys, tokens, or private text. Remove anything private.

## FAQ

**Why does macOS ask about Apple Music, Desktop, Documents, or other folders?**
Programs you run in EverTerm, such as Claude Code, may look through your home folder. macOS asks on their behalf. EverTerm itself does not open these folders. Click Don't Allow if you do not need that program to use the folder. Click Allow if you do.

**The connection dropped. How do I reconnect?**
Press ⌘R. EverTerm runs the saved `ssh`, `et`, or `mosh` command again in the same session. If the session has ended, ⌘R opens a new session in the same folder and runs the saved command.

**How do I get back to my Claude Code session?**
After reconnecting, press ⌘R again at the remote prompt. EverTerm types the command that resumes the Claude Code session that was running in that tab and presses Enter. ⌃⌘R types the same command without pressing Enter, so you can check it first.

**Where is my session history saved?**
Sessions are saved in `~/Library/Application Support/EverTerm/sessions/`. Each session has three files: `output.raw` (all output), `output.txt` (the same text without colors or cursor codes), and `meta.json` (command, folder, times, exit code). To open the folder, choose Shell > Show Session Logs in Finder (⇧⌘L).

**How do I search my history?**
Type in the box at the top of the sidebar. It matches session names and folders, and from three characters on also the saved output of past sessions in the History section. Double-click a past session to open it again. In Terminal you can also run: `grep -r "text" ~/Library/Application\ Support/EverTerm/sessions/*/output.txt`

**The screen looks wrong after a full-screen program.**
Choose Shell > Reset Terminal (⌥⌘R). This clears stuck terminal modes. Text that was already drawn in the wrong character set stays until it is redrawn.

**How do I see the shell history from before EverTerm started?**
Hold ⇧ and scroll up in a full-screen app, or press ⇧⌘H. The history is read-only. Press Esc, scroll down past the end, or type to go back.
