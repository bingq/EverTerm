# EverTerm

EverTerm is a terminal for macOS that never loses your history.

Your shell output is saved on your Mac as it arrives. If the remote host goes away, your scrollback stays on screen. The last screen of a full-screen program, such as Claude Code or vim, is kept above the prompt after the program exits.

## Features

- **Local scrollback that survives remote drops.** Output is saved on your Mac, so a lost connection does not erase what you saw.
- **Saved screens of full-screen apps.** When Claude Code or vim exits, the screen it showed stays in the scrollback.
- **Session sidebar.** Live and ended sessions in one list. Dots show running, dropped, and ended sessions. Past sessions are listed by day under History, where you can reopen, pin, export, or search them.
- **⌘R reconnect.** After a dropped connection, runs the saved `ssh`, `et`, or `mosh` command again in the same session. Press ⌘R again at the remote prompt to resume the Claude Code session that was running there.
- **Restored after a restart.** Quit, update, or restart your Mac: your tabs, their history, and their logs come back.
- **Session logs.** Every session is saved as raw output and plain text. Open them with Shell > Show Session Logs in Finder (⇧⌘L).

## Download

[Download EverTerm for Mac](https://github.com/bingq/EverTerm/releases/latest) (Apple silicon and Intel). Signed and notarized, so it opens without the "unidentified developer" warning. Unzip it and move EverTerm to your Applications folder.

## Requirements

- macOS 13 (Ventura) or later.

## Links

- [Download](https://bingq.github.io/EverTerm/)
- [Support](https://bingq.github.io/EverTerm/support.html) and [SUPPORT.md](SUPPORT.md)
- [Privacy](https://bingq.github.io/EverTerm/privacy.html) and [PRIVACY.md](PRIVACY.md)
- [Report a problem or ask a question](https://github.com/bingq/EverTerm/issues)

## License

EverTerm is free to download and use. Source code is not public.
