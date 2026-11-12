# Your computers

Your Mac or PC, connected to Argus through [argus-bridge](Syncing-a-folder) — the app that already
keeps folders in sync. Once connected, from Argus you get:

- **a terminal on that computer**, in a window of the desk, for you;
- **its browser, for the agents** on the server: a real Chrome on your desk, which an agent drives
  while you watch — to test a page, fill a portal, check what a site shows;
- **actions**: a command an agent asks to run on that computer, put to you as **Do it / No** with
  the command written out, and its output given back to the agent.

No SSH, no tunnel typed by hand, and nothing listening on the computer: argus-bridge opens one
connection to Argus, the same road the sync takes, and everything travels inside it.

## The computer decides

On the computer, argus-bridge has three switches, **all off until you turn them on**: *Browser*,
*Terminal*, *Actions*. They are checked on the computer itself — a request for something switched
off is refused there, whatever the server asks — so a stolen Argus token reaches no more than you
have switched on. Turn one off and it is off at once.

- **Browser** lends a Chrome of its own, with a profile of its own: none of your usual sessions,
  cookies or passwords. It is **not opened** when the computer connects: it starts the first time an
  agent uses it, and if you close it, it starts again the next time one does.
  **How it starts is yours to set** — *This computer → Browser settings* in the app: **Don't tell sites the
  browser is driven** (on by default; a browser that says so is refused by Google's sign-in, and so by
  Workspace and every site that signs in through Google), **which browser** (Chrome, Chromium, Edge, Brave,
  or a path), and **more switches** for it. Used from its next start.
- **Terminal** is your shell, as you, in your home folder.
- **Actions** are one command at a time, each asked of you in Argus.

## Connecting one

1. In Argus: **Settings → Computers → Connect a computer…**, give it a name, **Make the link**.
2. On that computer, **Open in argus-bridge** (or paste the link into the app). The app asks what
   to lend, everything off; switch on what you want and press Connect.
3. The sheet in Argus says *connected* as soon as it arrives.

