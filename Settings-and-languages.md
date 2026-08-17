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

## Seven groups, not one list

Settings is grouped by the question you arrived with rather than by the order things were
built:

| | |
|---|---|
| **Go to** | the keyboard list, the tmux configuration, prompts and placeholders, the QR code for another device, and the language. Not settings — doors. They are first because three of them are why people open this screen. |
| **Look** | the theme. |
| **Files** | hidden files, the sidebar, split panes, tree view, whether a file opened from a desk stays in the desk. |
| **Documents** | line wrapping, which PDF viewer, and how a PDF you have not read before opens. |
| **Interruptions** | the sound, and the one button that wires your agents to ring. |
| **Placeholders** | how one is written, whether typing one in a session expands it, whether a prompt may take a value from another set. |
| **Devices** | a token per device, when it was last used, and revoking one on its own. Only visible to the token from the config. |
| **This copy** | the version, and whether a newer one exists. |

### Which PDF viewer

Argus draws PDFs itself, with pdf.js, and that is what makes the page you left off at come
back, page width survive a reload, and finding text work at all — a browser's own viewer
answers "loaded" and then says nothing while you scroll, and silently ignores half the
parameters you give it.

It is not free: it draws every page. On a long document, on a slow phone, the browser's own
viewer is faster, and some people simply prefer it. So it is a choice — *Documents* → *PDF
viewer*. The browser's gets the fit you asked for and the page you had reached, which is as
much as it will take.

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
