# Files

Browsing is always available. Everything that changes a file is off until the server is
started with `--allow-write`.

## Getting around

- **Type a path where the path is shown.** Click the address in the header and it becomes a
  box: write `/mnt/data/…`, press Enter, and you are there — no walking three folders a
  click at a time. `~` means your home. Folders are offered as you type, from the folder
  you are writing into. A path that is not there says so in the box, in red, and the
  listing under it stays where it was rather than emptying. Escape, or clicking away,
  cancels; only Enter commits. Copying the path is now a button inside that box — it used
  to be what clicking the address did, which is a thing wanted rarely and guessable by
  nobody, while going somewhere by name had no way in at all.
- **List or tree**, switchable per pane; hidden files on or off.
- **Search** within a folder, recursively, skipping the directories nobody means
  (`node_modules`, `.git`, `target`, `.cache`…).
- **Favourites**, kept on the server so every device sees the same ones. There are three
  separate lists — `main` (the Files screen), `sidebar`, and `windows` — because a pane in
  a desk wants different pins from the sidebar. The strip says which list you are looking
  at. The star pins *the folder you are in*; the ✕ on a row removes that row.
- **Two panes** side by side, and the second pane is the default destination for a move or
  a copy.
- A listing **notices files it did not create**: a job writing output from tmux never
  passes through Argus, so the folder is re-read every few seconds and redrawn only when
  something actually changed. Trees are left to the ↻ button — re-running one would close
  every branch you had opened.

## Changing things

Rename, move, copy, delete, new folder, upload. Nothing is ever overwritten silently: a
name that already exists is refused rather than replaced, and a delete of a non-empty
folder has to be confirmed.

**Uploading** takes drag-and-drop onto a pane, or the ↑ button. Files are streamed to a
dotted part-file and renamed into place only once complete, so an interrupted upload never
leaves a truncated file wearing the real name.

**Pasting a screenshot** — Ctrl+V in a listing — writes the clipboard image into the folder
you are looking at, named `screenshot-1.png`, `screenshot-2.png`, and hands the path back
to the clipboard so you can paste it into a session as the next instruction. The number is
the server's: it fills gaps and never overwrites.

**What a folder weighs** is a button on the row, not a column, because finding out means
walking the tree. It stops at 400k entries or twenty seconds and then says "at least"
rather than presenting a partial sum as a total. Symlinks are counted as the small things
they are and never followed.

## Editing

Text files open in an editor with a save button. The save is refused if the file changed on
disk since it was opened — the normal case when a job is writing to it — and a file too
large to have been read whole cannot be saved from a preview, because that preview was only
its tail.
