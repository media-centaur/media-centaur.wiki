# Hosting a Private Relay

A private relay keeps your group's recommendations between you. One person runs it; everyone else pastes its address under **Discovery → Social → Relays**. Only the keys listed in its config file can read or write, and it stores nothing but recommendations.

The relay is [`social-relay`](https://github.com/media-centaur/social-relay): one small container or binary, one config file. This page covers the container setup. The [operating guide](https://github.com/media-centaur/social-relay/blob/main/docs/operating.md) in that repository covers the bare binary, systemd, nginx and the full configuration reference.

## What you need

- A machine reachable by every member, with a hostname pointing at it.
- Ports 80 and 443 open, or an existing reverse proxy that forwards WebSocket connections.
- Docker with Compose.
- Every member's npub: in Media Centaur, **Discovery → Social → Your identity → Copy**.

## Setup

1. Create a directory and copy the three files from the repository's [`deploy/`](https://github.com/media-centaur/social-relay/tree/main/deploy) folder into it: `compose.yml`, `Caddyfile`, `relay.toml`.
2. In `Caddyfile`, replace `relay.example.com` with your hostname. Caddy obtains and renews the TLS certificate itself.
3. In `relay.toml`:
   - set `service_url` to `wss://` followed by the same hostname. This must be exactly what members will type into Media Centaur;
   - list every member's npub under `members`.
4. Start it:

   ```sh
   docker compose up -d
   ```

5. Check it answers:

   ```sh
   curl -H 'Accept: application/nostr+json' https://relay.example.com
   ```

   A JSON document with `"supported_nips":[1,11,42]` means the relay and the proxy are working.

6. Members add `wss://relay.example.com` under **Relays**. The row reads **Connected** once the relay has accepted their key. Members also add each other under **Friends**; the relay does not do that for them.

## Configuration

| Key | Meaning |
|---|---|
| `name` | Optional. Shown to clients that ask the relay about itself. |
| `listen` | Address the relay binds inside the container. Leave at `0.0.0.0:2170`. |
| `database` | The event database, one file on the `relay-data` volume. Leave at `/data/events.db`. |
| `service_url` | The `wss://` address members type. Scheme, host and path must match what they type; letter case and a trailing slash do not matter. |
| `members` | The npubs allowed in. At least one. |

Changes take effect when the relay restarts: `docker compose restart relay`.

## Adding and removing members

Edit `members` in `relay.toml` and restart the relay. Restarting closes every connection; Media Centaur reconnects by itself within a minute, so a newly added member's row turns **Connected** without them doing anything.

A removed member's earlier recommendations stay on the relay until the same title is recommended again by them; they cannot delete them and neither can you, short of stopping the relay and deleting the database file.

## Backup and upgrades

**Backup:** stop the relay, copy the database file off the volume, start it again. Losing the database is recoverable without a backup: every member's Media Centaur republishes its own recommendations to a relay that lacks them the next time it connects.

**Upgrade:** `docker compose pull && docker compose up -d`.

## When a member's row is not Connected

| Row shows | Cause | Fix |
|---|---|---|
| **Rejected** | `service_url` differs from what they typed: `ws://` against `wss://`, another host, or a path on one side only. | Make the two identical, then they remove the relay and add it again. |
| **Connected** with *restricted: this key is not a member of this relay* | Their npub is not in `members`. The relay log (`docker compose logs relay`) shows `authenticated npub1… (not a member)`. | Add the npub and restart. |
| **Not connected** | DNS, TLS or the proxy. | Run the `curl` check above. |

Relay rows and statuses in general are described under [Social → Relay status](Social#relay-status).
