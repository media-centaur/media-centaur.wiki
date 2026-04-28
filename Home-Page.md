# Home page

The Home page (`/`) is your cinematic landing — the first thing you see when you open Media Centarr. It's an assembled page that brings together what you're watching, what's coming, and what's new, instead of dropping you into a flat catalog.

[![Home page](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/home.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/home.png)

## What's on it

Top to bottom:

1. **Hero** — one large rotating featured title, with backdrop, year, runtime, genre, overview, and Play / Details actions. The hero rotates day-by-day so it's stable while you're browsing but fresh tomorrow.
2. **Continue Watching** — backdrop cards for in-progress titles, with progress bars. Resume what you were watching in one click. *See all →* goes to [Library](Browsing-Your-Library) pre-filtered to in-progress.
3. **Coming Up This Week** — a 4-card digest of tracked releases landing this Mon-Sun. Each card shows when, what, and a live grab-status badge: **Grabbed** (acquired), **Searching** (Prowlarr is looking now), **Pending** (no acceptable release yet — will retry), or **Scheduled** (no grab armed yet). *See all →* goes to [Upcoming](Release-Tracking).
4. **Recently Added** — newest titles in your library, as posters. *See all →* goes to [Library](Browsing-Your-Library).
5. **Heavy Rotation** — your most-rewatched titles, badged with a play count (`3×`, `5×`, …). Surfaces the things you actually keep returning to, instead of a flat "watched recently" feed. *See all →* goes to [Watch History](Watch-History).

Each row hides itself when there's nothing to show — an empty library shows a friendly "your home will populate as you add media and watch" placeholder.

## How it relates to other pages

Home is the **only assembled** surface in the app. Every other page does one thing well:

| Page | Does |
|---|---|
| [Library](Browsing-Your-Library) | Catalog browse (filters, sort, type tabs) |
| [Upcoming](Release-Tracking) | Calendar + tracking + active shows + recent changes |
| [Watch History](Watch-History) | Stats + heatmap + activity log |
| [Downloads](Download-Clients), Status, Review, Settings | Operator surfaces |

Think of Home as the Netflix-style front door, and the other Watch pages as the focused tools you reach for when you know what you want to do.

## Sidebar grouping

The sidebar splits links into two groups:

- **Watch** — Home, Library, Upcoming, History (the cinematic surfaces)
- **System** — Downloads, Status, Review, Settings (the operator surfaces, smaller and dimmer)

This visual split makes it clear which side of the app you're on at a glance.

## Old URLs

Bookmarks pointing at the old zone-based URLs still work — they redirect:

| Old | New |
|---|---|
| `/?zone=continue` | `/` (Home) |
| `/?zone=library` | `/library` |
| `/?zone=upcoming` | `/upcoming` |

## Related

- [Browsing Your Library](Browsing-Your-Library)
- [Release Tracking](Release-Tracking)
- [Watch History](Watch-History)
