# Keyboard shortcuts

Press **`?`** for the list, or the key icon in the top bar — which appears only on
screens wide enough to have a keyboard attached, since it is no use on a phone. Settings
has a way in too. Everything on the list can be changed.

## The rule that shapes all of them

**A terminal owns the keyboard.** Anything typed while a session has the focus belongs to
that session — stealing even one key from tmux would be worse than having no shortcuts at
all. So these fire only when the focus is somewhere else: not in a terminal, not in a text
box, not in anything you are writing in. The help says so at the top rather than leaving
you to wonder why nothing happened.

## What comes with it

| | |
|---|---|
| `?` | this list |
| `f` `s` `w` `p` `y` | Files, Sessions, Windows, Prompts, System |
| `,` | Settings |
| `b` | show or hide the file sidebar |
| `F11` | full screen |
| `n` | a new file browser in this desk |
| `l` | the link tray |
| `m` | the prompts window |
| `[` `]` | previous and next desk |

## Changing one

Open the list, **click the row**, press the key you want. Modifiers count: `ctrl+k` is a
different key from `k`. **Backspace** on a row clears its shortcut, **Escape** leaves it
alone, and *Put the original keys back* undoes the lot.

Your choices are kept in this browser, like the rest of what a desk knows about itself.
