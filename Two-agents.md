# Two agents on one job

Handing work from one session to the next is a [baton](Sessions-and-the-terminal#two-agents-one-job):
one sentence, one pointer, one direction. This page is about the other shape — two agents
working towards **one goal** over time, with roles.

It is one button: **Two agents**, in the desk's toolbar, on any desk with two terminals
open in it.

## There is no protocol, and that is the design

Two agents on the same machine already share a filesystem. What you can arbitrate with is
a file both of them can read, so that is what this is: the button writes
**`PLAN.argus.md`** into the desk's folder and sends each agent a prompt that points at
it.

Nothing is installed inside the agent. Nothing is asked of it that it cannot already do —
read a file, write a file, end on a sentence. That is why the same two patterns work with
Claude Code, Codex, Gemini, Aider or a script that reads its own instructions, and why
there is no integration to break when one of them changes.

The rules live in the prompts because there is nowhere else to put them: you cannot
enforce anything on an agent you do not control, you can only give it an instruction
simple enough that it cannot be misread.

## The two patterns

### Together, without stepping on each other

Both work towards one goal. The plan file carries:

```
## Goal      one paragraph, agreed
## Files     every file that will be touched, each with one owner
## Doing     what each of you is on right now
## Done      finished, with what changed
## Blocked   what you need from the other, and why
```

Two rules do the work. **Ownership is by file, not by task** — two agents can agree on who
does what and still both edit the same module. And **if you need something that is not
yours, write it down and stop**, which turns a collision into a line in a file instead of
a lost afternoon.

One prompt goes to both, through the chain — chained on for the send and off immediately,
because leaving it on is the one way this could quietly ruin an afternoon. The two agents
differ only in which name the plan gives work to, so there is nothing to word differently.

### One builds, the other reviews

One writes and never marks its own work correct. The other reads the diff — the diff, not
the description of it — and never edits the work.

**Where the review goes.** Into `REVIEW.argus.md`, beside the plan, replaced each round.
This is the question the pattern has to answer and it is worth being blunt about why: the
two agents cannot see each other's terminals. A review printed into the reviewer's pane is
a review nobody reads, and telling the builder it is "above" — as an earlier version of
these prompts did — is simply false. So it is a file: one writer, one reader, and something
still there tomorrow.

Ownership, as everywhere else here, is by file:

| | writes | reads |
|---|---|---|
| **the builder** | the code, and `## Goal` in the plan | `REVIEW.argus.md` |
| **the reviewer** | `REVIEW.argus.md`, and `## Rounds` in the plan | the diff, the plan |

The reviewer then finishes **in its terminal** with one line:

```
"VERDICT: OK"   followed by what convinced you
"VERDICT: REDO" followed by the single most important thing to fix first
```

In the terminal, not only in the file, because that line is the one thing Argus reads —
see below.

`{review}` is a placeholder like `{plan}`: filled in from the situation, always the desk's
folder, so a prompt you write yourself can name it too.

## The desk says a pair is on it

A note appears in the toolbar: the pattern, who builds and who reviews, and how long since
either of them wrote to the plan.

It reads the **file**, not a flag somebody set. A flag says what was started; what you want
to know is what is *happening*. After twenty minutes of silence the note turns amber —
which is the moment worth putting on screen, because both terminals still look busy and
the pair has stopped. Clicking the note opens the plan.

## Closing the loop

Two sentences, one shape. The reviewer ends its turn on `VERDICT: OK` / `VERDICT: REDO`; the
builder ends its turn on `HANDOVER: READY`, followed by one line on what changed. Both are as
readable by a machine as by a person, which is the whole of the integration — no agent has to
speak a protocol, only to end on a sentence it was asked to end on.

Argus keeps whose turn it is:

```
builds  --HANDOVER: READY-->  reviews  --VERDICT: REDO-->  builds
                              reviews  --VERDICT: OK---->  rings, and stops
```

Only the agent whose turn it is can end the turn. The builder quotes the review back at
itself constantly and a quotation is not a verdict; a reviewer saying HANDOVER has misread
its instructions. Both are ignored.

**The builder goes first.** With the loop armed, starting a pair sends only the builder its
prompt — the reviewer would otherwise review a change nobody has made yet, which it did, and
it dutifully reviewed the empty repository. The reviewer's prompt is what it gets when there
is something to look at.

It is:

- **off** unless you tick it when you start the pair,
- **per desk**,
- **counted** — you set how many rounds, the note shows how many are left *and who it is
  waiting on*, and clicking the note stops it there and then. Every pass costs a round, so a
  pair that settles into agreeing with each other still runs out.

Two agents bouncing a change between them for six hours while nobody is watching is not a
feature, it is a novel way to spend money. The cap is the difference between the two.

### What it will not do, on purpose

- **A verdict in the first twenty seconds after a hand-back is ignored.** The reviewer's
  prompt quotes both verdict lines, and a terminal echoes what is typed into it — without
  the pause the loop reads its own instructions and answers them.
- **The first sweep of a session hands nothing on.** Attaching replays the scrollback, so
  otherwise reloading the page would spend a round on a verdict from ten minutes ago.
- **Two verdicts word for word identical, one after the other, count as one.** Argus
  attaches a real tmux client, and a tmux client is a full-screen program: a row number
  there is a position on the screen, not a place in the history, so the sentence is the
  only thing that does not move under you. The cost is a missed round — the right way to
  be wrong for something that runs unattended.
- **Only the reviewer's verdict counts.** The builder quotes the review back at itself all
  the time, and a quotation is not a verdict.
- **It does not read the review file.** The verdict line is the whole of the machine-readable
  part; what the review *says* is between the two agents, and a program that started
  interpreting it would be a third opinion nobody asked for.

## The prompts are yours

They arrive in your [prompt library](Sessions-and-the-terminal#prompts) in two
groups — *Two agents · together* and *Two agents · one reviews* — and they are ordinary
templates. Open them, read exactly what your agents are being told, change the wording,
keep your own version.

The set it ships with cannot be deleted, so the button always has something to send.
Editing one clears its *stock* mark, and that is also how an unedited copy gets brought up
to date when a wording improves: only untouched ones are refreshed, so your words are never
overwritten.

If you rewrite the reviewing prompt, keep the verdict line — it is the one sentence the
loop reads.

## Before you use it in anger

- **The referee that matters is not the other model.** An LLM judging an LLM is a weak
  judge. Ground the round in something that cannot be talked round: your test suite, the
  diff, a script that either exits zero or does not.
- **Watch the first few rounds.** The loop is worth switching on once the wording has
  proved itself, not before — a wrong prompt repeated six times is a faster way to be
  wrong.
- **Two agents editing one repository is still two agents editing one repository.** The
  plan is an agreement, not a lock.
