# dotfiles

Personal terminal and app settings for Windows, WSL, Linux and macOS.
**A Windows terminal installation includes WSL.** PowerShell and the WSL
shell each run their own Starship binary and read the same configuration.

| Component | Tracked settings | After pulling changes |
| --- | --- | --- |
| [Starship](.config/starship.toml) | Conda, user, host, full path, Git branch, tag and status | Render the next prompt |
| [Ghostty](.config/ghostty/config.ghostty) | TokyoNight Storm, font size and padding, plus [macOS settings](.config/ghostty/macos.ghostty) | Reload Ghostty |
| [T3 Code](.config/t3code/nord.json) | Nord dark theme, terminal colors and chat CSS | Publish the theme again |
| [Clash Verge Rev](.config/clash-verge/theme.yaml) | Nord colors and system appearance | Reapply the theme fields |

## Getting started

Clone this repository to a stable location and run the commands from its root.

```sh
git clone https://github.com/sisyphus111/dotfiles.git
cd dotfiles
```

For an agent-assisted setup, open the checkout and ask
[`$install-dotfiles`](.agents/skills/install-dotfiles/SKILL.md) to install the
settings for this machine. For a manual setup, choose [Windows and WSL](#windows-and-wsl),
[Linux](#linux) or [macOS](#macos), then configure the [apps](#optional-apps) you use.

Inspect existing configs and back them up outside the checkout before editing.
Keep one Starship initialization per shell. If another prompt is active,
resolve that conflict before enabling Starship.

## Windows and WSL

### PowerShell 7

In PowerShell 7, check `Get-Command starship` and `$PROFILE`. If Starship is
missing, install it with [WinGet](https://starship.rs/guide/) and reopen the shell.

```powershell
winget install --id Starship.Starship --exact --source winget
```

For a per-user install without an MSI, extract the architecture-matched
Windows MSVC ZIP from [Starship releases](https://github.com/starship/starship/releases/latest)
into a user directory already on PATH, such as `$HOME\.local\bin`. Verify the
archive against its published SHA-256 before extracting.

Run `(Resolve-Path .config\starship.toml).Path` from the checkout. Add the
following to the current user's `$PROFILE`, substituting that absolute path.
Create the profile and its parent directory if missing.

```powershell
if ($env:TERM -ne 'dumb') {
    $env:STARSHIP_CONFIG = 'D:\dev\dotfiles\.config\starship.toml'
    Invoke-Expression (&starship init powershell)
}
```

### WSL

Run these commands in PowerShell from the same checkout. Replace
`Ubuntu-22.04` with the development distro shown by the first command.
Skip service distros such as `docker-desktop`.

```powershell
wsl.exe --list --verbose
wsl.exe -d Ubuntu-22.04 --exec wslpath -u "$PWD"
wsl.exe -d Ubuntu-22.04
```

In WSL, change to the printed directory (for example, `/mnt/d/dev/dotfiles`)
and check that `.config/starship.toml` is readable. Follow [Linux](#linux)
and [Bash and Zsh](#bash-and-zsh) as your normal Linux user. Install the
native Linux `starship` binary even if Windows already has `starship.exe`.
If no user distro is installed, [set up WSL](https://learn.microsoft.com/windows/wsl/install)
before completing this step.

### Windows Terminal font

Download `CascadiaMono.zip` from [Nerd Fonts releases](https://github.com/ryanoasis/nerd-fonts/releases/latest).
Check the release checksum, extract the archive and install the
`CaskaydiaMonoNerdFontMono-*.ttf` faces for the current user.

In Windows Terminal → Settings → Profiles → Appearance, set **Font face** to
`CaskaydiaMono NFM` (CaskaydiaMono Nerd Font Mono) for PowerShell 7 and the
WSL distro. The Ubuntu launcher and WSL can each have a profile for the same
distro. Set both if present. Windows Terminal renders the WSL text, so one
Windows font installation covers both shells.

## Linux

If `command -v starship` finds no Linux installation, use the
[official installer](https://starship.rs/guide/) with a user-local destination.

```sh
mkdir -p "$HOME/.local/bin"
curl -fsSL https://starship.rs/install.sh | sh -s -- --bin-dir "$HOME/.local/bin"
```

If needed, add `export PATH="$HOME/.local/bin:$PATH"` to the interactive shell
startup file before the Starship hook. For a graphical Linux terminal, extract
the same [Nerd Fonts archive](#windows-terminal-font), put the Mono TTF files
under `~/.local/share/fonts/`, run `fc-cache -f` and select
`CaskaydiaMono Nerd Font Mono` in the terminal. For WSL or SSH, configure the
font on the terminal host. Continue with [Bash and Zsh](#bash-and-zsh).

## macOS

With [Homebrew](https://brew.sh/) installed, run the following and select
CaskaydiaMono Nerd Font Mono in your terminal. Continue with the Zsh hook
below if you use the default shell.

```sh
brew install starship
brew install --cask font-caskaydia-mono-nerd-font
```

## Bash and Zsh

On Linux, WSL and macOS, link the shared file from the checkout root.
If `~/.config/starship.toml` already links to the checkout, skip this step.
Back up any conflicting file first. If you already set `STARSHIP_CONFIG`,
point it at the absolute path of `.config/starship.toml` in the checkout
and skip the link.

```sh
mkdir -p "$HOME/.config"
ln -s "$PWD/.config/starship.toml" "$HOME/.config/starship.toml"
```

Add the line for your shell at the end of its interactive startup file, after
Conda initialization.

| Shell | File | Line to add once |
| --- | --- | --- |
| Bash | `~/.bashrc` | `eval "$(starship init bash)"` |
| Zsh | `${ZDOTDIR:-$HOME}/.zshrc` | `eval "$(starship init zsh)"` |

For login Bash, confirm the active login profile sources `~/.bashrc`.

## Verify the prompt

Open a fresh terminal in the checkout. On Windows, test **both PowerShell
and WSL**. Run `starship --version` and `starship prompt`. The interactive
prompt should show your user, host, checkout path and branch on the first
line, followed by `❯` on the next. Check that the branch icon renders.

- In PowerShell, check `(Get-Command starship).Source` and `$env:STARSHIP_CONFIG`.
- In Bash or Zsh, check `command -v starship`, `echo "$STARSHIP_SHELL"` and
  `ls -l "${STARSHIP_CONFIG:-$HOME/.config/starship.toml}"`.

## Optional apps

### Ghostty on macOS and Linux

For [Ghostty](https://ghostty.org/docs/config) 1.2.3 or newer, open the active
`config.ghostty` under `${XDG_CONFIG_HOME:-$HOME/.config}/ghostty/` or, on
macOS, `~/Library/Application Support/com.mitchellh.ghostty/`. Check for a
legacy `config` before creating a new file.

Add the shared include, replacing `/path/to/dotfiles` with the checkout's
absolute path. If the shared file is already linked, keep that link and skip
the duplicate include.

```text
config-file = /path/to/dotfiles/.config/ghostty/config.ghostty
```

On macOS, add this second include in the local macOS config for the font
and title bar tabs.

```text
config-file = /path/to/dotfiles/.config/ghostty/macos.ghostty
```

On Linux, set `font-family = CaskaydiaMono Nerd Font Mono` in the local
config if the font is installed. Keep machine-specific edits out of the
shared file. Reload Ghostty and check the theme and font.

### T3 Code

With the T3 CLI installed, run these commands on the machine hosting the
environment. They work in PowerShell, Bash and Zsh.

```sh
t3 theme set "$PWD/.config/t3code/nord.json"
t3 theme show
```

Expect `nord` as the environment theme. T3 publishes a copy under
`~/.t3/userdata/themes/` by default and switches local desktop and web
clients once. Repeat after changing the JSON. Run `t3 theme clear` to remove
the default. Clients keep their current selection until you change it in
Settings → Appearance.

### Clash Verge Rev

[theme.yaml](.config/clash-verge/theme.yaml) contains only the appearance
settings. Use Clash's config directory action to locate the active
`verge.yaml` and back it up outside the repository. Common locations include
`%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\verge.yaml` on Windows
and `~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/verge.yaml`
on macOS.

- **While connected**, select System mode under Settings → Theme Mode.
  In Theme Settings, copy the six named colors from the YAML by field name.
  Leave text colors and font at their defaults and custom CSS empty. Save
  and check the result. An empty CSS field can be stored as `null` or `''`.
- **For an offline file edit**, fully quit Clash first. Replace only the
  top-level `theme_mode` and `theme_setting` entries with the tracked values.
  Restart Clash and confirm all unrelated settings match the backup.

Never link the fragment over `verge.yaml` or import it as a subscription.
When saving theme changes back to Git, copy only those two fields. Keep
subscriptions, proxy settings, logs and backups out of this repository.
