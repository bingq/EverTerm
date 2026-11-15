# EverTerm Privacy Policy

Effective date: November 15, 2026

## Summary

EverTerm collects no data. It has no accounts, no analytics, no crash reporting, and no advertising. The app sends nothing to anyone. Your session history and settings stay on your Mac.

## What EverTerm collects and sends

EverTerm does not collect, store on any server, or send any personal data. The app does not contact any server of its own.

Commands you run in EverTerm work the same as in any terminal. For example, `ssh` connects to the host you name. That traffic goes between you and that host. EverTerm does not read or copy it anywhere except the local session history described below.

## Where your data is stored

EverTerm keeps two kinds of data on your Mac:

- **Session history.** For each session, EverTerm saves the raw terminal output, a plain text copy, and details such as the command, the folder, the start and end times, and the exit code. These files are in the EverTerm folder under `~/Library/Application Support/EverTerm/sessions/`. In the App Store edition, this folder is inside the app's container under `~/Library/Containers/`.
- **Settings.** Preferences, and the folder access you grant in the App Store edition, are stored in the app's preferences on your Mac.

You can open, copy, search, or delete these files at any time in Finder. Shell > Show Session Logs in Finder opens the session folder.

## Access to protected folders

macOS protects some folders, such as Music, Desktop, Documents, Downloads, external drives, network drives, and Photos. When a program you run in EverTerm opens one of these, macOS asks you first. For example, Claude Code may ask for your Music library when it looks through your home folder.

The question comes from macOS on behalf of that program. EverTerm itself does not open these folders. Your answer is yours to choose. Choosing "Don't Allow" is fine unless you need that program to use the folder.

## File access in the App Store edition

The App Store edition runs in the macOS App Sandbox. At first launch, EverTerm asks once for access to your files so that your shell and the programs in it can work. You can change this at any time:

- Shell > Remove File Access removes every folder grant. The next launch asks again.
- Shell > Grant Folder Access lets you grant one folder at a time.

## Children

EverTerm does not knowingly collect any information from anyone, including children.

## Changes

If this policy changes, the owner will update this page and the effective date.

## Contact

Questions about this policy: open an issue at https://github.com/bingq/EverTerm/issues.
