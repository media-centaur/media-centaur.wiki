# Running as a Service

The recommended way to run Media Centaur long-term is as a **systemd user service** — it starts automatically at login, survives terminal closes, writes logs to journald, and restarts cleanly if it crashes.

The [installer](Installation) sets all of this up for you. This page covers the details and dev-time variations.

## Production (the recommended path)

After running the installer:

```sh
systemctl --user enable --now media-centaur.service
```

That's it. The service:

- Listens on `http://127.0.0.1:2160`.
- Starts at login via `systemctl --user enable`.
- Restarts automatically on crash.
- Logs to journald.

### Check status

```sh
systemctl --user status media-centaur.service
```

### View logs

```sh
journalctl --user -u media-centaur.service -f
```

### Restart (to pick up TOML config changes)

```sh
systemctl --user restart media-centaur.service
```

Settings edited in the UI take effect immediately — only TOML edits (`port`, `database_path`) need a restart. The **Settings → System → Service** card also exposes **Restart** and **Stop** buttons for the same operations without a terminal.

### Stop / disable

```sh
systemctl --user stop media-centaur.service
systemctl --user disable media-centaur.service
```

### Service file location

`~/.config/systemd/user/media-centaur.service` — pinned to `~/.local/lib/media-centaur/current/`, so new installs don't require editing the unit.

### Desktop session integration

The shipped unit declares `Wants=graphical-session.target` and `After=graphical-session.target`, plus a best-effort `ExecStartPre=` that runs `systemctl --user import-environment WAYLAND_DISPLAY DISPLAY XDG_SESSION_TYPE` before launch. This is what lets mpv open a fullscreen window when playback starts.

- On desktops that emit `graphical-session.target` (most compositors and DEs), the service starts after the GUI is up and inherits the display vars cleanly.
- On headless boxes (no compositor, terminal-only servers) the service still starts — `Wants=` is soft and the `ExecStartPre=` is best-effort. Playback simply isn't available.
- If you upgraded from a pre-display-env install and the running service was started before login, restart it once to pick up the new behavior:
  ```
  systemctl --user import-environment WAYLAND_DISPLAY DISPLAY XDG_SESSION_TYPE
  systemctl --user restart media-centaur
  ```
  Future installs and reboots don't need this — the new unit handles it.

## Remote shell (release)

To attach an IEx REPL to the running release:

```sh
~/.local/lib/media-centaur/current/bin/media_centaur remote
```

Disconnect with `Ctrl+\` (the server keeps running).

## Development

If you're building from source and want the same persistent-service experience:

```sh
scripts/install-dev
```

This installs a second systemd unit named `media-centaur-dev.service` that runs `mix phx.server` via `mise exec` (picking up the correct Erlang/Elixir versions from `.tool-versions`), and starts a named BEAM node for REPL access.

```sh
systemctl --user start media-centaur-dev     # start
systemctl --user stop media-centaur-dev      # stop
journalctl --user -u media-centaur-dev -f    # logs
```

Connect a REPL to the running dev server:

```sh
iex --name repl@127.0.0.1 --remsh media_centaur_dev@127.0.0.1
```

Disconnect with `Ctrl+\`.

## Enabling linger (run without being logged in)

By default, systemd user services stop when your session ends. To keep Media Centaur running when you're not logged in:

```sh
loginctl enable-linger $USER
```

This is a one-time setup. Check with `loginctl show-user $USER | grep Linger`.

## Reverse proxy (optional)

Media Centaur binds to `127.0.0.1:2160` — localhost only. If you want to access it over the LAN or from another room, put a reverse proxy (nginx, Caddy, Traefik) in front of it.

Basic Caddy example:

```
mediacentaur.lan {
  reverse_proxy 127.0.0.1:2160 {
    header_up Host localhost
  }
}
```

The proxy must send a local name as `Host`: `localhost`, `127.0.0.1`, or this computer's hostname. Anything else is refused with a 403, so a web page can't reach the app by pointing its own domain at this computer. nginx's `proxy_pass` already sends the upstream's address unless you set `proxy_set_header Host`.

Everyone the proxy serves is treated as this computer, with no pairing, so the access control below is the only one they meet.

There is **no built-in authentication**. If exposing beyond localhost, layer HTTP basic auth or a network-level control (VPN, LAN-only firewall rule) on top of the reverse proxy.
