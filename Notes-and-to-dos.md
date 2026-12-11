# Notes and to-dos

Two small lists that live on the machine rather than in one browser: what you wrote down, and
what you still have to do. Both are in the rail (the drawer, on a phone), both carry a count, and
an agent can read and change both through the same tools you use.

## Notes

**Notes** in the rail opens one screen with every note on the left, latest first, and the one you
picked on the right, written in place and saved as you type. A filter at the top narrows the list
and says how many are shown of how many; the rail's badge says how many notes there are.

- **Plain files, in a folder of Argus's own**: `notes` beside the config, or `notes_dir` in it.
  A note is a `.md` or `.txt` file, so an agent can be handed its path and read it, and a file an
  agent writes there appears in the list by itself. Writing there does not need `allow_write`: it
  touches nothing of yours but that folder.
- **Write, Both, Preview.** Markdown is rendered beside what you type (or instead of it), with the
  figures it points at and ```` ```mermaid ```` fences drawn as you type.
- **Diagram** puts a starter in a Mermaid fence at the cursor: a flowchart, a sequence of
  messages, or boxes in blocks (`block-beta`). Edit it and the preview redraws.
- **Wrap** on or off, per note. With wrap on, the line numbers still mark where each line of the
  file starts, measured off the text as it is wrapped, so `Ln 40` is the fortieth line of the file
  and not the fortieth row on screen.
- **Rename, copy the path, delete**: on each row of the list when the pointer is over it (always
  on a phone), and in the note's own bar. A deleted note goes to `.trash` inside the folder, never
  straight to nothing.
- **Several at once**: Ctrl/⌘+click or Shift+click to choose notes, then copy their paths or
  delete them together. Escape chooses none.
- **Changed elsewhere**: if a note is changed on disk while you are typing in it (an agent, another
  device), it says so and asks: *Keep mine* or *Take theirs*. Nothing is overwritten silently.

A note can also be opened as a window on a desk (*Text* in the desk's toolbar); it starts in the
desk's folder when the desk has one.

**From an agent**: `notes`, `note_read`, `note_new`, `note_add` (appends), `note_write`
(replaces), `note_rename`, `note_delete` as MCP tools, or `argus-say note …` from a shell. See
[What an agent can do](What-an-agent-can-do).

## To-dos

**To do** in the rail is a short list: a line of text, a state (to do, doing, done) that cycles
when you press it, and a filter. The list is kept on the server, so the phone and the laptop
show the same one, and the cap drops the oldest *finished* item, never an open one.

### A deadline, and a reminder

The calendar chip on a row opens **Deadline**: a day, optionally a time, and *Remind me* (at the
time, 15 minutes, an hour, a day or a week before). The chip then reads *today 15:00*,
*tomorrow*, *Mon 20 Oct*, amber on the day and red once it is late.

**Argus rings at the reminder** — the server does it, every 30 seconds, whether or not a page is
open. The ring is an ordinary bell: a toast on any open page, and a push on your phone if
[notifications](Notifications) are set up. Each reminder rings once.

### In your own calendar

There is no account to connect and no mail server to install. The same sheet offers:

- **Google Calendar**: opens Google Calendar with the event filled in; press Save there.
- **Apple / Outlook (.ics)**: a calendar file. Open it and your calendar adds the event, with
  its reminder.

From then on your calendar reminds you (or mails you) in its own way.

### From an agent

`todos`, `todo_add` and `todo_set`, with `due` (`2026-11-20` or `2026-11-20T15:00`) and `remind`
(minutes before) — so "remind me on Friday to send the report" works. Asked to work on to-do #n,
an agent marks it *doing* when it starts and *done* when it finishes.

## Bookmarks

Web addresses kept for good, each with a short name and a line saying what it is: the dashboard
of a run, a paper, the page of a service. The rail's **Bookmarks** (the drawer, on a phone) lists
them newest first, each with its number, with a filter over name, address and description; a
click opens the page (a `localhost` one through Argus, since on a phone localhost is the phone).
Add one at the top — the address, and if you like a name and a description — or press the star
beside a URL in a desk's link tray. The same address kept twice stays one bookmark.

The tray is a desk's scratch list and forgets; bookmarks are the same on every desk and every
device. They are kept in `bookmarks.json` beside the config, and in Argus's backups (Settings → Backup).

### From an agent

"Put it in the bookmarks with a short description": `bookmark_add` (`url`, `title`, `note`); the
agent writes the description itself when you do not give one. `bookmarks` lists them (`find` to
narrow), `bookmark_set` changes one by its number. Forgetting one is a request —
`bookmark_delete`, Do it / No.
