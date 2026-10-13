# Prowlarr Integration

[Prowlarr](https://prowlarr.com/) is an indexer aggregator that searches torrent and usenet indexers through one API. Media Centaur searches through Prowlarr to add manual search, automated acquisition, and release-grab buttons to the UI, then sends each chosen release to your download client itself.

**Prowlarr is entirely optional** — Media Centaur is a full library manager without it. If you don't need to search or download, skip this page.

[![Prowlarr settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-prowlarr.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-prowlarr.png)

## Architecture

```
Media Centaur  →  Prowlarr  →  Media Centaur  →  Download client  →  media directory  →  Media Centaur
  (search)       (indexers)     (grab)          (qBit/SABnzbd)     (Watcher picks up)
```

Prowlarr is search only. Media Centaur fetches the chosen release through Prowlarr and sends it to your download client directly, under that client's **Category**, so a grab made by Media Centaur does not show in Prowlarr's **History**. Prowlarr serves the release itself, through whatever VPN, proxy or FlareSolverr path it uses, so leave each indexer's **Redirect** setting off in Prowlarr (the default, under the indexer's advanced settings). With Redirect on, Prowlarr hands the grab to the indexer instead of serving it, and Media Centaur refuses the grab and says so.

The critical link: **your download client must save completed downloads to a directory that Media Centaur is watching.** Otherwise the file downloads but never reaches the library.

## What you unlock

- **Media search** — search TMDB from the Incoming page, pick a title, and get a **download plan** (episodes vs. season packs, weighed automatically) to approve. See [Searching & Downloading](Searching-and-Downloading).
- **Automatic downloads** — release tracking plans and grabs new episodes of tracked shows as they air. See [Release Tracking → Automatic downloads](Release-Tracking#automatic-downloads).
- **Downloads** — Media Centaur sends each grab to your qBittorrent or SABnzbd itself, and the Incoming page (`/incoming`) shows live download progress and lets you cancel. Other clients are one driver away — see [Download Clients](Download-Clients).

## Quickest start: prowlarr-stack

If you don't already run a Prowlarr stack, the supported way to get one is the dedicated **[media-centaur/prowlarr-stack](https://github.com/media-centaur/prowlarr-stack)** repo. It's a one-command installer for **Prowlarr + qBittorrent + FlareSolverr + a VPN gateway** (gluetun), wired together so search and Cloudflare-bypass traffic runs through your VPN while qBittorrent downloads run at full ISP speed.

**One-liner install:**

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/prowlarr-stack/main/install.sh | sh
```

The installer downloads the latest release, verifies its SHA256, extracts to `~/prowlarr-stack`, and runs an interactive setup that asks for your VPN provider and credentials, picks LAN-reachable ports, brings the stack up, and verifies VPN isolation before exiting.

When it finishes:

- **Prowlarr** is at `http://localhost:9696` — add indexers there.
- **qBittorrent** is at `http://localhost:8080` — watch downloads there.
- **MANIFEST** at `~/prowlarr-stack/MANIFEST` lists exactly what was installed (containers, networks, systemd unit, install dir).

To update later: `~/prowlarr-stack/update`. To remove cleanly: `~/prowlarr-stack/uninstall`. To re-run setup (e.g. rotate VPN credentials): `./setup --reconfigure && ./scripts/restart`.

After the stack is up, jump straight to [Configure Media Centaur](#configure-media-centaur) below — the stack pre-registers qBittorrent inside Prowlarr, so you only need to plug Prowlarr's URL + API key into Media Centaur.

> **Older "contrib stack" reference:** earlier versions of this wiki pointed at `media-centaur/contrib`'s `prowlarr-stack/` template. That template has been removed; **prowlarr-stack** is its successor and supersedes it on every dimension (signed releases, VPN routing, kill-switch, install/update/uninstall lifecycle, manifest tracking).

Prefer rolling your own? Keep reading.

## Required infrastructure

1. A running Prowlarr with at least one indexer configured.
2. A download client Media Centaur has a driver for (qBittorrent or SABnzbd), configured under **Settings → Acquisition**.

Without both, the Incoming page shows only its release forecast — no release search, no plans, no grab buttons. No errors, just graceful degradation.

## Install Prowlarr

### Docker Compose (manual)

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

For a deeper guide — picking a sensible set, why "more isn't better," diagnosing slow searches, and which indexers to disable when the stack feels sluggish — see **[Indexer setup & optimization](https://github.com/media-centaur/prowlarr-stack/blob/main/docs/indexers.md)** in the prowlarr-stack repo. It applies whether or not you're using that stack.

### 2. Add a download client (optional)

**Settings → Download Clients → Add.** Pick your client and fill in its host, port, credentials and category. Media Centaur does not send grabs through this entry: **Detect from Prowlarr** reads it to prefill the client's address, username and category in Media Centaur's own settings, and Prowlarr's own interface uses it for grabs you make there. See [Download Clients](Download-Clients) for the per-client fields.

> If you used the [prowlarr-stack](https://github.com/media-centaur/prowlarr-stack) installer, qBittorrent is already registered in Prowlarr — skip this step.

### 3. Set the completion directory

In your download client, set the completed-download location to a directory Media Centaur is watching. For example:

```
/mnt/media/
  Movies/              ← in media_dirs
  TV/                  ← in media_dirs
  Downloads/
    complete/          ← in media_dirs (download client saves here)
      Movies/
      TV/
    incomplete/        ← not watched (in-progress downloads live here)
```

### 4. Verify

In Prowlarr, click the search icon next to any indexer to confirm it returns results. Media Centaur's own link to the client is tested under **Settings → Acquisition** (below); the download icon on a Prowlarr result tests Prowlarr's entry, not Media Centaur's.

## Configure Media Centaur

Open **Settings → Acquisition** in the UI and, in the **Prowlarr** subform, enter:

- **URL** — e.g. `http://localhost:9696`
- **API Key** — Prowlarr's **Settings → General → Security → API Key**

Press **Save and test**. The row reads *Connected* when the test passes.

## Capability gating

Acquisition features stay hidden until two conditions are met for each integration:

1. The credentials are filled in.
2. The most recent test for that integration passed — from the row's **Test** or **Save and test** on Settings, or from the setup tour.

Saving any field in a section clears the stored test result, so you have to re-test after any change. Incoming's download features — release search, plans, the queue panel, and the per-release Grab buttons — all follow this rule. If something doesn't appear after configuring it, run the test.

## Once it's working

- The Incoming page grows its full acquisition surface: media and release search, download plans, and grab buttons.
- Release Tracking starts planning and grabbing released items (per your [auto-acquisition defaults](Settings-Reference#acquisition)).
- Incoming's **In flight** section shows live queue status (qBittorrent and SABnzbd today).

## How a grab completes

Every grab is tracked as a **pursuit** on the **Incoming** page, and Media
Centaur follows it through the same lifecycle whether it was an automatic
grab or one you searched for and picked yourself:

1. **Searching** — looking for an acceptable release (automatic pursuits only).
2. **Grabbing** — a release has been chosen (by you, by an approved plan, or by the
   search); Media Centaur fetches it through Prowlarr and sends it to your download
   client. Usually seconds; it waits here while Prowlarr or your download client is
   unreachable, checking once a minute, and continues on its own when they return.
   If the client refuses the release, the pursuit searches for another one.
3. **Grabbed** — your download client accepted the release and Media Centaur is waiting
   for it to appear in the client's queue. Usually seconds.
4. **Downloading** — the release is downloading in your download client.
5. **Downloaded** — Media Centaur watched the download at your client and has seen it
   leave, so the file is finished.
6. **In review** — the file is waiting for your approval in the [Review Queue](Review-Queue).
7. **Landed** — the file is in your library. The pursuit completes and clears from **Active Pursuits**.

A manual grab clears itself once its file lands in your library — you no
longer have to cancel it by hand.

The client reports that it *accepted* a release, not that the download started, which is
why **Grabbed** and **Downloading** are separate stages. Media Centaur records the client's
job id at grab time and recognises the download by it, including while SABnzbd is still
fetching the NZB. A pursuit that stays **Grabbed** for half an hour becomes **Not at your
client**: the release was accepted and the download never appeared, so a different release
is the recovery.

If a pursuit downloaded but never reached your library, it sits on
**Downloaded — Finished at your download client. Importing, or already in your library.** instead of completing. The usual cause is a
duplicate: you grabbed a different release of something already in your
library, so the import had nothing new to add. Use **Change target** to try
a different release, or **Cancel** to drop the pursuit.

## Graceful degradation

When Prowlarr (or the download client) is not configured or its test failed:

- The Incoming page stays in the sidebar but shows only its release forecast — search a title to track it; no release search, no plans, no downloads.
- Release Tracking cards show no grab buttons.
- All other features (library, playback, metadata) work normally.

No warnings — acquisition is simply inactive.

## Troubleshooting

- **Search returns no results** — verify at least one indexer is configured and returns results inside Prowlarr itself.
- **Grab succeeds but download never starts** — check the client's own queue and logs for the rejected addition; a full disk or an unwritable category path makes a client drop what it is given. Prowlarr's **History** does not list grabs made by Media Centaur.
- **Download completes but doesn't appear in library** — the completion directory isn't inside a media directory. Fix the download client's save path.
- **Connection error** — confirm Prowlarr is running and the URL in Settings is reachable from the Media Centaur host.
- **prowlarr-stack: VPN-isolation check failed** — `docker logs gluetun` will tell you why; usually a wrong VPN credential. Re-run `./setup --reconfigure` to enter new values.

More: [Troubleshooting](Troubleshooting).
