# Orchestrating several agents

Argus does not ship an orchestrator and is not going to. What it ships is the substrate one is
made of — start a thing, see who is there, hand a sentence over, ring a person — and three
worked examples in [`scripts/`](https://github.com/andreaderuvo/argus/blob/master/scripts), each about two hundred commented lines, each **run against real
tmux before being committed**. Copy one and change the middle.

The reason for examples rather than a feature: every orchestrator anybody actually wants is
shaped like their work. A fan-out for one person is a review pipeline for another and a nightly
sweep for a third, and a product that guesses which produces a wizard with nine options. Forty
lines of Python you can read is a better answer than a wizard.

## The three shapes

| | |
|---|---|
| **[`orchestra.py`](https://github.com/andreaderuvo/argus/blob/master/scripts/orchestra.py)** | *N attempts at the same problem, then a judge.* One git worktree per idea so they never edit one checkout, an agent in each, and a fourth reading the results to say which won. |
| **[`referee.py`](https://github.com/andreaderuvo/argus/blob/master/scripts/referee.py)** | *N pairs of eyes on the same artefact, then an editor, then a rebuttal.* Four referees with four different lenses on a paper, an editor who reconciles them, and — with `--rebuttal` — an author agent that answers the decision. |
| **[`fullstack.py`](https://github.com/andreaderuvo/argus/blob/master/scripts/fullstack.py)** | *Roles that stay alive and hand work to each other in order.* A backend, a frontend and a tester in one checkout: nobody builds against an API that has not been described, and the tester's failures go back to whichever side owns them, up to a cap. |

```bash
python3 scripts/orchestra.py --repo ~/work/api \
    --try "a cache in front of the query" --try "an index on the join column"

python3 scripts/referee.py --paper ~/work/cgdist-paper --rebuttal

python3 scripts/fullstack.py --repo ~/work/shop --task "saved baskets, endpoint and page"
```

Every one takes `--no-run`, which types each prompt into its agent and **leaves the return to
you**. Run them that way first: you see exactly what each agent was told, and nothing starts
working until you press Enter.

## Actually running one

**Where.** On the machine Argus runs on. The scripts call `127.0.0.1` and read
`~/.config/argus/config.yaml` themselves, so there is no address to pass and no token to
handle — and no way to drive another machine's Argus from here, which is deliberate.

**One thing to check first.** The prompts these scripts write all end *"then run: `argus-say
ring --why done`"*, so `argus-say` has to be a command the agents can actually run.
`install.sh` puts it on the PATH beside `argus`; if you are running from a clone, one line:

```bash
ln -s ~/argus/tools/argus-say ~/.local/bin/argus-say
argus-say who        # should list your sessions and end with "can start: …"
```

The last line of `argus-say who` is the launcher list, and `--launcher` has to be one of those
names exactly — the scripts check it before starting anything and tell you the list if it is
wrong.

**From a shell.** Open a shell session in Argus — or `tmux new -s orchestra` — and run it
there rather than in a terminal on your laptop. It stays in the foreground for as long as
`--minutes` allows, printing each agent as it starts and each result as it lands; run it inside
tmux and you can shut the laptop, and watch the whole thing from a phone.

```bash
cd ~/argus
python3 scripts/orchestra.py --repo ~/work/api \
    --try "a cache in front of the query" \
    --try "an index on the join column" --no-run
```

`--no-run` types every prompt into its agent and leaves the return to you. **Do this first.**
You see exactly what each one was told, nothing has started, and you press Enter in the panes
you actually want.

**From an agent.** It is a shell command, so an agent can run it — but an agent that runs a
thirty-minute blocking command is an agent that is gone for thirty minutes. Hand it to a
session of its own instead, which is one call:

```bash
argus-say start "A shell" --name orchestra --in ~/argus --run \
  --prompt 'python3 scripts/orchestra.py --repo ~/work/api --try "a cache" --try "an index"'
```

The orchestrator now has a pane in Argus like everything else: you watch it, the agent that
started it goes back to its own work, and neither is waiting on the other. Tell your agent that
in its `CLAUDE.md` and it will reach for it.

**When the names are taken.** Every script uses fixed session names — `judge`, `editor`,
`backend` — and a machine that has been worked on for a week already has one of those. They
check up front and refuse with the list, rather than finding out on the third launch and
leaving half an orchestra running. `--prefix` is the answer, and it makes two runs of the same
thing live side by side:

```bash
python3 scripts/fullstack.py --repo ~/work/shop --task "saved baskets" --prefix shop
#   -> shop-backend, shop-frontend, shop-tests
```

**What you get back.** Nothing is closed and nothing is deleted. `orchestra.py` leaves a
worktree per attempt (`git -C <repo> worktree list`) with its `RESULT.md`; `referee.py` leaves
`<paper>/reviews/<today>/`; `fullstack.py` leaves `<repo>/.handover/`. Every session is still
open, so the useful next move is usually to go and ask one of them something.

## Three constraints that shape all of them

These are properties of the substrate, not shortcuts, and anything you write will meet them.

**You cannot read what an agent said.** Argus types into a session; it cannot read one back.
Reading a pane means `capture-pane`, which is scraping a text user interface and — on at least
one machine this was tested against — a way to take the whole tmux server down. So
**coordination goes through the filesystem**: the agents write files, the orchestrator reads
files. Every serious pattern lands there, which is why the two-agent recipes have always used a
bridge file.

**There is no implicit "finished".** An agent is done when it says so, and that has to be in the
prompt: *when you have finished, write X and then run `argus-say ring --why done`*. Writing that
contract is the orchestrator's half of the work. The examples wait on the **bell stream** — an
open connection, not polling — and check the file whenever a bell arrives: the bell is the
signal, the file is the fact, and an agent that writes its result and forgets to ring is not
treated as a failure.

**Nothing retries, supervises or recovers.** A timeout fires and you are told which agent never
finished, with the path to its worktree. A real supervisor is another hundred lines of the same
kind, and it should be yours.

## What it costs to be wrong

Two brakes, and they are not security — the launcher list is that:

- **`launches_a_minute`**, twelve by default. It was six, and that was wrong: a runaway loop
  does hundreds, while a deliberate fan-out of four referees plus an editor is five in as many
  seconds. Two of the three examples tripped it halfway through and left half an orchestra
  running.
- **`relay_a_minute`**, thirty. A pokes B, B pokes A, and by morning there are nine hundred
  lines of two robots talking.

Both are config keys, because whoever runs a fan-out of twenty knows that they are.

## What one is made of

Four calls, and you have met all of them:

```python
argus.call("POST", "/api/git/worktree", {"path": repo, "branch": "try/cache"})
argus.call("POST", "/api/tmux/launch",  {"launcher": "Claude Code", "name": "cache",
                                         "path": where, "prompt": brief, "run": True})
for bell in argus.bells(since, until=deadline):     # the open connection
    ...
argus.call("POST", "/api/relay", {"to": "frontend", "text": "the contract is written"})
```

The client is [`tools/argus_client.py`](https://github.com/andreaderuvo/argus/blob/master/tools/argus_client.py) — one standard-library file, which all three import rather than copy. It reads `~/.config/argus/config.yaml` itself and prefers the [agent key](An-agent-driving-Argus) if there is one, so no token is ever passed around, and the three bugs below are fixed inside it rather than in each script.

## The bugs these examples cost, which are worth knowing

They are in the repository because they run, and getting there found three things that would
have bitten anybody writing their own:

- **A heartbeat is not a bell.** The bell stream sends one every twenty-five seconds and never
  ends. A deadline checked *between* yielded bells is therefore never checked at all: an
  orchestrator asked to wait one minute was still waiting after three. Check the clock inside
  the reader, on every line.
- **A flat socket timeout overshoots.** Forty seconds of patience when ten remain is thirty
  seconds late. Make it track what is left.
- **A multi-line prompt is one paste.** A fake agent reading with `readline()` got the first
  line and nothing else. Real agents handle bracketed paste; a shell script you write as a
  stand-in will not, and you will blame the wrong thing for an hour.

## When not to

One agent doing one job needs none of this — start it from the desk, watch it, answer it. These
are for the afternoon where three things could be tried at once, or where the thing that is
missing is a second opinion rather than more typing.
