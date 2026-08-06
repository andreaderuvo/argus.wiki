# The machine

One screen that answers "is anything about to go wrong":

- **CPU** and load, against the number of cores.
- **Memory**, with what is cached rather than lost, and **swap** — the number that actually
  matters, because a machine swapping under pressure is a machine about to crawl.
- **GPUs**, memory and temperature, when there are any.
- **Every disk**, with a plain reading of how close each is to full.
- **Uptime**, and the busiest thing on the box at the top.

## Listening ports

Every port with something listening, and what is holding it. A service bound to `127.0.0.1`
is unreachable from a phone by design — that is what binding to loopback means.

With `--allow-proxy`, Argus will stand in front of one: open the port from this screen and
it is served under `/proxy/<port>/`, inside a window or a tab. A loopback URL clicked in a
terminal does the same thing on the spot.

Nothing is proxied unless the server was started with `--allow-proxy` *and* that particular
port was opened by hand. A port bound to loopback was bound there on purpose.

### Reaching a port nobody found

The box above the list takes a port number, whether or not anything is listening on it
yet — a service that has not started, or one the scan did not see. It shows up in the
list either way, marked as opened by hand, so you can close it again.

### Rescuing a login that went to the wrong machine

The case this is really for. A tool running on the server starts a browser login whose
callback is `http://localhost:1455/…`. You do the login on your own laptop, where
`localhost` is *your* laptop, and the callback lands on nothing: **This site can't be
reached**. The port forwarding is not broken — nothing was ever forwarded to your laptop,
and nothing can be: Argus is a page in a browser, not an SSH client.

What Argus can do is stand in front of the port on its own machine. Copy the dead URL out
of the address bar, paste it into the same box, and it is forwarded — path and query
intact — to the port it was always meant for:

```
http://localhost:1455/auth/callback?code=…&state=…
        ↓
https://your-server/proxy/1455/auth/callback?code=…&state=…
```

The listener waiting inside the server gets its callback and the login completes. Doing
it by hand is the same edit, so nothing here is magic — it just saves getting the prefix
wrong while a one-time code expires.

Argus's own credentials stop at the proxy: neither the token in the query nor the
`Authorization` header reaches the service behind it, so a callback URL in somebody's log
does not carry your token with it.

### Why VS Code can make `localhost` work and this cannot

VS Code forwards a port so well that `localhost:1455` on your laptop simply works. It can
do that because it has a piece running *on your laptop*: the client opens a listening
socket on your own `127.0.0.1:1455` and tunnels it to the remote one. Something really is
answering there.

A web page cannot do this. A browser does not let a page listen on a TCP port of the
machine showing it — nobody gets to, and rightly so. Standing in front of the port from
the inside is the only move Argus has.

If you want the literal `localhost` behaviour, the program VS Code uses under the hood is
already on your machine:

```
ssh -L 1455:127.0.0.1:1455 you@server
```

While that session is open, the dead callback URL works verbatim, with nothing to rewrite.
The proxy is the answer when you have only a browser — a phone, someone else's laptop —
and the price is that the address changes.

### What this is not

A general proxy. It forwards HTTP to `127.0.0.1:<port>` on the machine Argus runs on, one
port at a time, for a browser that is already authenticated to Argus. It is not a SOCKS
proxy and cannot be one: SOCKS is a TCP listener that a client — a browser, Spotify — is
pointed at in its own settings, and none of those clients speak to Argus. For that,
`ssh -D 1080 user@server` gives you a SOCKS5 proxy on your own machine in one command,
authenticated by your SSH key, with nothing extra to run on the server.
