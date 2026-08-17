# Reaching it from outside

Argus listens on plain HTTP and has one token. That is fine on a LAN or a VPN and not fine
on the open internet, so the question is how the phone gets to the machine.

## Tailscale — the one to pick for a phone

Install it on the machine and on the phone and they are on the same private network
wherever either of them is. Then:

```bash
tailscale serve --bg 8090      # https://<machine>.<tailnet>.ts.net
```

`serve` puts a real certificate in front of it, which also unlocks the things HTTPS gates:
an installable PWA, the clipboard API, the in-app QR scanner. Nothing is exposed to the
internet — only devices on your tailnet can reach it.

`tailscale funnel` *does* expose it publicly. Don't, not with a shell behind it.

## An SSH tunnel — nothing to install

```bash
ssh -N -L 8090:127.0.0.1:8090 you@machine    # then open http://127.0.0.1:8090
```

Perfect from a laptop, awkward from a phone.

## A reverse proxy with TLS

Caddy needs no WebSocket configuration:

```caddy
argus.example.com {
    reverse_proxy 127.0.0.1:8090
}
```

nginx does, and it needs the read timeout raised or a quiet terminal drops every minute:

```nginx
location / {
    proxy_pass http://127.0.0.1:8090;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;
}
```

Serve it at the **root of a name**, not under a path: the app asks for `/api/...`
absolutely, so `example.com/argus/` will not work. If the proxy is reachable from the
internet, put a second lock in front — basic auth, an identity provider, Cloudflare Access
— because Argus's own lock is a single token with no rate limiting behind it.

## Cloudflare Tunnel

`cloudflared tunnel --url http://127.0.0.1:8090` works and takes a minute, but it publishes
a shell to the whole internet behind that one token. Put Cloudflare Access in front of it.

## When only one direction works

Everything above is about a browser reaching this machine. There is a case where nothing
above can help, and it is common enough to be worth its own answer: **the network only goes
one way.**

Measured on the pair this was written for — two boxes on the same wire, the same /25, each
with the other's MAC in its ARP table, and one of them refusing everything inbound. From one
side you can SSH to the other and not back. No configuration on the far side changes that,
because the far side never gets to send the first packet.

So a machine can announce itself instead, opening the connection in the direction that
already works:

```yaml
# on the machine nobody can reach
report_to:
  url: http://board.internal:8070
  token: <the board's registration token>
  name: gpu2                        # what you want it called on the board
  reach: http://gpu2.internal:8090  # where a browser should go, when it can
  every: 10
```

What it sends is exactly what `GET /api/overview` answers — hostname, uptime, load, memory,
the fullest disk, and the session names with which of them is ringing. No file, no path, no
token, no command. It is **off unless you configure it**, because a machine that phones a
board you did not set up is a surprise.

This is not a trick invented here: it is what Prometheus does in agent mode, and what every
dial-out agent does — Tailscale, Cloudflare Tunnel, Teleport, a kubelet registering with its
API server. **Local pull, remote push.**

The reply to that announcement is also the only channel back to such a machine, which is how
[a board can ask it to start or stop something](Security#for-a-machine-the-board-cannot-reach)
— bounded by the same list, and off unless you say `obey_board`.

Note what this does *not* fix: it makes the machine visible on a board, not reachable by your
browser. `reach:` has to be an address your own device can open, which usually means the
board and the machines are on the same VPN.
