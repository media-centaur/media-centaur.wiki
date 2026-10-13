# Download Clients

Media Centaur sends each grab to your download client itself, shows the live queue on the Incoming page (`/incoming`) and cancels there, so it needs a direct driver for the client. Two drivers exist, one per protocol slot:

- **Torrent client:** qBittorrent
- **Usenet client:** SABnzbd

You can configure one client per protocol, and both at once. Each grab goes to the client of the release's protocol — torrent releases to qBittorrent, usenet releases to SABnzbd — under that client's **Category**, and Media Centaur shows both queues merged in Incoming's **In flight** section. Prowlarr is search only; grabs made by Media Centaur do not appear in Prowlarr's **History**.

[![Download client settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-download-clients.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-download-clients.png)

Once Prowlarr and your download client are configured, the **Incoming** page's release search gives you brace-expansion syntax (`Title S01E{01-10}` fans out into ten parallel searches) and — for supported clients — a live queue of active grabs.

Searches surface results grouped by query — each expansion runs in parallel — with per-result indexer, size, seeder/leecher counts, and one-click selection before grabbing.

[![Download search results](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/download-search.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/download-search.png)

## Supported clients

Only a client with a driver receives grabs and shows its queue in Media Centaur.

| Client | Grabs and live queue view |
|---|---|
| qBittorrent | ✅ |
| SABnzbd | ✅ |
| Transmission | — (driver wanted) |
| Deluge | — (driver wanted) |
| rTorrent / Flood | — (driver wanted) |
| µTorrent | — (driver wanted) |
| Aria2 | — (driver wanted) |
| NZBGet | — (driver wanted) |

## Requesting a driver

If you'd like Media Centaur to work with a specific client, [open a GitHub issue](https://github.com/media-centaur/media-centaur/issues/new) mentioning:

- Which client (and version).
- Which credentials / host setup you have available.
- Willingness to test a pre-release driver against your setup.

The driver layer is a small, pluggable behaviour — adding a new client is a contained piece of work. Driver authorship details are in the [contributor docs](https://github.com/media-centaur/media-centaur#for-contributors).

## Configuring the client inside Prowlarr

Registering the client in Prowlarr is optional. Media Centaur does not send grabs through Prowlarr's entry; **Detect from Prowlarr** reads it to prefill the client's address, username and category in Media Centaur, and Prowlarr's own interface uses it for grabs you make there. Each client has its own set of fields in Prowlarr's **Settings → Download Clients → Add** dialog.

### qBittorrent

| Field | Value |
|---|---|
| Host | `localhost` (or your Docker host IP) |
| Port | `8080` (default Web UI port) |
| Username | your qBittorrent username |
| Password | your qBittorrent password |
| Category | `prowlarr` (Detect copies it into Media Centaur) |

In qBittorrent, set the default save path (or the category save path if you set a category) to a directory inside one of your Media Centaur media directories (Settings → Library → Media Directories).

#### Running qBittorrent in Docker

If you don't have qBittorrent installed yet, the fastest path is the dedicated [prowlarr-stack](https://github.com/media-centaur/prowlarr-stack) repo. One `curl … | sh` brings up Prowlarr + qBittorrent + FlareSolverr + a VPN gateway, pre-registers qBittorrent with Prowlarr, and verifies VPN isolation before exiting. See the [Quickest start: prowlarr-stack](Prowlarr-Integration#quickest-start-prowlarr-stack) section of the Prowlarr Integration page.

### SABnzbd (usenet)

| Field | Value |
|---|---|
| Host | `localhost` |
| Port | `8080` |
| API Key | SABnzbd → **Settings → General** |
| Category | `prowlarr` (Detect copies it into Media Centaur) |

## Configuring your clients in Media Centaur

Give Media Centaur direct credentials in **Settings → Acquisition**. There is one subform per protocol slot; fill in the clients you use.

**Torrent Client**

- **Type:** qBittorrent
- **URL:** e.g. `http://localhost:8080`
- **Username / Password:** your qBittorrent Web UI credentials
- **Category:** the category Media Centaur files its downloads under, default `prowlarr`

**Usenet Client**

- **Type:** SABnzbd
- **URL:** e.g. `http://localhost:8085`
- **API Key:** SABnzbd → **Config → General → API Key**
- **Category:** the category Media Centaur files its downloads under, default `prowlarr`

The client puts a download's completed folder under its category, so the category's completed folder must be inside a watched media directory (**Settings → Library → Media Directories**); otherwise the file downloads but never reaches the library. A client already registered in Prowlarr normally has such a category, and **Detect from Prowlarr** fills the field from it. Clear the field to send no category.

Press **Detect from Prowlarr** on the Download clients card: each client Prowlarr knows lands on its own row as *Detected from Prowlarr, not saved*. Press **Review** on a row to open its form pre-filled with the address, username and category, check the address (Prowlarr often reports Docker-internal hostnames that don't resolve from your machine), and enter the password / API key by hand; Prowlarr never returns credentials.

Press **Save and test** in each form when you're done, or **Test** on the row later. Each slot needs its own passing test — Incoming's download features appear once Prowlarr plus at least one client have passing tests.

SABnzbd handles verification, repair, and unpacking itself; the queue shows those phases (Verifying, Repairing, Extracting) instead of a stalled bar, and the finished file imports like any other download. A download SABnzbd reports as unrecoverable (repair failed, unpack failed) is cancelled automatically and the search pivots to another release — SABnzbd's exact message (e.g. "Repair failed, not enough repair blocks") is shown on the pursuit and kept on its timeline, and the pursuit detail offers an **Open SABnzbd** link to the client's own job log. See [Troubleshooting → SABnzbd says "Repair failed, not enough blocks"](Troubleshooting#sabnzbd-says-repair-failed-not-enough-blocks).

### Why passwords and API keys are UI-only

Download-client credentials are never read from TOML by design — they have to be set in the UI. This prevents accidental commits to dotfiles or inclusion in config backups.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — the search piece.
- **[Release Tracking](Release-Tracking)** — what sends grabs automatically.
