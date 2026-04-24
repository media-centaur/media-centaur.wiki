# Prowlarr Integration

[Prowlarr](https://prowlarr.com/) is an indexer aggregator that connects search sources (torrent / usenet indexers) to your download client. Media Centarr integrates with Prowlarr to add manual search, automated acquisition, and release-grab buttons to the UI.

**Prowlarr is entirely optional** — Media Centarr is a full library manager without it. If you don't need to search or download, skip this page.

[![Prowlarr settings](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/settings-prowlarr.png)](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/4k/settings-prowlarr.png)

## Architecture

```
Media Centarr  →  Prowlarr  →  Download client  →  watch directory  →  Media Centarr
  (search)       (indexers)   (qBit/Deluge/etc)   (Watcher picks up)
```

The critical link: **your download client must save completed downloads to a directory that Media Centarr is watching.** Otherwise the file downloads but never reaches the library.

## What you unlock

- **Release-tracking grab buttons** — tracked shows and movies expose a **Grab** button on each available release, sending the chosen result through Prowlarr to your download client.
- **Download queue view** — if you're using qBittorrent, Media Centarr's `/download` page (in the sidebar) shows live download progress and lets you cancel. Other clients are one driver away — see [Download Clients](Download-Clients).

## Quickest start: the contrib stack

If you want a working **Prowlarr + qBittorrent + FlareSolverr** stack in a few commands, grab the template from the [media-centarr/contrib](https://github.com/media-centarr/contrib/tree/main/prowlarr-stack) repo:

```bash
git clone https://github.com/media-centarr/contrib
cp -r contrib/prowlarr-stack ~/prowlarr-stack
cd ~/prowlarr-stack
cp .env.example .env           # edit paths if you like
docker compose up -d
./scripts/link                 # prints settings to paste into Media Centarr
```

The `link` script waits for the stack to report healthy, sets a known qBittorrent password, registers qBittorrent as a download client in Prowlarr, and prints a copy-paste block of values for Media Centarr's Settings page. It ships no tracker definitions, credentials, or baked-in paths — it's a clean starting template you fork and modify.

Prefer rolling your own? Keep reading.

## Required infrastructure

1. A running Prowlarr with at least one indexer configured.
2. A download client that Prowlarr is configured to use.

Without both, the Download sidebar link and grab buttons stay hidden — no errors, just graceful degradation.

## Install Prowlarr

### Docker Compose (recommended)

```yaml
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    volumes:
      - ./config/prowlarr:/config
    ports:
      - 9696:9696
    restart: unless-stopped
```

Start with `docker compose up -d prowlarr`. Prowlarr is then at `http://localhost:9696`.

### System package

Prowlarr publishes packages for major Linux distributions. See [prowlarr.com](https://prowlarr.com/) for installation steps.

## Configure Prowlarr

### 1. Add indexers

**Indexers → Add Indexer.** Add your preferred torrent and/or usenet indexers. Public trackers work without accounts; private trackers need credentials.

For best 4K coverage, add indexers that carry remux and UHD releases.

### 2. Add a download client

**Settings → Download Clients → Add.** Pick your client and fill in its host, port, and credentials. See [Download Clients](Download-Clients) for the per-client fields.

### 3. Set the completion directory

In your download client, set the completed-download location to a directory Media Centarr is watching. For example:

```
/mnt/media/
  Movies/              ← in watch_dirs
  TV/                  ← in watch_dirs
  Downloads/
    complete/          ← in watch_dirs (download client saves here)
      Movies/
      TV/
    incomplete/        ← not watched (in-progress downloads live here)
```

### 4. Verify

In Prowlarr, click the search icon next to any indexer to confirm it returns results. Then click the download icon on a result to confirm the grab routes to your client and the file lands in the completion directory.

## Configure Media Centarr

Open **Settings → Acquisition** in the UI and, in the **Prowlarr** subform, enter:

- **URL** — e.g. `http://localhost:9696`
- **API Key** — Prowlarr's **Settings → General → Security → API Key**

Click **Test connection**. If it's green, save.

## Capability gating

Acquisition features stay hidden until two conditions are met for each integration:

1. The credentials are filled in.
2. The most recent **Test connection** for that integration passed.

Saving any field in a section clears the stored test result, so you have to re-test after any change. The Download sidebar link, the queue panel, and the per-release Grab buttons all follow this rule. If something doesn't appear after configuring it, run the test.

## Once it's working

- The **Download** link appears in the sidebar.
- Release Tracking shows **Grab** buttons on released items.
- `/download` shows live queue status (qBittorrent only today).

## Graceful degradation

When Prowlarr (or the download client) is not configured or its test failed:

- The Download sidebar link is hidden.
- Release Tracking cards show no grab buttons.
- All other features (library, playback, metadata) work normally.

No warnings — acquisition is simply inactive.

## Troubleshooting

- **Search returns no results** — verify at least one indexer is configured and returns results inside Prowlarr itself.
- **Grab succeeds but download never starts** — check Prowlarr's **System → Logs** for the grab event; problems usually live in the Prowlarr → download-client hop.
- **Download completes but doesn't appear in library** — the completion directory isn't inside a watch directory. Fix the download client's save path.
- **Connection error** — confirm Prowlarr is running and the URL in Settings is reachable from the Media Centarr host.

More: [Troubleshooting](Troubleshooting).
