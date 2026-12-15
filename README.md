# dotfiles

My config stuff.

## WindowsTerminal schema

This includes the following settings on:

- WindowsTerminal
- Starship
- PowerShell

![WindowsTerminal](assets/WindowsTerminalLookAlike.jpg)

## Starship

Two variants of the same prompt:

- `.config/starship/starship.toml`: default fixed RGB palette.
- `.config/starship/starship-omarchy.toml`: same layout using ANSI colors
  (`red`, `green`, `blue`, `black`/background, `white`/foreground), so it follows
  the active Omarchy theme's terminal palette automatically.

Copy the chosen file to `~/.config/starship.toml`. Glyphs are Nerd Font
glyphs covered by both JetBrainsMono Nerd Font and FiraCode Nerd Font.

![Starship Omarchy](assets/StarshipOmarchy.png)
