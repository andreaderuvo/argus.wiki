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

## Two modifiers, and which one says where you are going

They were bare letters once — `f` for Files, `w` for Windows — and the rule above was meant
to keep them out of the way. It is not enough: plenty of the app is neither a terminal nor a
text box (a listing you are reading, a document, the journal), and a letter pressed while
looking at one opened a screen you did not ask for.

Ctrl on its own was the next attempt, and it lasted a day. **A browser owns nearly every
Ctrl+letter there is, and owns them at a level a page cannot argue with**: Ctrl+F is find,
Ctrl+L is the address bar, Ctrl+E is the search box, Ctrl+1…9 switches tabs. When the
terminal has the keyboard — which is most of the time — the browser gets them first.

So the modifier says which question you are asking:

- **Ctrl+Alt is the sidebar** — the screens down the side, which is a place you *go*.
- **Ctrl+Shift is the desk you are on** — a window opened in it, or moving between desks.

| | |
|---|---|
| `?` | this list — the one bare key, because it is what you press when lost |
| `F11` | full screen |
| `Ctrl+Alt+F` | Files |
| `Ctrl+Alt+S` | Sessions |
| `Ctrl+Alt+W` | Windows |
| `Ctrl+Alt+P` | Prompts |
| `Ctrl+Alt+Y` | System |
| `Ctrl+Alt+,` | Settings |
| `Ctrl+Alt+B` | show or hide the file sidebar |
| `Ctrl+Shift+E` | a new file browser in this desk |
| `Ctrl+Shift+L` | the link tray |
| `Ctrl+Shift+Y` | the prompts window |
| `Ctrl+Shift+]` `Ctrl+Shift+[` | next and previous desk — the arrows `→` `←` do the same |
| `Ctrl+Shift+1…9` | that desk, by its number. `Alt+1…9` as well |

Two ways to a desk by number is not indecision: Ctrl+1…9 belongs to the browser's tabs and
Ctrl+Shift+1…9 does not, while Alt+1…9 is free nearly everywhere — between them, one of the
two works wherever you are. **Installed as an app** the browser has no tabs to switch and no
address bar to focus, and very nearly all of them arrive.

If yours still swallows one, change it: nothing here is fixed.

## Three groups, and a box to search them

The list is grouped the way the scheme is — *Everywhere*, *The sidebar*, *This desk* —
because fourteen rows in one column read as fourteen unrelated facts, and three short lists
read as a rule you can remember without opening the sheet again. The box at the top hides
what does not match, headings included, for when you know the word and not the key.

## Changing one

Open the list, **click the row, and hold the combination you want** — the row says *press
the keys…* while it waits, and records what you actually pressed. Nothing to type, no
spelling of modifier names, and no way to write down a combination your keyboard cannot
produce.

With a modifier held it records **the key you pressed, not the character it would have
typed**. Shift makes E out of e, and Alt composes on some layouts, so a combination stored
by its character comes back as `ctrl+E` — unreadable, and the same thing as Ctrl+E on a
keyboard where both make that letter. Held down, it is read off the physical key and Shift
is named like any other modifier. Nothing held, nothing changes: `?` is `?`.

A modifier on its own is not a combination: holding Ctrl fires a key press of its own, and
taking it would record `ctrl+control` and stop listening before you had reached the letter
you meant. So it waits for the whole thing.

**Backspace** on a row clears its shortcut, **Escape** leaves it alone, and *Put the
original keys back* undoes the lot.

Your choices are kept in this browser, like the rest of what a desk knows about itself.
