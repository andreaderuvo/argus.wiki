# Documents

Everything opens where it is, rather than being downloaded first.

- **Markdown** rendered, with a toggle to see the source — and **the figures next to it on
  disk are shown**: `![](results/plot.png)` resolves against the document's own folder and
  is fetched like any other file, so the jail still decides what can be read.
- **PDF** in the browser's own viewer, with a finder folded into a button over the page.
  Inside an iframe the browser's Ctrl+F searches the page around the document, and a phone
  has no Ctrl+F at all, so Argus extracts the text itself (`pdftotext`), lists every hit
  with its page and context, and jumps the viewer to the page you pick.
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
