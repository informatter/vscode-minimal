# vscode-minimal

My personal VS Code layout: just the search/command bar at the top and a clean editor, with line numbers kept.

![vscode-minimal](sample.png)

## Usage

```bash
chmod +x vscode-minimal
vscode-minimal           # apply the minimal layout
vscode-minimal --tabs    # apply the minimal layout, keeping the tab bar visible
vscode-minimal --reset   # reset VS Code settings to defaults
```

A timestamped backup of `settings.json` is saved to `/home/$USER/.config/Code/User/` before every change.

## Requirements

- `bash` and `python3`
- Linux
