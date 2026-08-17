# Security

**Argus is remote shell access.** Anyone holding the token can run anything the user
running Argus can run. Treat it exactly like an SSH private key.

## What protects it

- **One token**, 64 hex characters from `secrets.token_hex`, compared in constant time.
  Every route and every WebSocket is behind it.
- **Safe defaults**: loopback only, read-only, no proxying, no extra mounts. Everything
  that can change the machine is opt-in.
- **A path jail** that canonicalizes before comparing, so neither `../../etc/passwd` nor a
  symlink pointing out of a root gets through. A path outside the roots is refused
  identically whether or not it exists, so the API cannot be used to map the filesystem.
- **Rendered documents are sandboxed** into an opaque origin, so somebody else's HTML
  report cannot read the token out of localStorage. Markdown is escaped before rendering
  and `javascript:` links are stripped.
- **Nothing is proxied** unless proxying is on and that port was opened by hand, and what
  is forwarded carries neither the token in the query nor the `Authorization` header — the
  service behind the proxy, and its log, never see the credential.
- **The tmux config is validated on a throwaway server** before being applied to the one
  holding your sessions.

## What does not

- **No TLS.** Over plain HTTP the token crosses the network in the clear, and so does
  everything you type. Use [Tailscale, a tunnel or a reverse
  proxy](Reaching-it-from-outside) on anything but a trusted LAN.
- **The token appears in the pairing URL**, so it lands in browser history and server logs.
  Rotate it by editing `~/.config/argus/config.yaml` and restarting.
- **No rate limiting, no audit log, no second factor.** One credential, no accounts.
- Anyone with the token can read every file under the configured roots, and with
  `--allow-write`, change them.

## Rotating the token

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
# paste it into ~/.config/argus/config.yaml
systemctl --user restart argus
```

Every device then has to be paired again.

## A token that may only watch

The token in your browser opens everything: a shell, every file under the roots, writes if
they are on. That is the right shape for the person using the machine and the wrong shape
for a board watching six of them, which would then be a box containing six full keys.

So a machine can hand out weaker ones:

```yaml
token: <the real one, the one you use>
watchers:
  - name: panoptes
    token: <a different one, at least 16 characters>
```

A watcher token opens exactly one door, `GET /api/overview`, and that door returns what a
board needs and nothing else: the hostname, uptime, load, memory and swap, the disk in the
most trouble, and the list of tmux sessions with which of them is ringing. No file, no
shell, no writes, no proxy. Asked for anything else it answers **403** rather than 401,
because the token is real and the request is not.

It is refused a WebSocket outright, which is the one that would matter.

Argus will not start if a watcher token is the same as the main one, or shorter than 16
characters. Both mistakes turn the weak key back into the strong one.

