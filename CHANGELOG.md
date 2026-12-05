# Changelog

## 0.2.3

- **The header shows the PR7-UN mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.2.2

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.2.1

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.2.0

PR7-UN runs on Linux (PR7-OS):
- **The programs the menu shows**: apt packages that put a program in it, and Flatpak apps (yours and the system's);
  "Show system components" adds every package you installed yourself. PR7-OS's own packages and Plasma are system
  components.
- **Uninstalling asks apt first.** apt also removes what depends on a package: PR7-UN asks it what it would take
  (`apt-get -s remove`), lists those in the confirmation, and refuses when it would take Plasma, PR7-OS or an essential
  part of the system with it. Your password is asked once (pkexec); your own Flatpak apps need none.
- **Leftovers in Linux's places**: the settings apt keeps in /etc after a remove (purged with dpkg), a Flatpak app's data
  (~/.var/app), folders named after the program in ~/.config, ~/.local/share, ~/.cache and hidden ones in your home.
  Your own folders (Pictures, Documents ...) are never leftovers; anything another program also goes by is shown,
  never ticked.
Nothing changes on Windows.

## 0.1.2

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.1.1

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.1.0

- First release: uninstalls programs and their leftovers, the way Revo Uninstaller does.
- The installed programs (Windows' three lists), details, search; updates and components hidden.
- Uninstall with the program's own uninstaller, waiting for its whole process tree.
- Leftovers in Safe / Moderate / Advanced: shared and protected things never ticked; folders to the Recycle Bin,
  registry keys backed up first and restorable.
- Batch uninstall, quiet where the uninstaller allows; leftovers shown for review at the end.
- OBSIDIAN and AURORA finishes; Check for Updates.
