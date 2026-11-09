# Syncing a folder with your computer

A folder on the machine kept the same as a folder on your own computer, both ways, like Dropbox:
the files are real files on your disk, they open with a double-click and work offline, and what you
change goes back. It is done by **[argus-bridge](https://github.com/andreaderuvo/argus-bridge)**, a small
app for **macOS, Windows and Linux** that needs no administrator, no SSH key and no FUSE.

[Mounting](Mounting-a-folder) shows the folder live, as long as the connection holds; syncing keeps a
copy that works without one. Mount to look around a large tree; sync the folder you work in.

## Connecting a folder

1. Install argus-bridge from its [latest release](https://github.com/andreaderuvo/argus-bridge/releases/latest)
   (`.dmg`, `.exe`/`.msi`, AppImage, `.deb`, `.rpm`). The Mac app is signed with the project's own
   certificate, not Apple's: right-click → **Open** the first time (on macOS 15, *System Settings →
   Privacy & Security → Open Anyway*); on Windows, **More info → Run anyway**. Since 0.1.9 every version is
   signed with that same certificate, so an **Always allow** given once holds across updates.
2. In Argus, the **⋮ menu of a folder** → **Sync to your computer…**. Choose *Both ways* or *Read only*
   and press **Make the link**.
3. Press **Open in argus-bridge** (or paste the link into it). The app asks where the folder goes on your
   computer, suggests a place, and starts.

The link is shown once. It carries a **sync key** that opens that folder alone.

## What a sync key can do

| | |
|---|---|
| read the files of its folder, and below | yes |
| write and delete there | only if made *Both ways*, and only when Argus runs with `--allow-write` |
| another folder, a terminal, a session, the settings | no |
| make another key | no |

Argus keeps only a hash of the key. The same sheet lists **Computers syncing this folder**, with when
each was last seen, and **Take back** ends a key at once.

**A folder emptied or moved on your computer never empties the server.** A folder that was synced and
is gone (moved, renamed, a disk not mounted) is an error, never made again empty; a round that would
empty the folder, or delete a quarter of it at once (20 files or more), deletes nothing on the server
and says so in the app — delete that much in Argus, where it is seen. Argus itself refuses a key that
deletes more than 20 files in ten minutes, for as long as it runs, whatever app is at the other end. (On
2026-11-09 a folder moved on a Mac under argus-bridge 0.1.6 emptied its server folder; every file was in
the trash below, and 0.1.7 made it impossible.)

Nothing is lost on the way: a file changed on both sides is kept twice
(`report (conflict from laptop …).pdf`); a delete made through a key goes to a trash beside Argus's
config; writes obey `max_upload_bytes`; a file over the app's size limit (500 MB by default) waits
to be asked for.

The key travels with every request, so over plain `http` on a network you do not trust, use Argus
over https (`tls_cert`), a VPN or an SSH tunnel. See [Security](Security).

The routes are `/api/sync/*` in the [API reference](API-reference).

## The app itself

- **Updates are asked first**: a new version is offered in a dialog — *Update and restart* or *Later*
  (not asked again for that version at each hourly look). Tick **Install updates by themselves** at the
  foot of the window to have them installed with no question. **Check for updates** is there and in the
  menu of the icon. Only versions signed by the project's key are installed.
- **Language**: the window and the menu follow the system's, or the one chosen at the foot of the window
  (English, Italiano, Español, Français).
- **Open Argus** opens Argus in a window of the app, in front at once.
