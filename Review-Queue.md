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

You'll see each pending file with:

- The filename as detected.
- The parser's best guess at title, year, type, season, episode.
- TMDB's top candidates with their confidence scores.
- Thumbnails so you can eye-check each candidate.

For each item you can:

- **Confirm** — accept the top candidate. The file joins your library with that identity.
- **Pick a different candidate** — if one of the lower candidates is correct.
- **Search TMDB directly** — if none of the offered candidates match, search by title / year yourself.
- **Choose the episode** — when you match a file to a TV series and its name doesn't say which episode it is (a yearly special, a single-file release), an **Episode** list appears with every episode of the series, grouped by season. If the year in the file's name identifies exactly one episode, that episode is already selected. **Approve** appears once the file has an episode.
- **Mark as unidentifiable** — if the file isn't in TMDB (a home video, a locally-sourced commentary track, etc.). The file stays on disk and Media Centaur stops looking at it: from **v1.31.0** it skips the file before reading its name or asking TMDB, rather than re-matching it on every scan and discarding the answer. There is no undo, and no screen lists what you've marked — **Status → Review** names each file it skipped and why. If a whole folder of files is not library content, an [ignore rule](Settings-Reference) is the better tool.
- **Delete the file** — remove a pending file, or its whole folder, from disk when it's junk you don't want in your library. Media Centaur names exactly what it will remove — the folder by name, or the number of files — and asks you to click once more to confirm, so a delete is never a blind guess.

## After confirming

A confirmed file stays in the queue, marked **Importing**, while Media Centaur fetches its metadata and artwork and adds it to the library. It leaves the queue once it is in the library, usually within seconds.

If it can't be added, it comes back marked **Not added**, with the reason and what to do about it. The match you chose is kept.

| Reason shown | What to do |
|---|---|
| The file has no season and episode number | The file was matched to a TV series, but nothing says which episode it is. Match it to the series and choose the episode from the **Episode** list, or match it to a movie. |
| There isn't enough disk space to import it | Free space on the drive that holds your media directory's artwork, then confirm again. |
| Adding it to the library failed / Importing it failed | Confirm again. If it keeps failing, **Status** shows the error. |
| Importing it didn't finish before the app stopped | Media Centaur was stopped mid-import. Confirm again. |

A file that matched automatically but couldn't be added lands in the queue the same way, with its reason, instead of disappearing.

## When new files are added

If you add a new file to a watched directory and the parser matches it well, it skips the queue entirely and goes straight to the library. If the parser is unsure, it lands in the queue.

The queue also fills up when you tweak the confidence threshold downward, or when TMDB returns low-ranked candidates for edge-case titles.

## Adjusting auto-approve sensitivity

The threshold lives in **Settings → Media Import → Auto-approve threshold**, with the rest of the import behaviour. Higher means stricter (more items go to review); lower means looser (more auto-approvals, more chance of wrong matches). Default 0.85 works well for most libraries.

## Related

- [Adding Your Library](Adding-Your-Library) — how files reach the queue in the first place.
- [Settings Reference](Settings-Reference) — tuning the confidence threshold.
