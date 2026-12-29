# skilled

skilled is a macOS app (Windows beta) for the skills and commands of coding agents (Claude Code, Codex, OpenCode, GitHub Copilot, Antigravity): see them all in one place, switch them on and off, copy them between projects, and let **Doctor** check them.

This repository holds the releases. The source code is private.

## Install

### macOS

1. Download `skilled_<version>_universal.dmg` from the [latest release](https://github.com/Bitmil-Solutions/skilled-releases/releases/latest) (Apple Silicon and Intel).
2. Open the `.dmg` and drag **skilled** into **Applications**.
3. Open skilled. The app is not signed by Apple yet, so the first time macOS says **“skilled” Not Opened**. Click **Done**, then **System Settings → Privacy & Security**, scroll down to “skilled was blocked…”, click **Open Anyway** and confirm. You do this once.

   Or, instead of step 3, run this once in Terminal:

   ```bash
   xattr -dr com.apple.quarantine /Applications/skilled.app
   ```

Later versions install themselves: skilled checks for a new release when it starts and offers **Install and restart**.

### Windows (beta)

The Windows build is a beta: it has not been tested on a real Windows machine yet, and it does not update itself, so install each new version over the old one.

1. Download `skilled_<version>_x64-setup.exe` from the [latest release](https://github.com/Bitmil-Solutions/skilled-releases/releases/latest).
2. Run it. The installer is not signed, so Windows shows **Windows protected your PC**: click **More info → Run anyway**. It installs for your user only, no admin rights needed.

## Doctor

Open **Doctor** in the sidebar. It scans every scope and lists what needs attention: duplicate skills, missing or invalid names and descriptions, folders without a `SKILL.md`, skills you edited locally, skills with an update upstream, and which skills cost the most context. Most findings have a fix button.

## Tell us how it went

After your first Doctor run, please [open a Doctor report](https://github.com/Bitmil-Solutions/skilled-releases/issues/new?template=doctor-report.yml). It takes two minutes: what Doctor found, what was noise, and whether macOS or Windows blocked the install. Issues here are public, so leave out private paths and skill contents.
