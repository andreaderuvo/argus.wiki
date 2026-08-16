# Documents

Everything opens where it is, rather than being downloaded first.

- **Markdown** rendered, with a toggle to see the source — and **the figures next to it on
  disk are shown**: `![](results/plot.png)` resolves against the document's own folder and
  is fetched like any other file, so the jail still decides what can be read.
- **PDF** in the browser's own viewer, with a finder folded into a button over the page.
  Inside an iframe the browser's Ctrl+F searches the page around the document, and a phone
  has no Ctrl+F at all, so Argus extracts the text itself (`pdftotext`), lists every hit
  with its page and context, and jumps the viewer to the page you pick.
- **Video and audio**, played in the window rather than downloaded. The server streams the
  file and answers a range request, so the scrubber works from the first second instead of
  the recording having to arrive whole before anything can be seen, and the preview cap
  does not apply — a recording is bigger than any cap worth having.

  It **keeps your place**: where you had got to is remembered per file and survives a
  reload, which is the moment it is wanted, since a window watching a recording that is
  still being written reloads on its own. The last forty files, oldest dropped.

  What plays is what the browser can decode: mp4 and webm everywhere, mkv and mov usually
  not. A container it cannot decode says so and offers the download, rather than showing a
  black rectangle and leaving you to guess.
- **Word, ODT, RTF** through pandoc when the machine has it — headings, lists, tables,
  links, and figures inlined — with the plain-text extraction as the fallback when it does
  not.
- **Images** inline. **Logs** and any text file too large to send whole arrive as their
  tail, which is the part anyone wants, and the viewer says so and starts at the end.

Every rendered document is served under a CSP sandbox, in an opaque origin: a report
written by somebody else must not be able to read the access token. Markdown is escaped
before rendering and `javascript:` links are stripped.

Saving from the viewer keeps the real name. Files served to be *read* rather than saved
carry `Content-Disposition: inline` with their filename, or the browser's own save button
names every download after the URL — which is how everything used to arrive as `file.pdf`.

## PDFs, and keeping your place

A PDF opens **fitted to the whole page**, rather than at whatever zoom the browser used
last — which on a phone means the first thing you do is pinch. Settings offers page width
and as-it-comes instead.

When the file is rebuilt while you are reading it — latexmk, a report an agent
regenerates — the viewer does **not** reload under you. It offers:

```
This file has changed.   [ Reload ]   ✕
```

That is the honest answer to "start again where I was", and the reason is worth stating:
the browser's own PDF viewer does not tell the page around it which page you are on.
Measured — the address inside the frame stays exactly as it was set, however far you
scroll. So a reload cannot put you back, and the next best thing is not to throw you away
in the first place.

Argus does remember the page when **it** was the one that moved you there: a hit from the
search box. Reopening that document, or reloading it, returns to that page.

Reload always gets the document that is on disk now. Its address carries the version it
was written at, so a rebuilt paper can never be answered out of the browser's cache with
the one you were already reading, and it arrives as a new document — opening the way a
new document opens rather than inheriting the zoom of the old one.

If a PDF still comes back at the zoom you had rather than fitted, the viewer is overriding
what Argus asked for. How a PDF opens is a **request, not a command**: Chrome's viewer
honours it — measured, on opening, after the file is rebuilt, and after F5 alike — but a
viewer that keeps its own zoom per document will prefer its own.

For that case there is **Insist on that size** in Settings. A viewer that behaves this way
is remembering something about *this document*, so Argus hands it one it has never seen:
every time the window opens, the document is asked for at a fresh address, which has no
remembered zoom and no scroll position to restore. It costs the document being fetched
again rather than reused, which is why it is a switch and not the default.
