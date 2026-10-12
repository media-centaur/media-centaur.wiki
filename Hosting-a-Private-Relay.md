# Hosting a Private Relay

A private relay keeps your group's activity between you. One person runs it and adds the members; everyone pastes its address under **Settings → Social → Relays**. Only members can read or write, and it stores nothing but Media Centaur's activity messages — reviews, watched titles, listings — their deletions, and each member's profile (the name they publish).

The relay is [`social-relay`](https://github.com/media-centaur/social-relay): one small container or binary, one config file. This page covers the container setup. The [operating guide](https://github.com/media-centaur/social-relay/blob/main/docs/operating.md) in that repository covers the bare binary, systemd, nginx and the full configuration reference.

## What you need

- A machine reachable by every member, with a hostname pointing at it.
- Ports 80 and 443 open, or an existing reverse proxy that forwards WebSocket connections.
- Docker with Compose.
- Your npub, to be the relay's first admin: in Media Centaur, **Settings → Social → Your identity → Copy**. Members' npubs come from the same place on their installs.

## Setup

1. Create a directory and copy the three files from the repository's [`deploy/`](https://github.com/media-centaur/social-relay/tree/main/deploy) folder into it: `compose.yml`, `Caddyfile`, `relay.toml`.
2. In `Caddyfile`, replace `relay.example.com` with your hostname. Caddy obtains and renews the TLS certificate itself.
3. In `relay.toml`:
   - set `service_url` to `wss://` followed by the same hostname. This must be exactly what members will type into Media Centaur;
   - put your npub under `admins`.
4. Start it:

   ```sh
   docker compose up -d
   ```

5. Check it answers:

   ```sh
   curl -H 'Accept: application/nostr+json' https://relay.example.com
   ```

   A JSON document with `"supported_nips":[1,9,11,42,86]` and a `"version"` means the relay and the proxy are working.

6. Add each member (next section), then they add `wss://relay.example.com` under **Settings → Social → Relays**. The row reads **Connected** once the relay has accepted their key. Tell them to choose **Everyone on this relay** when they add it: every member then sees every other without adding anyone.

## Configuration

| Key | Meaning |
|---|---|
| `name` | Optional. Shown to clients that ask the relay about itself. |
| `listen` | Address the relay binds inside the container. Leave at `0.0.0.0:2170`. |
| `database` | The event database, one file on the `relay-data` volume. Leave at `/data/events.db`. |
| `service_url` | The `wss://` address members type. Scheme, host and path must match what they type; letter case and a trailing slash do not matter. |
| `admins` | npubs that may add and remove members while the relay runs, and are members themselves. At least one. |

Changes to this file take effect when the relay restarts: `docker compose restart relay`. Members are not in this file.

## Adding and removing members

Admins add and remove members while the relay runs, with the same image, from any machine, signing with their secret key. The key is under **Settings → Social → Secret key → Show secret key** in Media Centaur.

```sh
export SOCIAL_RELAY_ADMIN_KEY=nsec1...
docker run --rm -e SOCIAL_RELAY_ADMIN_KEY ghcr.io/media-centaur/social-relay members -relay wss://relay.example.com add npub1... "Alice"
docker run --rm -e SOCIAL_RELAY_ADMIN_KEY ghcr.io/media-centaur/social-relay members -relay wss://relay.example.com list
docker run --rm -e SOCIAL_RELAY_ADMIN_KEY ghcr.io/media-centaur/social-relay members -relay wss://relay.example.com remove npub1...
```

Changes apply at once. A member whose Media Centaur is already connected starts reading without reconnecting; a removed member stops receiving immediately. Members survive relay restarts.

A removed member's activity is deleted from the relay when you remove them (social-relay v0.8.0 or later; an older relay keeps it). Their Media Centaur republishes it if you add them back.

## Backup and upgrades

**Backup:** stop the relay, copy the database file off the volume, start it again. Losing the database is recoverable without a backup: every member's Media Centaur republishes its own activity to a relay that lacks it the next time it connects.

**Upgrade:** `docker compose pull && docker compose up -d`. Members' installs reconnect on their own. Withdrawing an activity needs **v0.3.0 or later**; watched messages need **v0.4.0 or later**, listings **v0.5.0 or later**, reviews **v0.6.0 or later**, and profiles **v0.7.0 or later**. Until a relay is upgraded, those are refused there (the relay row shows *blocked: kind 5 is not stored by this relay*, or *kind 32161* / *32163* / *32164* / *12160*; an older relay answers the deletion of a kind it does not know with *blocked: only the author may delete an event*) and are sent again automatically once it is.

## When a member's row is not Connected

| Row shows | Cause | Fix |
|---|---|---|
| **Rejected** | `service_url` differs from what they typed: `ws://` against `wss://`, another host, or a path on one side only. | Make the two identical, then they remove the relay and add it again. |
| **Connected** with *restricted: this key is not a member of this relay* | No admin has added their npub. The relay log (`docker compose logs relay`) shows `authenticated npub1… (not a member)`. | `members add` as above. No restart. |
| **Not connected** | DNS, TLS or the proxy. | Run the `curl` check above. |

Relay rows and statuses in general are described under [Social → Relay status](Social#relay-status).
