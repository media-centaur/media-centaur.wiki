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

The queue is one list of files, sorted by the title each file was read as, then by season and episode. A divider line marks where that title changes, whatever folder the files came from — six episodes downloaded into six separate folders sit together under one divider. Each row shows:

- The title and year the file was read as, and its season and episode.
- The file name (hover for the full path).
- TMDB's best guess, when it has one.
- Why it waits: **No TMDB results**, **Unsure** with the confidence score, **Tied match**, **Grab wanted** with the title a download asked for, **Plays …, the film runs …** when the file is far shorter or longer than the film it matched, or **Not added**.

Above the list, **Waiting**, **Importing** and **Dismissed** switch what the list shows, and the filter narrows it to files whose title or file name contains what you type.

### Matching files

Tick the files you want to decide together: click a row, click a divider to tick every file under it, or click the tick in the column header to tick everything the list shows. Ticking anything opens the action bar under the list.

- **Pick the title** — the bar searches TMDB with the title of the first ticked file and shows the results straight away. Change the words, or switch between **TV** and **Movie**, to search again. Click a result and every ticked file joins your library as that title.
- **Accept best guess** — when every ticked file already has a best guess, accept each under its own guess in one press.
- **Dismiss** — the files aren't in TMDB (a home video, a locally-sourced commentary track). They stay on disk and Media Centaur skips them on every scan, before reading their names or asking TMDB. They're listed under **Dismissed**, where **Restore** puts them back. If a whole folder of files is not library content, an [ignore rule](Settings-Reference) is the better tool.
- **Delete** — remove the ticked files from disk when they're junk. Each file's own download folder goes with it when nothing else in your library lives there. Media Centaur names how many files and folders it will remove and asks you to press once more to confirm.

If the parser read one show two ways — say `Sample Show Signed` and `Sample Show Signed (2005)` — type part of the name in the filter, tick the header, and match them all at once.

### A file far shorter or longer than its film

A file whose name matches a film is compared with the film's runtime on TMDB before it is imported. A file that plays for less than 60% or more than 150% of the runtime waits here, marked with both lengths, for example **Plays 24m, the film runs 2h 30m**. A fake download often holds a short video named for a new film; this is where it stops.

| The file is | What to do |
|---|---|
| Not the film (a fake, a sample, a trailer) | Tick it and press **Delete**. |
| A different title | Search for the right one and match it. |
| The film after all (TMDB lists the wrong runtime, or it is a much longer cut) | Tick it and press **Accept best guess**. It is added as matched. |

Bonus features are not compared, and neither is a file whose length could not be read. Episodes are compared with their own runtime when they are imported; see [[Episode-Mapping]].

### Remembered matches

When you pick a title for files by hand, Media Centaur remembers it for the name those files were read as. The next file read the same way — next week's episode, say — goes straight to the library without waiting here. The name includes the year when it has one, so a remake with the same title is still asked about.

The remembered matches are listed in **Settings → Media Import → Remembered matches**, each with **Forget**. Rematching a title from its page forgets the remembered matches for its files' names, so the files are asked about again.

The queue only decides **which title** a file is. A TV file whose name doesn't say which episode it is — a yearly special, a file named for its season only — is confirmed here as the series, then waits in [Episode mapping](Episode-Mapping) for its episode.

## After confirming

A matched file moves to the **Importing** view while Media Centaur fetches its metadata and artwork and adds it to the library. It leaves the queue once it is in the library, usually within seconds. If Media Centaur stops or restarts mid-import, the import resumes by itself, within a few minutes or when the app starts again; you don't confirm it twice.

If it can't be added, it comes back to **Waiting** marked **Not added**, with the reason when you hover it. The match you chose is kept, so ticking it and pressing **Accept best guess** is the retry.

| Reason shown | What to do |
|---|---|
| There isn't enough disk space to import it | Free space on the drive that holds your media directory's artwork, then accept it again. |
| Adding it to the library failed / Importing it failed | Accept it again. If it keeps failing, **Status** shows the error. |

A file that matched automatically but couldn't be added lands in the queue the same way, with its reason and the match it was imported under, instead of disappearing. Accepting it is the retry.

## When new files are added

If you add a new file to a watched directory and the parser matches it well, or you have matched its name before, it skips the queue entirely and goes straight to the library. A file Media Centaur downloaded itself also skips the queue when TMDB can't place it by its release name: it already knows which title it asked for. If the parser is unsure, it lands in the queue. So does a file Media Centaur downloaded whose name confidently matches a different title from the one it asked for: the row reads **Grab wanted** and the title the download was for, so you can pick between them.

Files already waiting are looked at again whenever Media Centaur starts and when you press **Rescan unlinked files** in Settings, so a file that an update now recognises leaves the queue on its own.

The queue also fills up when you tweak the confidence threshold downward, or when TMDB returns low-ranked candidates for edge-case titles.

## Adjusting auto-approve sensitivity

The threshold lives in **Settings → Media Import → Auto-approve threshold**, with the rest of the import behaviour. Higher means stricter (more items go to review); lower means looser (more auto-approvals, more chance of wrong matches). Default 0.85 works well for most libraries.

## Related

- [Adding Your Library](Adding-Your-Library) — how files reach the queue in the first place.
- [Settings Reference](Settings-Reference) — tuning the confidence threshold.
