# TMDB API Key

Media Centaur uses [The Movie Database](https://www.themoviedb.org/) for all its metadata — titles, cast, synopses, artwork, release dates. You need a free API key.

[![TMDB API key setting](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-tmdb.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-tmdb.png)

## Get one

1. Create an account at [themoviedb.org](https://www.themoviedb.org/signup). No payment required.
2. Go to **Settings → API** at [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api).
3. Click **Request an API Key** and pick **Developer**.
4. Fill in the short form. "Type of use" can be *Personal* / *Media centre for personal use*. "Application URL" can be any URL you control (or even `http://localhost`) — TMDB approves most requests instantly.
5. Copy either the **API Read Access Token** (v4 auth) or the shorter v3 key — Media Centaur accepts both.

## Add it to Media Centaur

In the app: **Settings → TMDB → API Key**. Paste and save.

Then click **Test connection** to verify the key works. **TMDB-dependent UI surfaces only appear once the test passes** — the Incoming page's Track something card, Rematch in detail view, and Review's Search TMDB button all stay hidden until you have a green test result. Saving a new key automatically clears the prior test, so re-test after any change.

The key takes effect immediately. The next import run will use it to match files and download artwork.

The auto-approve confidence threshold (default 0.85) lives under **Settings → Media Import** — see [Review Queue](Review-Queue) for what it controls.

## Alternative: environment variable

If you'd rather keep the key outside the database, set it via the environment:

```sh
# ~/.config/media-centaur/secrets.env
TMDB_API_KEY=your-key-here
```

The installed systemd unit sources this file automatically. Restart the service to pick up changes.

## How Media Centaur uses it

- Searches for each file by parsed title/year.
- Fetches full metadata for auto-approved matches (cast, synopses, air dates, etc.).
- Downloads artwork (poster, backdrop, logo, thumb) directly from TMDB's image CDN.
- Checks for upcoming releases and new seasons once a day for Release Tracking.

## When TMDB can't answer

If TMDB stops answering, rejects your key, or rate-limits us, Media Centaur
stops asking rather than retrying into the dark: the periodic refresh of
tracked titles is skipped and artwork is served from what has already been
downloaded. It re-checks every five minutes and picks up where it left off as
soon as TMDB answers again — the refresh it skipped runs immediately.

While it lasts, **Status → Connections** carries the reason (*TMDB is
unreachable*, *TMDB rejected the API key*, *TMDB is rate-limiting requests*)
and the TMDB row's last column reads *Down since HH:MM*. Your library and its
existing artwork are unaffected; only new metadata waits.

## Rate limits

TMDB's rate limit is 50 requests per second per key — well above anything Media Centaur generates. No action needed on your side.

## Caching

Media Centaur keeps one record of what TMDB last said about every title it knows — each title it tracks, lists or owns — and asks TMDB about a title again only when something can have changed: the day after the title's next known date, or once a week when none is known. A title whose releases are over is not asked about again. Each check sends the record's own validator, so TMDB answers "unchanged" in one small request unless something really changed. Searches are cached for as long as TMDB marks them fresh. A cached or stored answer costs no request and is not rate-limited.

To see which lookups actually reach TMDB, open **Status → Metadata** and expand **Technical logs**, or go to `/console` and filter to the **tmdb** component. Each line ends with where the answer came from:

| Line ends with | What happened |
|---|---|
| `— from cache` | Answered locally. No request to TMDB. |
| `— from TMDB` | Fetched. One request. |
| `— revalidated with TMDB` | The cached copy had gone stale, so Media Centaur asked TMDB whether it had changed. One request, usually a small one. |
| `— refetched from TMDB` | Fetched past a still-fresh cached copy, on purpose. One request. |
| `stored … — first contact` | The title's record was created from its first fetch. |
| `checked … — unchanged` / `— changed` | A scheduled check, or **Refresh from TMDB**: one small request, and whether anything changed. The line ends with the next check's date, or *settled* when there will be none. |

The Status page's **Connections** tile shows the same split over time: on the TMDB chart, what went out is the grey part of each bar and what the cache answered is the faint segment above it, with the totals beside the chart for whichever window you pick.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB. Artwork is downloaded from TMDB's CDN for local cache; remember their terms of use if you redistribute.
