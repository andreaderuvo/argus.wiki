# Teams

Agents taking turns on one goal, with a check between turns, directed by Argus — on the server,
so a team goes on with every browser shut.

## Starting one

**Team** in the desk's toolbar asks three things, and one place.

**The folder is required.** A team writes its log and its files there, so it is chosen, never
defaulted to your home: the desk's own folder is suggested when it has one, otherwise the box is
empty and *Start the team* stays off until you write one. A folder that does not exist yet is
made, inside the folders Argus serves.

1. **What should the team get done?** In words: *make the alignment faster without changing its
   results*. The template follows from the words — *faster* means Optimise, *crash* means Fix a
   bug, *paper* means Write — and a card changes it.
2. **Who does what.** An agent for each role from your launchers, a different one per role where
   there is a choice. When the folder is a git repository, each agent has an *in its own copy*
   box: ticked, it works in a worktree on a branch `team/<team>-<step>`, so your checkout is not
   touched. The templates tick it for the executors of Optimise, Fix a bug and Tournament and the
   coder of Feature with tests; in Build and review and Split the work nobody gets one, and the
   agents work in your checkout. How
   much the agents may do without asking is said once (ask me / edit files freely / everything)
   and turned into each agent's own option — `--permission-mode acceptEdits`,
   `--dangerously-skip-permissions`, Codex's sandbox — only where its version has it.
3. **How much it goes on alone.**
   - *Ask me at the end of each round*: you press **Continue**. The safest way to start.
   - *Go on, stop if something goes wrong*: two failed checks in a row, or the team says a person
     must decide.
   - *Go on until the goal*: until the judge says it is done, or the rounds run out (10 by
     default, 30 at most). Two failed checks in a row still stop it, as they stop the one above.

   Whatever you chose, a **BLOCKED** verdict stops the team and asks you; **Continue** then goes
   on as if the judge had said OK.

For work with a right answer there is **the check**: a command whose result decides — tests, a
benchmark. It is suggested from the folder (`cargo test --release`, a benchmark script,
`python3 -m pytest -q`, `npm test`, `make test`) and you can write your own.

## The templates

A team is a **graph**: steps, and arrows between them. Each template is one, ready to change.

| | Shape | Who decides |
|---|---|---|
| **Optimise** | executor → check → reviewer | the reviewer, from the change and the numbers |
| **Tournament** | planner → two executors **in parallel**, each with its own check → join → reviewer | the reviewer keeps the better of the two |
| **Split the work** | planner → two executors **at once in the same folder**, each on the files it was given → join → check → reviewer | the check, then the reviewer |
| **Fix a bug** | executor → check | the check: it passes, the bug is fixed |
| **Feature with tests** | planner → coder → check → reviewer → docs | the tests, then the reviewer |
| **Build and review** | executor → reviewer | the reviewer |
| **Write** | researcher → writer → **two critics in parallel** (method, style) → join | the critics |

A round is one pass through the graph: going back to a step that already ran this round starts
the next one. The judge ends its turn with a verdict: **OK** (keep it, next step), **REDO** (say
what is wrong), **DONE** (the goal is met), **BLOCKED** (a person must decide). A failed check is
not worth a review: the arrow marked *fail* goes straight back to whoever wrote the code, with
the failure in front of it.

## Changing the graph

The sheet draws the team. **Click a step** and a panel opens under the picture:

- its **name**, its **role** (executor, reviewer, planner, writer, critic, tester…), whether it
  **judges**, and its duty in your own words if the role's usual one is not it;
- for a check, the **command** and whose work it checks;
- its **arrows**: a condition (*always*, *if PASS*, *if REDO*…) and where it goes — change,
  remove, add;
- **+ agent after**, **+ agent in parallel**, **+ check after**, **+ join after**, *the team
  starts here*, and **Remove this step** (its arrows are wired around it).

Two steps side by side start together; a **join** waits for every arrow coming in. Argus checks
the graph before starting it — an arrow to a step that is not there, a step that would start
itself again for ever (an arrow back into itself with no condition), a join nothing leads into,
no step to start from, more than 12 steps or 8 agents — and says what is wrong. It does not
look for a step nobody reaches: that one simply never runs.

