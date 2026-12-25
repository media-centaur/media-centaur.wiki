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

If you don't already run Prowlarr and a download client, **[prowlarr-stack](https://github.com/media-centaur/prowlarr-stack)** installs them for you, already connected: Prowlarr for searching, qBittorrent for torrents and SABnzbd for Usenet. Torrent searches go through your VPN; you choose whether the downloads do too. It needs a computer running Linux.

Open a terminal and paste this:

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/prowlarr-stack/main/install.sh | sh
```

The installer asks a few questions, one at a time:

- **How you want to download:** torrents, Usenet or both.
- **Your VPN,** for torrents. Drag the WireGuard file from your VPN provider into the terminal window. The [VPN guide](https://github.com/media-centaur/prowlarr-stack/blob/main/docs/providers.md) shows where to find it.
- **Your Usenet account,** for Usenet: the server address, username and password.
- **Where downloads go.** Choose a folder inside one of your media directories.
- **Subtitles:** the languages you want, or none.

If Docker is missing, it offers to install it. You see your answers together before anything is installed. If you stop halfway, paste the same command again to continue.

When it says **Ready**:

- **Prowlarr** is at `http://localhost:9696`. Add indexers there. After adding torrent indexers, run `~/prowlarr-stack/scripts/tag-vpn-indexers` so that their searches use your VPN.
- **qBittorrent** is at `http://localhost:8080`, for torrents.
- **SABnzbd** is at `http://localhost:8085`, for Usenet.

If one of these ports was already in use, the installer chose the next free one and told you.

| To | Run |
|---|---|
| Change your answers, such as the VPN key | `~/prowlarr-stack/setup` |
| Check that everything works | `~/prowlarr-stack/check` |
| Update | `~/prowlarr-stack/update` |
| Save a backup | `~/prowlarr-stack/backup` |
| Remove it, keeping your downloads | `~/prowlarr-stack/uninstall` |

### Connect the stack to Media Centaur

With the stack and Media Centaur on the same computer and under the same user, nothing is typed or pasted:

1. Open **Settings → Acquisition** in Media Centaur. A **prowlarr-stack** card at the top lists Prowlarr, qBittorrent and SABnzbd with their addresses.
2. Press **Accept and test**. Media Centaur saves all three connections and tests each one.

The order of installation does not matter, and the first-run setup tour shows the same card on its Prowlarr step. The card returns whenever the stack's settings differ from the ones saved, for example after `./setup` changes a password or after `./restore` on another computer. **Decline** hides it until the stack's settings change again.

The card also says whether the stack's completed directory is inside one of your media directories. If it is not, finished downloads are not imported: add the directory under **Settings → Library**.

The stack hands these settings over in a file only your user can read (`~/.local/state/prowlarr-stack/wiring.json`), rewritten on every `./setup` run. Media Centaur on another computer, or under another user, cannot read it: follow [Configure Media Centaur](#configure-media-centaur) below instead.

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

> If you used the [prowlarr-stack](https://github.com/media-centaur/prowlarr-stack) installer, qBittorrent and SABnzbd are already registered in Prowlarr. Skip this step.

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
- **prowlarr-stack: "The VPN didn't connect"** — the key is usually wrong or has expired. Download a new WireGuard file from your VPN provider, run `~/prowlarr-stack/setup vpn` and use the new file.

More: [Troubleshooting](Troubleshooting).
