# Download Clients

Media Centaur talks to your download client via Prowlarr for the *grab* step — this works with any client Prowlarr supports. For the live queue view and in-app cancel button on the Downloads page (`/downloads`), Media Centaur needs a direct driver for that client. Two drivers exist, one per protocol slot:

- **Torrent client:** qBittorrent
- **Usenet client:** SABnzbd

You can configure one client per protocol, and both at once. Prowlarr routes each grab to the right client by the indexer's protocol — torrent indexers to qBittorrent, usenet indexers to SABnzbd — and Media Centaur shows both queues merged in Downloads' **In flight** section.

**Using any other client still works end-to-end.** Grabs go through Prowlarr, files land in your media directory, and the library ingests them. The only thing missing is the live queue view.

[![Download client settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-download-clients.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-download-clients.png)

Once Prowlarr and your download client are configured, the **Downloads** page's release search gives you brace-expansion syntax (`Title S01E{01-10}` fans out into ten parallel searches) and — for supported clients — a live queue of active grabs.

Searches surface results grouped by query — each expansion runs in parallel — with per-result indexer, size, seeder/leecher counts, and one-click selection before grabbing.

[![Download search results](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/download-search.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/download-search.png)

## Clients that work today

| Client | Grabs (via Prowlarr) | Live queue view |
|---|---|---|
| qBittorrent | ✅ | ✅ |
| SABnzbd | ✅ | ✅ |
| Transmission | ✅ | — (driver wanted) |
| Deluge | ✅ | — (driver wanted) |
| rTorrent / Flood | ✅ | — (driver wanted) |
| µTorrent | ✅ | — (driver wanted) |
| Aria2 | ✅ | — (driver wanted) |
| NZBGet | ✅ | — (driver wanted) |
| Anything else Prowlarr supports | ✅ | — |

## Requesting a driver

If you'd like the in-app queue view for a specific client, [open a GitHub issue](https://github.com/media-centaur/media-centaur/issues/new) mentioning:

- Which client (and version).
- Which credentials / host setup you have available.
- Willingness to test a pre-release driver against your setup.

The driver layer is a small, pluggable behaviour — adding a new client is a contained piece of work. Driver authorship details are in the [contributor docs](https://github.com/media-centaur/media-centaur#for-contributors).

## Configuring the client inside Prowlarr

Each client has its own set of fields in Prowlarr's **Settings → Download Clients → Add** dialog.

### qBittorrent

| Field | Value |
|---|---|
| Host | `localhost` (or your Docker host IP) |
| Port | `8080` (default Web UI port) |
| Username | your qBittorrent username |
| Password | your qBittorrent password |
| Category | `media-centaur` (optional, for organisation) |

In qBittorrent, set the default save path (or the category save path if you set a category) to a directory inside one of your Media Centaur media directories (Settings → Library → Media Directories).

#### Running qBittorrent in Docker

If you don't have qBittorrent installed yet, the fastest path is the dedicated [prowlarr-stack](https://github.com/media-centaur/prowlarr-stack) repo. One `curl … | sh` brings up Prowlarr + qBittorrent + FlareSolverr + a VPN gateway, pre-registers qBittorrent with Prowlarr, and verifies VPN isolation before exiting. See the [Quickest start: prowlarr-stack](Prowlarr-Integration#quickest-start-prowlarr-stack) section of the Prowlarr Integration page.

### Transmission

| Field | Value |
|---|---|
| Host | `localhost` |
| Port | `9091` |
| URL Base | `/transmission/` |

### Deluge

| Field | Value |
|---|---|
| Host | `localhost` |
| Port | `8112` |
| Password | your Deluge Web UI password |

### SABnzbd (usenet)

| Field | Value |
|---|---|
| Host | `localhost` |
| Port | `8080` |
| API Key | SABnzbd → **Settings → General** |

## Configuring the in-app queue view

If you want Downloads' live queue and in-app cancel, give Media Centaur direct credentials in **Settings → Acquisition**. There is one subform per protocol slot; fill in the clients you use.

**Torrent Client**

- **Type:** qBittorrent
- **URL:** e.g. `http://localhost:8080`
- **Username / Password:** your qBittorrent Web UI credentials

**Usenet Client**

- **Type:** SABnzbd
- **URL:** e.g. `http://localhost:8085`
- **API Key:** SABnzbd → **Config → General → API Key**

If you run [prowlarr-stack](Prowlarr-Integration#connect-the-stack-to-media-centaur) on this computer, skip this: the **prowlarr-stack** card at the top of Settings → Acquisition saves both clients with their credentials in one press.

Otherwise press **Detect from Prowlarr** on the Download clients card: each client Prowlarr knows lands on its own row as *Detected from Prowlarr, not saved*. Press **Review** on a row to open its form pre-filled, check the address (Prowlarr often reports Docker-internal hostnames that don't resolve from your machine), and enter the password / API key by hand; Prowlarr never returns credentials.

Press **Save** in each form when you're done; it stores the values and tests them. **Test** on the row runs the test again later. Each slot needs its own passing test — Downloads' features appear once Prowlarr plus at least one client have passing tests.

SABnzbd handles verification, repair, and unpacking itself; the queue shows those phases (Verifying, Repairing, Extracting) instead of a stalled bar, and the finished file imports like any other download. A download SABnzbd reports as unrecoverable (repair failed, unpack failed) is cancelled automatically and the search pivots to another release — SABnzbd's exact message (e.g. "Repair failed, not enough repair blocks") is shown on the download and kept in its History, and the download's window offers an **Open SABnzbd** link to the client's own job log. See [Troubleshooting → SABnzbd says "Repair failed, not enough blocks"](Troubleshooting#sabnzbd-says-repair-failed-not-enough-blocks).

### Why passwords and API keys are UI-only

Download-client credentials are never read from TOML by design — they have to be set in the UI. This prevents accidental commits to dotfiles or inclusion in config backups.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — the routing piece.
- **[Release Tracking](Release-Tracking)** — what sends grabs automatically.
