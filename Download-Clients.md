# Download Clients

Media Centarr talks to your download client via Prowlarr for the *grab* step — this works with any client Prowlarr supports. For the live queue view and in-app cancel button on `/download`, Media Centarr needs a direct driver for that client; currently **only qBittorrent has a driver**.

**Using any other client still works end-to-end.** Grabs go through Prowlarr, files land in your watch directory, and the library ingests them. The only thing missing is the live queue view.

[![Download client settings](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/settings-download-clients.png)](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/4k/settings-download-clients.png)

Once Prowlarr and your download client are configured, the **Download** page gives you brace-expansion search syntax (`Title S01E{01-10}` fans out into ten parallel searches) and — for supported clients — a live queue of active grabs.

[![Download page](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/download.png)](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/4k/download.png)

Searches surface results grouped by query — each expansion runs in parallel — with per-result indexer, size, seeder/leecher counts, and one-click selection before grabbing.

[![Download search results](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/download-search.png)](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/4k/download-search.png)

## Clients that work today

| Client | Grabs (via Prowlarr) | Live queue view |
|---|---|---|
| qBittorrent | ✅ | ✅ |
| Transmission | ✅ | — (driver wanted) |
| Deluge | ✅ | — (driver wanted) |
| rTorrent / Flood | ✅ | — (driver wanted) |
| µTorrent | ✅ | — (driver wanted) |
| Aria2 | ✅ | — (driver wanted) |
| SABnzbd | ✅ | — (driver wanted) |
| NZBGet | ✅ | — (driver wanted) |
| Anything else Prowlarr supports | ✅ | — |

## Requesting a driver

If you'd like the in-app queue view for a specific client, [open a GitHub issue](https://github.com/media-centarr/media-centarr/issues/new) mentioning:

- Which client (and version).
- Which credentials / host setup you have available.
- Willingness to test a pre-release driver against your setup.

The driver layer is a small, pluggable behaviour — adding a new client is a contained piece of work. Driver authorship details are in the [contributor docs](https://github.com/media-centarr/media-centarr#for-contributors).

## Configuring the client inside Prowlarr

Each client has its own set of fields in Prowlarr's **Settings → Download Clients → Add** dialog.

### qBittorrent

| Field | Value |
|---|---|
| Host | `localhost` (or your Docker host IP) |
| Port | `8080` (default Web UI port) |
| Username | your qBittorrent username |
| Password | your qBittorrent password |
| Category | `media-centarr` (optional, for organisation) |

In qBittorrent, set the default save path (or the category save path if you set a category) to a directory inside one of your Media Centarr watch directories (Settings → Library → Watch Directories).

#### Running qBittorrent in Docker

If you don't have qBittorrent installed yet, the fastest path is the bundled [prowlarr-stack template](https://github.com/media-centarr/contrib/tree/main/prowlarr-stack). It brings up Prowlarr + qBittorrent + FlareSolverr in one `docker compose up -d` and auto-registers qBittorrent with Prowlarr via its `scripts/link` helper. See the [Quickest start](Prowlarr-Integration#quickest-start-the-contrib-stack) section of the Prowlarr Integration page.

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

## Configuring the in-app queue view (qBittorrent only)

If you want the `/download` page's live queue and in-app cancel, give Media Centarr direct credentials for qBittorrent in **Settings → Acquisition**, in the **Download Client** subform:

- **Type:** qBittorrent
- **URL:** e.g. `http://localhost:8080`
- **Username / Password:** your qBittorrent Web UI credentials

Press **Detect from Prowlarr** to auto-fill the URL, username, and password from Prowlarr's configured download client — saves you the second typing if Prowlarr already knows where qBittorrent lives.

Click **Test connection** when you're done. The `/download` page (Download link in the sidebar) only appears once the test passes.

### Why passwords are UI-only

The download-client password is the one setting that is never read from TOML by design — it has to be set in the UI. This prevents accidental commits to dotfiles or inclusion in config backups.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — the routing piece.
- **[Release Tracking](Release-Tracking)** — what sends grabs automatically.
