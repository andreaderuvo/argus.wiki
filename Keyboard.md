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

## Everything takes Ctrl

They were bare letters once — `f` for Files, `w` for Windows — and the rule above was meant
to be enough to keep them out of the way. It is not. There is plenty of the app that is
neither a terminal nor a text box: a listing you are reading, a document, a preview, the
journal. A letter pressed while looking at any of those opened a screen you did not ask
for, which is a small thing that happens all day.

So every default is a combination. The letters that a browser has already spoken for are
left alone — Ctrl+N, Ctrl+T and Ctrl+W open and close windows on every browser there is
and cannot be taken back — which is why a new file browser is `Ctrl+E` and the desks are
`Ctrl+G`.

| | |
|---|---|
| `?` | this list — the one bare key, because it is what you press when lost |
| `Ctrl+F` | Files |
| `Ctrl+S` | Sessions |
| `Ctrl+G` | Windows |
| `Ctrl+P` | Prompts |
| `Ctrl+Y` | System |
| `Ctrl+,` | Settings |
| `Ctrl+B` | show or hide the file sidebar |
| `Ctrl+E` | a new file browser in this desk |
| `Ctrl+L` | the link tray |
| `Ctrl+M` | the prompts window |
| `Ctrl+[` `Ctrl+]` | previous and next desk |
| `F11` | full screen |

## Changing one

Open the list, **click the row, and hold the combination you want** — the row says *press
the keys…* while it waits, and records what you actually pressed. Nothing to type, no
spelling of modifier names, and no way to write down a combination your keyboard cannot
produce.

A modifier on its own is not a combination: holding Ctrl fires a key press of its own, and
taking it would record `ctrl+control` and stop listening before you had reached the letter
you meant. So it waits for the whole thing.

**Backspace** on a row clears its shortcut, **Escape** leaves it alone, and *Put the
original keys back* undoes the lot.

Your choices are kept in this browser, like the rest of what a desk knows about itself.
