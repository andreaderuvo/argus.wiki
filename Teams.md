# Teams

Agents taking turns on one goal, with a check between turns, directed by Argus — on the server,
so a team goes on with every browser shut.

## Starting one

**Team** in the desk's toolbar asks three things.

1. **What should the team get done?** In words: *make the alignment faster without changing its
   results*. The template follows from the words — *faster* means Optimise, *crash* means Fix a
   bug, *paper* means Write — and a card changes it.
2. **Who does what.** An agent for each role from your launchers, a different one per role where
   there is a choice. When the folder is a git repository, the one who changes code works **in
   its own copy** (a worktree on a branch `team/<name>`), so your checkout is not touched. How
   much the agents may do without asking is said once (ask me / edit files freely / everything)
   and turned into each agent's own option — `--permission-mode acceptEdits`,
   `--dangerously-skip-permissions`, Codex's sandbox — only where its version has it.
3. **How much it goes on alone.**
   - *Ask me at the end of each round*: you press **Continue**. The safest way to start.
   - *Go on, stop if something goes wrong*: two failed checks in a row, or the team says a person
     must decide.
   - *Go on until the goal*: until the judge says it is done, or the rounds run out (10 by
     default).

For work with a right answer there is **the check**: a command whose result decides — tests, a
benchmark. It is suggested from the folder (`cargo test --release`, a benchmark script,
`python3 -m pytest -q`, `npm test`, `make test`) and you can write your own.

## The templates

| | Flow | Who decides |
|---|---|---|
| **Optimise** | executor → check → reviewer | the reviewer, from the change and the numbers |
| **Fix a bug** | executor → check | the check: it passes, the bug is fixed |
| **Build and review** | executor → reviewer | the reviewer |
| **Write** | researcher → writer → critic | the critic |

A round is one pass through the flow. The judge ends it with a verdict: **OK** (keep it, next
step), **REDO** (say what is wrong), **DONE** (the goal is met), **BLOCKED** (a person must
decide). A failed check is not worth a review: the round goes straight back to the executor,
with the failure in front of it.

## How it works

- **The log is a file in the project**, `TEAM.argus.md`. Every turn is appended there
  (`@TURN who=… round=… status=…` … `@END`), and so is every check result and every decision
  Argus takes. It is what the agents read before each turn, and what you read to know what
  happened. Nobody reads a screen.
- **Argus directs.** It types a role's prompt into its session, waits for that role's turn to
  appear in the log, runs the check when the flow says so, and moves on. The agents do not talk
  to each other; each is told to write its turn and stop.
- **The check runs in a session of the team's own**, `<team>-check`, as if you had typed it: you
  can watch it, and stop it. Its exit code decides PASS or FAIL; the last lines of its output go
  in the log.
- **An agent that stops without writing its turn** is reminded once, after two minutes; after
  five, you are asked.

## Watching it

A line over the desk: the flow, with whose turn it is (a pulse while an agent works, amber when
it has stopped), the round, the last check (PASS or FAIL, and how long it took), and
**Continue**, **Pause** (the turn under way finishes; nothing new starts), **Stop**, **Log** and
**Story** — what happened, in words. When the team needs you, the line turns amber and the bell
rings with the reason.

## What it will not do

Only the full token, and only with `--allow-write`: a team writes its log into the project and
can make a worktree, and its check is a command line. An agent's key cannot start one.

The API: `GET /api/teams`, `GET /api/teams/suggest?path=&goal=`, `POST /api/teams`,
`POST /api/teams/{id}/go|pause|stop`, `DELETE /api/teams/{id}`. See [The API](The-API).
