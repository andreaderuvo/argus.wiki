# What an agent can do in Argus

Everything you might ask Claude, Codex or Gemini to do *in Argus*, in one table: what it does by
itself, what it does **after you tap Do it**, and what it cannot do — with why, and what to do
instead. It assumes the [Argus plugin](The-Argus-plugin) (or `argus-mcp`, or `argus-say` from a
shell): the tools named here are what the agent uses.

**✅ by itself** — the agent's key allows it. **👆 with your OK** — the agent *requests* it; you get
the question with **Do it / No** — a bell (on the phone too), and a card in the bottom-right corner, on every screen, that stays
until you answer; on Do it Argus does it, through the same checks as when you do it. Nothing happens
before your tap: a team asked for in a desk is started — and its desk made — only on Do it. **❌ no** — not through Argus, on purpose.

## Desks and windows

| You say to the agent | | How | Notes |
|---|---|---|---|
| "open a desk called Trading" | ✅ | `open_desk` | made empty if there is none; every open page switches to it, and a page that was not open or not told (Argus restarting) still gets it — it is kept on the machine, not lost when that page saves its own desks |
| "rename the desk Desk 11 to Pippo" | ✅ | `rename_desk` | refused if the name is taken |
| "rename the desk" (no name: the one I am in) | ✅ | `rename_desk` without `desk` | the desk holding the agent's own session; if it is in several, it says which |
| "put the session kraken-risk on the desk Trading" | ✅ | `open_desk` with `session` | a window on an existing session; nothing started |
| "make ~/kraken the folder of the desk Trading" | ✅ | `open_desk` with `folder` (`show: false`) | where its browsers land and its new sessions start; every open page takes it. A team started in a desk with no folder gives it the team's (`desk_folder` in `start_team`: true always, false never) |
| "close the gone windows" | ✅ | `close_gone_windows` (`desk` for one) | windows of ended sessions, on the machine and every open page; `argus-say close-gone` |
| "open a Claude and a Codex in Trading, in ~/work/x" | ✅ | `start_agent` with `desk` | the windows land in that desk |
| "remove these windows" / "tile them" | ❌ | — | the windows of a desk are yours: the window list, the layout menu (a whole desk: `close_desk`, below; windows of ended sessions: `close_gone_windows`) |

## Sessions and agents

| You say | | How | Notes |
|---|---|---|---|
| "who else is working here?" | ✅ | `who` | every session, its agent, folder, working or waiting |
| "start Claude with sonnet, high effort, on this, with this prompt" | ✅ | `start_agent` | options by name, from the agent's own `--help`: model, effort, *edit files freely* |
| "…in its own git worktree" | ✅ | `start_agent` with `worktree_branch` | a checkout on its own branch, so two agents never edit one tree |
| "…with no questions at all" (`--dangerously-skip-permissions`, `--yolo`) | 👆 | `request` `start_agent` | asked, unless you ticked *Start an agent with no questions at all* in Settings → Agents |
| "tell the reviewer the diff is ready" | ✅ | `relay` | typed into that session, with or without Enter |
| "close the desk Trading" | 👆 | `request` `close_desk` | its windows go from every open page; the sessions in them keep running. Not the last desk |
| "end the session kraken-check" | 👆 | `request` `kill_session` | and everything running in it |
| "run `brew update` on my Mac" | 👆 | `request` `computer_run` | on a computer connected through argus-bridge with its actions on; the output comes back |
| "find the file with *isolates* in my Downloads" | 👆 | `request` `computer_files` | a folder of the computer listed, or searched by name (`deep` for the folders inside); newest first |
| "…and bring it in" | 👆 | `request` `computer_fetch` | the file into a folder of the server, under its own name (`name (1)` if taken) |
| "put the report on my Mac" | 👆 | `request` `computer_send` | a file of the server written on the computer (its Downloads when not said), never over another unless `replace` |
| "open the portal in my browser and fill in the form" | ✅ | `browser_open`, `browser_look`, `browser_click`, `browser_type`, `browser_eval`, `browser_tabs` | their Chrome, on the computer they connected through argus-bridge with Browser on; they watch it. `computers` also gives the raw `endpoint` for Playwright or Puppeteer |
| "sign in to the portal" (with their saved login) | ✅ | `browser_login` | argus-bridge types the login into the page on their computer — after asking them there, only on that login's site; the agent never sees the password |
| "restart yourself on the new version" | 👆 | `request` `restart_agent` | the same session, folder and conversation (`claude --resume`, `codex resume`); what it is doing stops |
| "rename the session x to y" | 👆 | `request` `rename_session` | |
| "update the Argus plugin in Codex" | 👆 | `request` `update_plugin` | `agent`: claude or codex; the question says from which version to which. Refused when it is already the latest |
| "reload the plugin in the sessions" | ✅ | `request` `reload_plugins` | never asked: the Claude sessions waiting at their prompt get `/reload-plugins`; the busy ones are left alone |
| "read what the other agent wrote on its screen" | ❌ | — | Argus never reads a pane (it can crash tmux on some builds); ask the other agent to write it to a file, or `relay` |
| "open a terminal into …" | ❌ | — | a terminal can type anywhere; that stays with the browser |
| "bring back the agents lost in the reboot" | ❌ | — | the Sessions screen offers them, one press |

