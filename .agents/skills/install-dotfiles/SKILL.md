---
name: install-dotfiles
description: Install, refresh, or verify this checkout's Starship prompt, terminal fonts, Ghostty settings, and T3 Code or Clash Verge Rev themes on Windows (including WSL), Linux, or macOS.
---

# Install dotfiles

Use the [repository README](../../../README.md) for commands and app-specific
paths. Resolve the checkout from this skill's directory and run the appropriate
sections from the repository root. Read the tracked files before applying them.

## Select the targets

- **Windows includes WSL.** For a Windows terminal setup, configure native
  PowerShell 7 and the user's WSL development shell unless the user explicitly
  narrows the scope. Inspect `wsl.exe --list --verbose`. Use the named distro or
  the default user distro, skipping managed environments such as `docker-desktop`.
  If only one user distro exists, use it even if Docker is the default. If none
  exists, finish native setup and report the missing distro. Resolve ambiguous
  choices with the user.
- **Linux and macOS** use the actual interactive shell. Check the account shell,
  startup files, existing prompt hooks and overrides. Use the terminal host for
  fonts, including when the shell runs remotely.
- Apply only requested components. For a general setup, install the prompt and
  font, then configure the supported apps already in use. A theme request alone
  doesn't require installing a terminal or modifying WSL.

## Apply and verify

1. Inspect installed binaries, architecture, PATH, font families, active terminal
   profiles and existing files before writing. Back up changed files outside
   Git. Preserve unrelated settings. Skip matching links and hooks. Inspect
   conflicting files or dangling links before replacing them.
2. **Windows** — follow [Windows and WSL](../../../README.md#windows-and-wsl).
   Resolve `$PROFILE` from the user's PowerShell 7. Point `STARSHIP_CONFIG`
   at this checkout. Select the installed font by its Windows family name for
   PowerShell and every Windows Terminal entry for the selected distro.
3. **WSL and native Linux** — follow [Linux](../../../README.md#linux) and
   [Bash and Zsh](../../../README.md#bash-and-zsh). In WSL run as the distro
   user, verify the checkout path with `wslpath`, and install a Linux binary.
   Share the TOML with Windows. Skip Linux font installation when Windows
   Terminal renders the text.
4. **macOS** — follow [macOS](../../../README.md#macos) and the shell setup.
   Keep the macOS-only Ghostty settings off Linux.
5. For [optional apps](../../../README.md#optional-apps), publish T3's theme on
   its environment host. Prefer Clash's theme UI while connected. Never replace
   the full `verge.yaml`, import the theme as a subscription, or interrupt an
   active tunnel to apply colors.
6. Start a fresh interactive shell in each target. Verify the executable, config
   path, prompt hook and Git branch in this checkout. Check the terminal profile
   font separately. Recheck T3 with `t3 theme show` and compare Clash's saved
   theme and unrelated settings against the backup without printing private data.

Report the configured hosts, paths, backups, skipped components and tests.
Distinguish shell output from visual verification in the actual terminal.
