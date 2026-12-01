# EverTerm

EverTerm is a terminal for Mac. Every line stays on your Mac, even when the remote machine goes away.

Easy session management · Press ⌘R to reconnect and resume Claude Code · Scroll back inside full-screen apps · Tabs come back after a restart

## Why I built it

I work on remote machines all day, often with Claude Code running for hours. One day the connection dropped in the middle of a long Claude session. My terminal went blank: the scrollback was gone, mouse and keyboard modes were stuck, and I could not see what Claude had done or get back to it easily.

I wanted a terminal that keeps everything on my own Mac, whatever happens on the other end, and that gets me back to work with one key. EverTerm is that terminal.

## What it does

### Your history stays

- **Saved as it arrives.** Every byte of output is saved on your Mac, so a dropped connection, a crash or a reboot of the remote host does not erase what you saw.
- **History even inside full-screen apps.** Claude Code and vim take over the whole window and hide the scrollback. In EverTerm the scroll bar still works: drag it, Shift + scroll, or press ⇧⌘H to see the shell history and everything the app has shown so far. You can select and copy across screens.
- **The last screen is kept.** When a full-screen app exits or its connection drops, the screen it showed stays above the prompt instead of disappearing.

### Sessions you can manage

- **A sidebar of sessions.** Running tabs and tabs waiting to reconnect under Sessions, finished ones under Ended. Coloured dots show which is which, and names follow what runs in each tab, such as Claude Code's task title. Rename any tab.
- **Restored after a restart.** Quit, update EverTerm or restart your Mac: your tabs, their history and their logs come back, in the same windows.
- **Several windows.** Move a tab to another window, or open a new one with ⌘N.
- **Session logs.** Each session is also saved as raw output and plain text, easy to search with `grep`. Shell > Show Session Logs in Finder (⇧⌘L) opens them.

### Back to work with one key

- **⌘R reconnects.** After a dropped connection, ⌘R runs the same `ssh`, `et` or `mosh` command again in the same tab, with the old output still above.
- **⌘R again resumes Claude Code.** At the remote prompt, a second ⌘R types the command that resumes the Claude Code session that was running in that tab, so you are back in the same conversation. EverTerm will not open one conversation in two tabs at once.
- **Stuck terminal fixed.** If a program leaves the mouse or keyboard in a strange mode when it dies, EverTerm switches it back, so Ctrl-C works and the prompt stays clean. Shell > Reset Terminal (⌥⌘R) does it by hand.

### Small things

- Cmd + click opens links, including long ones wrapped across lines.
- Choose the font and size in Settings; View > Bigger and Smaller.
- Bold text gets a soft accent colour (View > Color Bold Text).

## Download

[Download EverTerm for Mac](https://bingq.github.io/EverTerm/EverTerm-1.0.1.zip) (Apple silicon and Intel). Signed and notarized, so it opens without the "unidentified developer" warning. Unzip it and move EverTerm to your Applications folder.

## Requirements

- macOS 13 (Ventura) or later.

## Links

- [Download](https://bingq.github.io/EverTerm/)
- [Support](https://bingq.github.io/EverTerm/support.html) and [SUPPORT.md](SUPPORT.md)
- [Privacy](https://bingq.github.io/EverTerm/privacy.html) and [PRIVACY.md](PRIVACY.md)
- [Report a problem or ask a question](https://github.com/bingq/EverTerm/issues)

## License

EverTerm is free to download and use. Source code is not public.
