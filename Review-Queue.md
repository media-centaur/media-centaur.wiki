# Review Queue

When Media Centaur can't confidently match a file to a TMDB title, it holds the file in the **Review Queue** instead of guessing. You decide what it is — or mark it as unidentifiable — and the library stays clean.

[![Review queue](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/review-queue.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/review-queue.png)

## Why the queue exists

Automatic matching is great for well-named files. It's unreliable for:

- Ambiguous titles — one name shared by several distinct shows (a UK original and its US remake, say)
- Very short titles that collide with unrelated shows
- Files named something generic (`movie.mkv`, `video-01.mp4`)
- Non-standard release groups or language tags
- Documentaries and standalone specials that live in TMDB's long tail

Rather than pollute your library with wrong guesses, low-confidence matches (confidence score below the auto-approve threshold, default 0.85) are held for human review.

[![Review detail](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/review-detail.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/review-detail.png)

## Working the queue

Open **Review** in the sidebar — the entry only appears when files are waiting, with a count of how many. (No Review entry means nothing needs you.) At the top of the page, tabs switch between the two review surfaces: **Identity** (this queue) and **[Episode mapping](Episode-Mapping)**.

Files in the same folder under your media directory are one item — a season of a show, say. You'll see each item with:

- The filename as detected.
- The parser's best guess at title, year, type, season, episode.
- TMDB's top candidates with their confidence scores.
- Thumbnails so you can eye-check each candidate.

For each item you can:

- **Confirm** — accept the top candidate. The file joins your library with that identity.
- **Pick a different candidate** — if one of the lower candidates is correct.
- **Search TMDB directly** — if none of the offered candidates match, search by title / year yourself.
- **Mark as unidentifiable** (**Dismiss**) — if the file isn't in TMDB (a home video, a locally-sourced commentary track, etc.). The file stays on disk and Media Centaur skips it on every scan, before reading its name or asking TMDB. Dismissed files are listed under **Dismissed** below the queue; **Restore** puts one back in the queue with the match it had. If a whole folder of files is not library content, an [ignore rule](Settings-Reference) is the better tool.
- **Delete the file** — remove a pending file, or its whole folder, from disk when it's junk you don't want in your library. Media Centaur names exactly what it will remove — the folder by name, or the number of files — and asks you to click once more to confirm, so a delete is never a blind guess.

The queue only decides **which title** a file is. A TV file whose name doesn't say which episode it is — a yearly special, a file named for its season only — is confirmed here as the series, then waits in [Episode mapping](Episode-Mapping) for its episode.

If the files of one item carry different matches, **Approve All** is hidden and the item says so: search TMDB and pick the title once, and it applies to every file in the item.

## After confirming

A confirmed file stays in the queue, marked **Importing**, while Media Centaur fetches its metadata and artwork and adds it to the library. It leaves the queue once it is in the library, usually within seconds. If Media Centaur stops or restarts mid-import, the import resumes by itself, within a few minutes or when the app starts again; you don't confirm it twice.

If it can't be added, it comes back marked **Not added**, with the reason and what to do about it. The match you chose is kept.

| Reason shown | What to do |
|---|---|
| There isn't enough disk space to import it | Free space on the drive that holds your media directory's artwork, then confirm again. |
| Adding it to the library failed / Importing it failed | Confirm again. If it keeps failing, **Status** shows the error. |

A file that matched automatically but couldn't be added lands in the queue the same way, with its reason and the match it was imported under, instead of disappearing. Confirming it is the retry.

## When new files are added

If you add a new file to a watched directory and the parser matches it well, it skips the queue entirely and goes straight to the library. If the parser is unsure, it lands in the queue.

The queue also fills up when you tweak the confidence threshold downward, or when TMDB returns low-ranked candidates for edge-case titles.

## Adjusting auto-approve sensitivity

The threshold lives in **Settings → Media Import → Auto-approve threshold**, with the rest of the import behaviour. Higher means stricter (more items go to review); lower means looser (more auto-approvals, more chance of wrong matches). Default 0.85 works well for most libraries.

## Related

- [Adding Your Library](Adding-Your-Library) — how files reach the queue in the first place.
- [Settings Reference](Settings-Reference) — tuning the confidence threshold.
