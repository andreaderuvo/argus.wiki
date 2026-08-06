# tmux configuration

**Settings → tmux configuration** opens `~/.tmux.conf` in the ordinary editor, with an
*apply to every session* button next to Save.

One `source-file` reaches every session on the server — tmux options belong to the server,
not to the session, so there is nothing to do per session. That is the part that surprises
people.

## Why applying is careful

Sourcing a config **runs** it: `run-shell`, `if-shell`, and anything else it holds. A bad
line can end the tmux server, and the server is holding all your work.

So the file is tried on a **throwaway tmux server** first — a bare one, started with
`-f /dev/null`, which then receives the very same `source-file`. Only a file that survives
that is given to the real one. If it does not survive, you get tmux's own complaint with
the line number, and the running server is untouched.

Two details worth knowing if you script this yourself: starting the test server with
`-f <path>` does *not* work as a check, because tmux shows those errors in the client's
window rather than reporting them; and tmux prints `file:12: unknown command` on **stdout**,
not stderr.
