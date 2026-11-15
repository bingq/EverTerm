# EverTerm

EverTerm is a terminal for macOS that never loses your history.

Your shell output is saved on your Mac as it arrives. If the remote host goes away, your scrollback stays on screen. The last screen of a full-screen program, such as Claude Code or vim, is kept above the prompt after the program exits.

## Features

- **Local scrollback that survives remote drops.** Output is saved on your Mac, so a lost connection does not erase what you saw.
- **Saved screens of full-screen apps.** When Claude Code or vim exits, the screen it showed stays in the scrollback.
- **Session sidebar.** Live and ended sessions in one list. Dots show running, dropped, and ended sessions.
- **⌘R reconnect.** After a dropped connection, runs the saved `ssh`, `et`, or `mosh` command again in the same session.
- **⌃⌘R resume.** Types the saved `claude --resume` command at the prompt, without pressing Enter.
- **Session logs.** Every session is saved as raw output and plain text. Open them with Shell > Show Session Logs in Finder (⇧⌘L).

## Editions

| Edition | Status |
|---|---|
| Mac App Store | Coming soon. Runs in the macOS App Sandbox. Asks once for access to your files at first launch. |
| Direct download | Coming soon. Signed and notarized, so it opens without the "unidentified developer" warning. |

## Requirements

- macOS 13 (Ventura) or later.

## Links

- [Download](https://bingq.github.io/EverTerm/)
- [Support](https://bingq.github.io/EverTerm/support.html) and [SUPPORT.md](SUPPORT.md)
- [Privacy](https://bingq.github.io/EverTerm/privacy.html) and [PRIVACY.md](PRIVACY.md)
- [Report a problem or ask a question](https://github.com/bingq/EverTerm/issues)

## License

EverTerm is free to download and use. Source code is not public.
