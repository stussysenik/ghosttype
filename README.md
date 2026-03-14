# copy-paste

Bring your macOS text replacements into the terminal — with ghost-text preview.

Works in **zsh** on any terminal (Ghostty, iTerm2, Terminal.app, tmux, etc.).

## How It Looks

```
# 1. Type a shortcut + Space → ghost text appears (dimmed)
$ echo omw ░On my way!

# 2. Press Tab → accepted, shortcut replaced
$ echo On my way! ▊

# 3. Or press Escape → dismissed, shortcut stays
$ echo omw ▊
```

The ghost text appears inline after your cursor, dimmed. You choose whether to accept or ignore it.

## Typing Shortcuts Literally

**Your shortcuts are never expanded without your confirmation.** Three ways to dismiss:

| Method | What happens |
|--------|-------------|
| **Press Escape** | Ghost text vanishes instantly. Your typed shortcut stays in the buffer. |
| **Keep typing** | Ghost text auto-dismisses the moment you press any other key. |
| **Skip the Space** | Preview only triggers after Space. If you press Enter immediately (no trailing space), no expansion is offered. |

There's no way to accidentally expand a shortcut — you always have to explicitly press Tab, Right Arrow, or Enter to accept.

## Key Bindings

| Key | With suggestion visible | Without suggestion |
|-----|------------------------|--------------------|
| **Space** | Types space, shows ghost preview if shortcut matches | Types space normally |
| **Tab** | Accepts expansion | Normal tab-completion |
| **Right Arrow** | Accepts expansion | Moves cursor right |
| **Enter** | Accepts expansion + submits line | Submits line normally |
| **Escape** | Dismisses ghost text | Normal escape behavior |
| **Any other key** | Dismisses ghost text + types the key | Types normally |

## Installation

```bash
# 1. Download the script
curl -fsSL https://raw.githubusercontent.com/stussysenik/copy-paste/main/apple-text-sync \
  -o ~/.local/bin/apple-text-sync

# 2. Make it executable
chmod +x ~/.local/bin/apple-text-sync

# 3. Run it to generate the zsh plugin from your macOS replacements
apple-text-sync

# 4. Add this line to your ~/.zshrc, then reload
source ~/.config/apple-text-sync/replacements.zsh
```

Reload your shell with `exec zsh` or open a new tab.

## Adding New Replacements

1. Open **System Settings → Keyboard → Text Replacements**
2. Add, edit, or remove shortcuts
3. Re-run `apple-text-sync` in your terminal
4. Reload with `exec zsh`

Your new shortcuts will show ghost-text previews immediately.

## CLI Usage

```
apple-text-sync          # Sync replacements from macOS → zsh plugin
apple-text-sync --list   # Show current replacements without syncing
apple-text-sync --help   # Show help
```

## How It Works

1. `defaults export -g -` dumps macOS global preferences as XML plist
2. `plutil -extract` pulls the `NSUserDictionaryReplacementItems` key
3. `awk` parses the XML to extract enabled shortcut→expansion pairs
4. Generates a zsh plugin using ZLE widgets + `POSTDISPLAY` for ghost text
5. Binds Space, Tab, Right Arrow, Enter, and Escape to handle the preview UX

No Python, no Node, no dependencies beyond what ships with macOS.

## Requirements

- macOS (uses `defaults` and `plutil`)
- zsh (uses ZLE widgets)
- Text replacements configured in System Settings

## License

[MIT](LICENSE)
