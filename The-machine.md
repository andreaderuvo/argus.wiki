# The machine

![The machine at a glance](https://andreaderuvo.github.io/argus/img/system.png)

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
