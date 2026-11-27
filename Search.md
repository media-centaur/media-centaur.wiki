# Search

**Search** (`/search`, the magnifying glass in the sidebar's Watch group) is where you find a film or a series by name, and the page for titles you do not own yet. It was called Discovery, at `/discovery`, in earlier versions. Home shows what you have; Search shows what is out there, built the same way — a search box, a hero and shelves of posters — so the two pages read as one app. Everything on it comes from TMDB, your friends and your [Watchlist](Watchlist); the page needs a [TMDB API key](TMDB-API-Key) and says so when there is none.

[Downloads](Searching-and-Downloading) is the page after this one: once you choose a title here, Downloads is where it is fetched.

Search is always in the sidebar. Two switches under **Settings → Feature Flags** change what is on it, both on by default:

- **Downloads** — off, the **Download** button is gone from the large title at the top and from every poster's toolbar. The bookmark, More info and the shelves stay, so you can still find a title and put it on your watchlist.
- **New releases on Search** — off, nothing is fetched each day, and the page has no New Releases shelf and no large title at the top. It is its search field and your other shelves; with nothing else to show it says so and points to Feature Flags.

## What's on it

Top to bottom:

1. **Media search** — *What do you want to watch?* Typing searches TMDB and the results replace the page until you clear the box (the ✕ in the box, or `Backspace` / Y). A result row shows the title and what you already know about it: **In library**, **On your list**, **Tracking** or **Auto-grab**. Clicking a row opens the title, where every act lives — **Play** for one your library has, **Download** for a released one you don't, the bookmark that puts it on your [Watchlist](Watchlist), and **Review**. Chips above the results narrow them to upcoming or released titles.
2. **Hero** — the most notable new release, over its backdrop, with **Add to watchlist** (filled, *On your watchlist*, once it is), **Download** and **More info**. It rotates every seven hours among the shelf's first five that you do not already have, as Home's hero does.
3. **Out Now** — the titles on your watchlist that can be watched at home now: a movie's digital or disc release; a tracked series with an aired episode you are not caught up to and do not have, whether or not your library holds its earlier seasons, the tile naming the season; a series on your list but not tracked once its first episode has aired, while your library has none of it. A title set to Auto-grab is left off, because the app is already getting it; a download that fails shows on the Downloads page. First because it is the shelf you can act on.
4. **New Releases** — movies that recently became available at home in the US: digital releases of the last two weeks, by popularity, forty at most. The list refreshes once a day and when the app starts. A title you own or listed stays on the shelf with its marker.
5. **Reviewed by Friends** — titles your friends reviewed, newest first, each with the review's glyph (see [Social](Social)). Absent while the Social feature is off.
6. **Watchlist** — the rest of your list by release stage: **In Theaters** (the opening date on the tile) and **Coming Up** (the release month; for a tracked series, the season and the next episode's air date). A listed title that is also tracked appears on Home's Coming Up marquee too, which answers *when*; this row answers *what*.

Each poster opens the title. A title you don't have shows its director (for a series, its creators) and its top-billed cast under the synopsis. Hover a poster for its toolbar — the bookmark, **Download** and **Ignore** — the same three verbs as a Feed row's. A marker at the poster's foot states the library or acquisition state (**In library**, **Downloading**, **Needs review**) or the tracking rung (a series you follow reads **Tracking** or **Auto-grab** even when your library has it), and a small pill carries your friends' glyphs.

A shelf hides itself when it has nothing to show. When nothing at all can be shown the page says why: no TMDB key, TMDB unreachable, or the first refresh of New Releases still on its way.

## Ignore

**Ignore**, on a tile's toolbar or on an unlisted title's page, hides the title from New Releases and Reviewed by Friends — and from the Social Feed — whoever lists or reviews it next, and offers **Undo** for a few seconds. **Stop ignoring** on the title's page forgets it, and so does listing it again.

## Keyboard and controller

**Up** / **Down** move between the search box, the hero and the shelves; **Left** / **Right** walk a shelf; **Enter** / A opens the title under the cursor. See [Keyboard & Gamepad](Keyboard-and-Gamepad).

## Related

- **[Watchlist](Watchlist)** — the list the Out Now and Watchlist shelves draw; its own page (`/watchlist`) is where you manage it.
- **[Searching & Downloading](Searching-and-Downloading)** — the Downloads page, where a chosen title is fetched.
- **[Release Tracking](Release-Tracking)** — the release stages behind Out Now, In Theaters and Coming Up.
- **[Social](Social)** — the reviews behind Reviewed by Friends.