**Save as my model** keeps the shape (not the sessions) as a card of your own, next to the
templates, on every device.

**Where a card comes from** is on it: **Argus** for the templates, **yours** for what you saved,
the **pack's name** for what a pack brought, **team.yaml** for the project's own. Yours can go:
the ✕ on a model's card forgets it, *Forget this role* in a step's panel forgets a role, and
**Remove a pack…** takes back exactly what a pack brought — never a role or model you already had
under the same name. Teams already started are not touched.

**Packs** are roles and models in one JSON or YAML file, to share or download: **Examples…** lists
the ones this copy ships (trading research, security review, paper review), **Open a file…** takes
one from disk, **Export mine** writes yours. A model in a pack may carry a **goal**: choosing its
card fills the goal box when it is empty, never over words you typed. Nothing in a pack is ever a
default.

**A team as YAML.** A `team.yaml` in the folder (or at the top of its repository) is offered as a
card; **Save as YAML** writes the team you drew as one:

```yaml
name: Quick fix
goal: fix the crash on empty input
steps:
  fixer: {role: executor, worktree: true}
  tests: {check: pytest -q, of: fixer}
flow:
  - fixer -> tests
  - tests -> done if PASS
  - tests -> fixer if FAIL
```

**Roles of your own.** Write a step's duty, then **Save as a role of mine**: the name, the duty
and whether it judges are kept with your preferences (`teamRoles`), and offered under *your
roles* in every team, on every device. A duty can name the agent's own skills — *"use your
/security-review skill on the diff"*.

A step added with **+ agent in parallel** takes the *in its own copy* setting of the one beside
it. Ticked, two executors try two ideas in the same project, each in its worktree
(`team/<team>-<step>`), without touching each other or your checkout; unticked, as in Split the
work, they share the folder and the planner's file list is what keeps them apart.

## How it works

- **An agent starts when its turn first comes**, not all at once with the team, and its first
  prompt travels **on its command line** (`claude "…"`, `codex "…"`, `gemini -i "…"`): it runs it
  once the agent is ready, whatever the agent asks first. Before that, the team's folder is
  recorded as trusted in Claude Code and Codex — what you would answer to "trust this folder?".
  Typing the first prompt into a session that was still asking that question is how agents used
  not to start at all. Its window opens in the team's desk.
- **Stop** asks whether to end the team's sessions too — its agents and its checks, with what runs
  in them. The log, the files and any worktree stay.

- **The log is a file in the project**, `TEAM.argus.md`. Every turn is appended there
  (`@TURN who=… round=… status=…` … `@END`), and so is every check result and every decision
  Argus takes. It is what the agents read before each turn, and what you read to know what
  happened. Nobody reads a screen.
- **Argus directs.** It types a role's prompt into its session, waits for that role's turn to
  appear in the log, runs the check when the flow says so, and moves on. The agents do not talk
  to each other; each is told to write its turn and stop.
- **Each check runs in a session of the team's own**, `<team>-<step>`, as if you had typed it: you
  can watch it, and stop it. Its exit code decides PASS or FAIL; the last lines of its output go
  in the log.
- **An agent that stops without writing its turn** is reminded once, after two minutes; after
  five, you are asked.

## Watching it

**The team is a window of the desk**, opened with it: its graph, large and live — whose turn it is
(a pulse while an agent works, amber when it has stopped) — the round, the last check (PASS or
FAIL, and how long it took), **Continue**, **Pause** (the turn under way finishes; nothing new
starts), **Stop**, **Log** (opened beside) and **Story**, what happened in words. Moved, resized and
tiled like any other window. Over the desk a compact line per team says the same in one row, with
**Graph** to open the window again if you closed it. When the team needs you, the line turns amber
and the bell rings with the reason. A team shows in the desk it was started from.

## What it will not do

Only the full token, and only with `--allow-write`: a team writes its log into the project and
can make a worktree, and its check is a command line. An agent's key cannot start one.

The API: `GET /api/teams`, `GET /api/teams/suggest?path=&goal=`, `POST /api/teams`,
`POST /api/teams/{id}/go|pause|stop`, `DELETE /api/teams/{id}`. See [The API](The-API).
