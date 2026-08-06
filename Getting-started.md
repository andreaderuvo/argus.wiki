# Getting started

```bash
git clone https://github.com/andreaderuvo/argus && cd argus
pip install -r requirements.txt
python3 -m app.main --allow-write        # prints a URL with a token in it
```

Open the URL it prints. On first run it writes `~/.config/argus/config.yaml` with a fresh
64-character token; that file is the only credential and is never in the repository.

`--qr` prints a QR code to photograph with a phone. Settings → *Open on another device*
shows the same code from inside the app.

## Requirements

- **Python 3.11+** — the PTY bridge uses `os.login_tty`
- **tmux** — any recent version
- Optional: **pandoc** (Word documents), **pdftotext** from poppler (searching PDFs).
  Without them those files still open, they are just plainer.

No build step, no database, no bundler: the frontend is plain ES modules and the
dependencies are vendored.

## Configuration

Everything is a config key and a command-line flag with the same name.

| Key | Default | What it does |
|---|---|---|
| `listen` | `127.0.0.1:8080` | address and port |
| `token` | generated | the only credential |
| `roots` | `~` | the only paths that can be read at all |
| `allow_write` | `false` | rename, move, delete, upload, save |
| `allow_proxy` | `false` | reverse-proxy a loopback port |
| `include_mounts` | `false` | add every mount point to the roots |
| `tmux_socket` | tmux's default | which tmux server to drive |
| `resize_policy` | `adapt` | `adapt`, `preserve`, `auto` — who sets the window size |
| `max_preview_bytes` | 2 MiB | past this a text file arrives as its tail |
| `max_upload_bytes` | 0 | per-file upload cap, 0 for none |

## Running it as a service

```ini
[Unit]
Description=Argus
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 -m app.main
WorkingDirectory=/path/to/argus
Restart=always
```

Save as `~/.config/systemd/user/argus.service`, then:

```bash
systemctl --user enable --now argus
sudo loginctl enable-linger $USER      # or it stops at your last logout
```

## Finding your way back here

The GitHub mark in the top bar opens this wiki, the repository and the landing page. The
documentation is meant to be one tap from wherever you are, rather than something to go
and look for.