No app yet: [download argus-bridge](https://github.com/andreaderuvo/argus-bridge/releases/latest).
From a terminal instead of the app:

```bash
argus-bridge computer '<the link>' --browser --terminal --actions
```

The connection is remembered: the app connects again when it starts, and after the network
comes back.

## From Argus

**Settings → Computers** lists each computer: connected or not, its system, since when, and what
it lends. Its buttons:

| Button | What it does |
|---|---|
| **Terminal** | a window on the desk with a shell on that computer (only when Terminal is on) |
| **Browser address** | copies the address an agent connects to (agents get it themselves too) |
| **Disconnect** | closes what it lent — its Chrome, its shells — and the app there goes off until you switch it on again |
| **Forget** | takes its key back: to connect it again, make a new link |

## Argus as an app, and its notifications

argus-bridge's **Open Argus** (its window, and its menu-bar icon) opens Argus in a window of its own —
a Dock icon, no browser tabs; you sign in once there. And while the computer is connected, every
bell of an agent — finished, failed, waiting for you — arrives as a **notification of the system**,
with no tab open and no HTTPS needed.

argus-bridge keeps itself up to date: at start and every hour it looks for a newer version, installs it
and starts again on its own, and says so in a notification. Only releases signed by the project's key
are accepted.

## A port of the server, on your computer

Where Argus shows the `ssh -N -L …` line (System → *Where it is*, and each port on the Ports list),
a connected computer also gets **Open on Mac**: that port of the server appears on `localhost` of your
Mac, through argus-bridge — the same as the SSH tunnel, with nothing typed and no SSH. Argus's own
port works the same way (the link carries your token). The ports shown are listed under the
computer in Settings → Computers, each with ✕ to stop.

## When something goes wrong

- **A question on the notification.** A command an agent asks to run (*Do it / No*) reaches the Mac's
  notification with its answers: **Do it** on the button, **No** on close; a click on the text opens
  Argus. Only for a question that computer was shown, and the first answer — there or in Argus — stands.
- **macOS asking "Allow?"** A command that reads Documents, Desktop or another app's data makes macOS
  ask, and the agent waits until someone answers. *This computer* in the app says so when Terminal or
  Actions are on and the app has no **Full Disk Access**, with a button to the setting: give it once and
  it never asks again.
- **Google refusing to sign in** ("this browser or app may not be secure"): the browser was telling pages
  it is driven. From argus-bridge 0.1.12 it does not (*Browser settings*, on by default); the browser tools
  say so to the agent when they meet that page, instead of a sign-in failing with no reason.
- **The browser refusing.** When the lent browser cannot start, `computers` says so — *but the browser is
  not working: …* — with the reason in full, and the browser tools pass the same reason on. A Chrome left
  on the app's browser profile by an earlier run is taken over, or ended and started again (0.1.8).

## Signing agents in with your saved logins

*"I am tired of typing passwords — read them from there."* argus-bridge signs an agent in with the logins
you already keep, the way the password managers do it for agents in 2026 (1Password's Secure Agentic
Autofill, Bitwarden): **the password never enters the agent** — argus-bridge types it into the page on your
computer; **only on its own site** (the login of `example.com` is never typed on another); **you allow
it there** — *Allow once*, *Always for this site*, or *No*, or never asked if you switch on *Without asking me*; **every use in the Journal** (site, account,
where it came from — never the password); **nothing leaves your computer**: no password passes through
Argus or the server.

Where the logins come from (*This computer → Logins for agents* in the app, off until switched on):

- **argus-bridge's vault**: on a Mac **its own sealed file** (encrypted, readable by you only) — the
  Keychain asks again after every update of an app without an Apple Developer ID, once per login, and
  stops an agent waiting for a click; elsewhere, or by choice (*Move to the Keychain*), the **system's
  keychain** (macOS Keychain, Windows Credential Manager, the Secret Service on Linux). Add one by hand, or **import the export of your password manager** — Chrome
  (*Settings → Passwords → Export*), Apple Passwords (*File → Export All Passwords*), Firefox, Bitwarden,
  1Password all write the same kind of CSV. The app offers to move the file, which holds every password in
  the clear, to the trash afterwards.
- **1Password**, read when needed through its command line (*Integrate with 1Password CLI* in its app):
  nothing copied.
- **One-time codes**: a key kept with the login (or 1Password's own) fills the 6-digit code too.
- **A code of yours** for a login (*add a code* on its row, or when adding it): tell an agent *"sign in
  with WORK"* and it uses that login, without ever seeing the account. It also says which one when a
  site has several accounts. A code fills nothing on another site than its login's.

Safari's and iCloud's passwords cannot be read by any app but Apple's: export them from the Passwords app.

The agent: `browser_login` on the sign-in page (`code` when you named one, `account` when the site has
several), then presses the
page's button itself; on a two-step sign-in, once per step.

## For agents

**The browser is a set of tools every agent has**, in the Argus plugin — no setup, nothing to install:

| Tool | What it does |
|---|---|
| `browser_open` | opens a page in the agent's tab of your browser (and waits for it) |
| `browser_look` | a screenshot, the title and address, the page's text, and every link, button and field **numbered** |
| `browser_click` | a real mouse click on a number from `browser_look`, or on the words it shows |
| `browser_type` | types into a field (by number or label); `enter` presses Return. Passwords and MFA stay yours |
| `browser_eval` | runs JavaScript in the tab and gives the value back |
| `browser_tabs` | the tabs open, the agent's marked |
| `browser_login` | signs in on the page shown, with the person's saved login — typed by argus-bridge, never seen by the agent (see below) |

So *"open the lab's portal in my browser and tell me what it shows"* is one sentence to any agent. Each
call asks Argus where the browser is at that moment: Chrome restarted on the Mac, or the Mac
reconnected, changes nothing for the agent. From a shell: `argus-say browser open|look|click|type|eval|tabs`.


- `computers` (MCP), `argus-say computers`, `GET /api/computers` — each computer, what it lends,
  and `endpoint`: the browser's address, `ws://127.0.0.1:<port>/devtools/browser/<id>`. Use it with
  Playwright (`chromium.connect_over_cdp(endpoint)`), Puppeteer (`browserWSEndpoint`) or
  chrome-devtools-mcp (`--wsEndpoint`).
- `request` with action **`computer_run`** `{computer, command, cwd?}` — you get Do it / No in
  Needs you and in the corner, with the command in full; the output and exit code come back in
  `request_status`. It is one of the dangerous actions (red), so it is asked unless you tick it in
  Settings → Agents.

The browser's address answers only its own path, whose id is a secret Chrome made up, and its
pages'. The lists under `/json`, which would give the id away, are refused — so another user of a
shared server who finds the port has nothing to connect to.

## What a PWA cannot do, and why this exists

A page — even Argus installed as an app — cannot open an SSH connection or start a program on your
computer: browsers keep web pages away from sockets and processes on purpose. argus-bridge is the
small native program that may, and only what its switches allow.
