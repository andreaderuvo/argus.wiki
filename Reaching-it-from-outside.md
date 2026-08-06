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
