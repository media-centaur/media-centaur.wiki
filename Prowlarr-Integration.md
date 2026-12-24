# Prowlarr Integration

[Prowlarr](https://prowlarr.com/) is an indexer aggregator that connects search sources (torrent / usenet indexers) to your download client. Media Centaur integrates with Prowlarr to add manual search, automated acquisition, and release-grab buttons to the UI.

**Prowlarr is entirely optional** — Media Centaur is a full library manager without it. If you don't need to search or download, skip this page.

[![Acquisition settings: Prowlarr and the download clients](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-download-clients.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-download-clients.png)

## Architecture

```
Media Centaur  →  Prowlarr  →  Download client  →  media directory  →  Media Centaur
  (search)       (indexers)   (qBit/Deluge/etc)   (Watcher picks up)
```

The critical link: **your download client must save completed downloads to a directory that Media Centaur is watching.** Otherwise the file downloads but never reaches the library.

## What you unlock

- **Media search** — search TMDB from [Search](Search), pick a title, and get a **download plan** (episodes vs. season packs, weighed automatically) to approve. See [Searching & Downloading](Searching-and-Downloading).
- **Automatic downloads** — release tracking plans and grabs new episodes of tracked shows as they air. See [Release Tracking → Automatic downloads](Release-Tracking#automatic-downloads).
- **Download queue view** — with a client that has a direct driver (qBittorrent, SABnzbd), the Downloads page (`/downloads`) shows live download progress and lets you cancel. Other clients are one driver away — see [Download Clients](Download-Clients).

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

### Connect the stack to Media Centaur

With the stack and Media Centaur on the same computer and under the same user, nothing is typed or pasted:

1. Open **Settings → Acquisition** in Media Centaur. A **prowlarr-stack** card at the top lists Prowlarr, qBittorrent and SABnzbd with their addresses.
2. Press **Accept and test**. Media Centaur saves all three connections and tests each one.

The order of installation does not matter, and the first-run setup tour shows the same card on its Prowlarr step. The card returns whenever the stack's settings differ from the ones saved, for example after `./setup --reconfigure` changes a credential or after `./restore` on another computer. **Decline** hides it until the stack's settings change again.

The card also says whether the stack's completed directory is inside one of your media directories. If it is not, finished downloads are not imported: add the directory under **Settings → Library**.

The stack hands these settings over in a file only your user can read (`~/.local/state/prowlarr-stack/wiring.json`), rewritten on every `./setup` run. Media Centaur on another computer, or under another user, cannot read it: follow [Configure Media Centaur](#configure-media-centaur) below instead.

> **Older "contrib stack" reference:** earlier versions of this wiki pointed at `media-centaur/contrib`'s `prowlarr-stack/` template. That template has been removed; **prowlarr-stack** is its successor and supersedes it on every dimension (signed releases, VPN routing, kill-switch, install/update/uninstall lifecycle, manifest tracking).

Prefer rolling your own? Keep reading.

## Required infrastructure

1. A running Prowlarr with at least one indexer configured.
2. A download client that Prowlarr is configured to use.

Without both, the Downloads page shows only a notice saying what to connect — no release search, no plans, no grab buttons. No errors, just graceful degradation.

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

### 2. Add a download client

**Settings → Download Clients → Add.** Pick your client and fill in its host, port, and credentials. See [Download Clients](Download-Clients) for the per-client fields.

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

In Prowlarr, click the search icon next to any indexer to confirm it returns results. Then click the download icon on a result to confirm the grab routes to your client and the file lands in the completion directory.

## Configure Media Centaur

Open **Settings → Acquisition** in the UI and, in the **Prowlarr** subform, enter:

- **URL** — e.g. `http://localhost:9696`
- **API Key** — Prowlarr's **Settings → General → Security → API Key**

Press **Save**. It stores the values and tests them; the row reads *Connected* when the test passes.

## Capability gating

Acquisition features stay hidden until two conditions are met for each integration:

1. The credentials are filled in.
2. The most recent test for that integration passed — from **Save** or the row's **Test** on Settings, or from the setup tour.

Saving a form tests the new values, so a change needs no separate test. Downloads' features — release search, plans, the queue panel, and the per-release Grab buttons — all follow this rule. If something doesn't appear after configuring it, run the test.

## Once it's working

- The Downloads page grows its full surface: release search, download plans, and grab buttons; Download appears on titles across Search, the Library and Social.
- Release Tracking starts planning and grabbing released items (per your [auto-acquisition defaults](Settings-Reference#acquisition)).
- Downloads' **In flight** section shows live queue status (qBittorrent and SABnzbd today).

## How a grab completes

Every grab is tracked as a **download** on the **Downloads** page, and Media
Centaur follows it through the same lifecycle whether it was an automatic
grab or one you searched for and picked yourself:

1. **Searching** — looking for an acceptable release (automatic downloads only).
2. **Grabbing** — a release has been chosen (by you, by an approved plan, or by the
   search) and is being sent to Prowlarr. Usually seconds; it waits here while Prowlarr
   or your download client is unreachable, and continues on its own when they return.
   If Prowlarr refuses the release, the download searches for another one.
3. **Grabbed** — Prowlarr has handed the release to your download client and is waiting
   for it to appear in the client's queue. Usually seconds.
4. **Downloading** — the release is downloading in your download client.
5. **Downloaded** — Media Centaur watched the download at your client and has seen it
   leave, so the file is finished.
6. **In review** — the file is waiting for your approval in the [Review Queue](Review-Queue).
7. **Landed** — the file is in your library. The download is done and clears from **In flight**.

A manual grab clears itself once its file lands in your library — you no
longer have to cancel it by hand.

Prowlarr reports whether it managed to *hand over* a release, not whether the download
started, which is why **Grabbed** and **Downloading** are separate stages. A download that
stays **Grabbed** for half an hour becomes **Not at your client**: the hand-off was accepted
and the download never appeared, so a different release is the recovery.

If a download finished at the client but never reached your library, it sits on
**Downloaded — Finished at your download client. Importing, or already in your library.** instead of completing. The usual cause is a
duplicate: you grabbed a different release of something already in your
library, so the import had nothing new to add. Use **Pick a different release** to try
another, or **Cancel download** to drop it.

## Graceful degradation

When Prowlarr (or the download client) is not configured or its test failed:

- The Downloads page stays in the sidebar but shows only a notice to connect Prowlarr — no release search, no plans, no downloads. Search and the watchlist work without it.
- Release Tracking cards show no grab buttons.
- All other features (library, playback, metadata) work normally.

No warnings — acquisition is simply inactive.

## Troubleshooting

- **Search returns no results** — verify at least one indexer is configured and returns results inside Prowlarr itself.
- **Grab succeeds but download never starts** — check Prowlarr's **System → Logs** for the grab event; problems usually live in the Prowlarr → download-client hop.
- **Download completes but doesn't appear in library** — the completion directory isn't inside a media directory. Fix the download client's save path.
- **Connection error** — confirm Prowlarr is running and the URL in Settings is reachable from the Media Centaur host.
- **prowlarr-stack: VPN-isolation check failed** — `docker logs gluetun` will tell you why; usually a wrong VPN credential. Re-run `./setup --reconfigure` to enter new values.

More: [Troubleshooting](Troubleshooting).