## Teams

| You say | | How | Notes |
|---|---|---|---|
| "how is the team doing?" | ✅ | `teams` | round, whose turn, the last check |
| "make me a team that …" | ✅ | `team_check`, `team_propose` | written, checked, left in the folder as `team.yaml`; waits over your desk and in Team. See [Asking an agent to design one](Teams#asking-an-agent-to-design-one) |
| "start the team Kraken paper in the desk Trading" | 👆 | `request` `start_team` | a proposal, one of your models, a template or the folder's team.yaml, by name; the question says the folder, the goal, which agent runs each step and what they may do; `layout` arranges the desk as its agents arrive (grid — the default, as in the Team sheet — cols, rows, or none) |
| "continue / pause the team" | 👆 | `request` `team_go` / `team_pause` | |
| "reset the team" / "restart it from scratch" | 👆 | `request` `team_reset` / `team_restart` | deletes what its `reset:` declares — the question lists the files; restart also reads its team file again, starts from round 1 and closes the desk's windows of ended sessions. Asked unless ticked in Settings → Agents. See [Pause, Stop, Reset, Restart](Teams#pause-stop-reset-restart) |
| "stop the team (and close its sessions)" | 👆 | `request` `team_stop` (`kill`) | the log, the files and the worktrees stay |
| in a team: "what is my task?" / "I'm done" | ✅ | `team_task`, `team_done` | the agent's own turn — see [How an agent reports its turn](Teams#how-an-agent-reports-its-turn) |
| "change the running team's graph" | ❌ | — | for nobody: stop it and start the changed one |
| "forget the finished team" | ❌ | — | its window's buttons |

## You

| You say | | How | Notes |
|---|---|---|---|
| "ask me before deleting anything" | ✅ | `ask` | the question on your phone, with buttons; it waits for the tap |
| "ring me when you're done" | ✅ | `ring` | *done*, *failed* or *asking*; on the phone through ntfy if you set it up |
| (answer its own question) | ❌ | — | never: the point of asking is that a person answered |

## To-do

| You say | | How | Notes |
|---|---|---|---|
| "what is waiting on me?" | ✅ | `needs` | questions, requests, teams stopped, agents waiting, proposals, to-dos due |
| "what's on my list?" | ✅ | `todos` | |
| "add: check the CI later" | ✅ | `todo_add` | |
| "remind me tomorrow at 3 to call the lab" | ✅ | `todo_add` with `due` and `remind` | Argus rings at the reminder (and ntfy on the phone); the page offers the deadline to Google Calendar or as an .ics |
| "work on #3 and mark it done" | ✅ | `todo_set` | *doing* when it starts, *done* when it finishes; the list shows who |
| "take #3 off the list" | 👆 | `request` `todo_delete` | |

## Bookmarks

| You say | | How | Notes |
|---|---|---|---|
| "put this page in my bookmarks with a short description" | ✅ | `bookmark_add` | web addresses only; the agent writes the description when you do not give one; the same address again updates its words |
| "which bookmarks do I have about the cluster?" | ✅ | `bookmarks` with `find` | |
| "change the description of bookmark 4" | ✅ | `bookmark_set` | title, description or address; signed with the session |
| "forget bookmark 4" | 👆 | `request` `bookmark_delete` | |

## Notes

| You say | | How | Notes |
|---|---|---|---|
| "what's in my notes?" | ✅ | `notes` | name and first line of each, the latest first, and the folder they are in |
| "read the note on the Listeria cluster" | ✅ | `note_read` | |
| "make a note with the results" | ✅ | `note_new` | shown at once in Notes; Markdown, and ```mermaid fences drawn as diagrams |
| "add this to my plan note" | ✅ | `note_add` | at the end, after a blank line; the note is made if it is not there |
| "rewrite the note" | ✅ | `note_write` | the whole text replaced |
| "rename the note to listeria" | ✅ | `note_rename` | refused if the name is taken |
| "delete the note" | ✅ | `note_delete` | into the notes' trash beside them (`.trash`), where it can be taken back |

## Files, git, prompts

| You say | | How | Notes |
|---|---|---|---|
| read, write, edit files | ✅ | the agent's own tools | it works on the disk directly, as always; Argus's file routes are for the browser |
| "make a worktree on branch x" | ✅ | `worktree` | inside the folders Argus serves |
| "which checkouts of this repo are there?" | ✅ | `worktrees` | every worktree, the ones an earlier run left too |
| "what rang while I was away?" | ✅ | `bells` | the latest bells: who finished, failed or waits, with their words |
| "wait for the other agent's result" | ✅ | `wait_for_files` | woken by bells, checks the disk; says what arrived and what did not |
| "what can you ask me to let you do?" | ✅ | `actions` | then `request` one; the ones you let through without asking are marked |
| "remove that worktree" | 👆 | `request` `remove_worktree` | deleting a checkout deletes work |
| "use my Referee prompt" | ✅ | `prompts` | read only |
| "save this as a prompt" / "change my settings" | ❌ | — | your preferences are read only to it |

## The machine and Argus itself

| You say | | Notes |
|---|---|---|
| "what's running, how loaded is it?" | ✅ `who`; `GET /api/overview` | ❌ the System screen's detail |
| "open port 5002 to my phone" | ❌ | Ports screen: proxying a port is your call |
| label a process, tokens and devices, the journal, tmux config, plugin install/update, stopping Argus | ❌ | Settings — each changes who can reach what |

## Letting some through without asking

**Settings → Agents** has a box for every action an agent can request. Ticked, it is done on
request straight away — you still get the bell saying it was done; unticked, you get Do it / No
first. Any of them can be ticked, the risky ones too (marked *risky*: they delete files, end work
or let agents loose) — so a team can be started or restarted by an agent with nobody at the
screen. A team whose agents ask nobody (*everything*) also needs *Start an agent with no questions
at all* ticked. The boxes are kept on the machine, in the preferences, which an agent's key can
read but never write: no agent can tick one for itself.

The same, in `~/.config/argus/config.yaml` (added to what is ticked):

```yaml
agents_without_asking: [team_pause, team_go, todo_delete]
```

The list of what can be requested is `GET /api/agent/actions`, and the `request` tool's
own list of actions; from a shell, `argus-say request <action> key=value…`.

## How a request goes

```mermaid
sequenceDiagram
  participant You
  participant A as the agent
  participant Argus
  You->>A: "start the team Kraken paper in the desk Trading"
  A->>Argus: request start_team {team, desk}
  Argus->>Argus: finds the team, its folder and goal, an agent per step
  Argus-->>You: "claude-1 asks to start the team Kraken paper in … — Do it / No"
  You->>Argus: Do it
  Argus->>Argus: the desk, then POST /api/teams with the full key
  Argus-->>You: the team's window and its agents', in Trading
  Argus-->>A: done
```

Something that cannot be done as asked — a team that does not exist, no goal, a check with no
command — is refused *before* you are asked, with the reason, so the agent can fix it.
