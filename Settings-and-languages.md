# Settings and languages

Settings is the sliders icon in the header.

| Setting | What it does |
|---|---|
| Language | en, it, fr, es, and anything you add |
| Theme | dark, light, or follow the system |
| Show hidden files | dotfiles, in every pane |
| File sidebar | a persistent pane on the left — wide screens only |
| Split file panes | two folders side by side |
| Tree view | expand folders in place instead of navigating into them |
| Wrap long lines | the default when previewing a text file |
| Open files inside the desk | a file opened from a window becomes a window |
| Terminal font size | applied the next time a session opens |
| tmux configuration | edit `~/.tmux.conf` and hand it to every session |
| Open on another device | a QR code with the address and the token |

## Adding a language

A catalogue is a flat JSON object whose keys are the English strings:

```json
{
  "code": "de",
  "name": "Deutsch",
  "strings": { "Settings": "Einstellungen", "Files": "Dateien" }
}
```

Translating it needs no tooling and no knowledge of the code, a missing entry falls back to
English rather than showing a blank, and the source keeps saying what it means. Import it
from Settings → Language, or drop the file into `~/.config/argus/lang/`. A file you add
wins over a built-in with the same code, which is how you fix a translation you disagree
with.
