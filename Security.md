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
