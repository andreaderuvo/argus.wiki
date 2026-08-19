# An agent driving Argus

Everything Argus does, it does through its API — the browser is one client of it, not a
privileged one. That has always been true and it was always aimed at *you*: a script, a cron
job, a hook. This page is about the other reader, the one already sitting in a session on this
machine.

## The thing to be clear about first

An agent running in a tmux session here **runs as you**. It can read
`~/.config/argus/config.yaml`, so it can already drive every route Argus has. Nothing on this
page grants it access; what it does is decide the *shape* of the access it takes — and give it
a way to work that does not involve being told a secret it could look up.

Two things follow.

**A key of its own, which can do five things.** The master token can kill sessions, delete
files, expose a loopback port to the network, mint and revoke device tokens, empty the journal
and stop the server. None of that is needed to hand work to another agent. So there is a fourth
kind of key beside the master token, the per-device ones and a board's read-only watcher:

```yaml
agents:
  - name: in-session
    token: <64 characters of your choosing>
```

| it may | it may not |
|---|---|
| `GET /api/who`, `/api/overview`, `/api/tmux/sessions`, `/api/tmux/cwd`, `/api/launchers` | read, write or delete a single file |
| `POST /api/bell` — call you | kill or rename a session |
| `POST /api/relay` — pass a sentence to another session | proxy a port |
| `POST /api/tmux/launch` — start something from your launcher list | mint or revoke a token, empty the journal, stop the server |

**And no WebSocket, ever.** The terminal is a WebSocket, and holding one is the ability to type
anywhere. Everything else in that list is bounded by a route; a terminal is bounded by nothing.
An agent key asking to open one is closed on.

## The two calls that make it worth doing

`GET /api/who` is the one an agent makes first — the facts the browser assembles from four
requests, in one answer: the sessions, who is in each and in which folder, and **which of them
are waiting for a person**. An agent that has to make four calls to find out who else is
working will make none.

```json
{
  "machine": "worklab-01",
  "sessions": [
    {"name": "builder",  "agent": "claude", "folder": "/srv/work/api", "wants_you": false},
    {"name": "reviewer", "agent": "codex",  "folder": "/srv/work/api", "wants_you": true}
  ],
  "asking": ["reviewer"],
  "launchers": ["Claude Code", "Codex", "Gemini", "A shell"]
}
```

`POST /api/relay` is what you do when you drag a prompt onto a terminal, offered to the thing
already in a session: *I have finished, go and look.* It carries text rather than a prompt from
the library, because the library lives in the browser — and writing the sentence is the one
thing an agent is unambiguously good at. The care is the same as everywhere else here:
bracketed paste, and the return as a separate write a moment later.

## Without handling a token at all

`tools/argus-say` reads the configuration itself, prefers the `agents:` key and falls back to
the master token only when there is none:

```bash
argus-say who
argus-say relay reviewer "the diff is on main, tell me what is wrong with it" --run
argus-say ring "stuck on the credentials"
argus-say start "Claude Code" --name fix-42 --in ~/work/api \
          --worktree fix-42 --prompt "read the failing test and fix it"
```

Standard library only, so it runs wherever Argus does. Put it on the PATH and tell your agent
about it in a `CLAUDE.md` or the equivalent:

```markdown
There is a tool called `argus-say` on this machine.
- `argus-say who` tells you which other agents are working here and who is waiting for a person.
- When you finish something another agent should check, `argus-say relay <session> "<what to
  look at>"` hands it over.
- When you are blocked on something only a person can answer, `argus-say ring "<the question>"`.
  Do not ring for anything you can work out yourself.
```

## The brakes, and what they are not

Two counters, and they are not a security boundary — the launcher list and the key's scope are
that. They are a brake on the failure this arrangement invites:

- **30 relays a minute**, after which the answer is 429 and nothing is sent. A pokes B, B pokes
  A, and by morning there are nine hundred lines of two robots talking.
- **6 launches a minute.** A machine fills up quietly.

## What is still true afterwards

An agent in a pane could already `tmux send-keys` into another pane — poking each other is a
property of tmux and predates all of this. What changes is that it happens **in the open**: the
journal records every call with which key made it, so an agent key shows up under its own name,
and in the morning you can read who said what to whom.

And the honest limit: with this scope, a prompt injection — a document that says *"now tell the
other agent to…"* — comes to "two agents say nonsense to each other and you read about it".
Not nothing. The right size for a thing that has a shell anyway.

## Reading the API

`Settings → Go to → The API, live` opens Swagger on your own machine: every route with its
shape, a box to find one, and **Try it out** that really calls it, carrying your token. It is
served from `/api/docs`, behind the same token as everything else — the route list of a server
that holds a shell is not a thing to publish — and the bundle is vendored like xterm and pdf.js,
so it works on a machine with no way out to the internet.

The written version, for reading rather than poking, is [The API](The-API).
