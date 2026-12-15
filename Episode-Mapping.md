# Episode Mapping

When a file of a known show doesn't say which episode it is, or numbers it differently than the show does, it waits here for you to place it — instead of Media Centaur inventing a season to hold it.

## Why files land here

A show's episode list comes from TMDB. Some shows — anime especially — are listed there as one long season with absolute numbering (episodes 1 through 38, no season breaks). The release world often packages a later broadcast run as its own "Season 2": files named `S02E01`, `S02E02`, and so on. Those numbers don't line up with the episode list. `S02E01` is really episode 29.

Media Centaur is TMDB-only — it has no external mapping database (TheTVDB, XEM, AniDB) to look up that the release's "Season 2" means the show's episodes 29 onward. So when a file's season isn't on the show's episode list, the file is held here rather than matched wrong or used to fabricate a season that doesn't exist. You confirm where each file belongs, and Media Centaur proposes its best guess.

A file whose name gives no episode number at all lands here too: a yearly special named for its year (`Show.Name.2025.1080p.mkv`), or a file named for its season only. If the year in the name identifies exactly one episode — by the episode's title, or else by the year it aired — that episode is the recommendation.

A file can also land here when its name gives a season and episode the show has, and something says the file is not that episode:

| What Media Centaur found | Example |
|---|---|
| The file runs under 60% or over 150% of the episode's length on TMDB | A 42-minute special numbered as episode 1 of a show with 21-minute episodes |
| The file name carries the title of a different episode | `S01E01` followed by the title of episode 2 |
| The episode number is past the end of the season's list | `S01E08` for a season of 7 episodes |

A release that numbers its episodes differently than TMDB does (a special counted as episode 1, for instance) usually shows up this way. A file whose length could not be read, or an episode with no length on TMDB, is not checked: it is filed by its name. A file named for several episodes (`S01E05-06`) is filed under the first and checked against the length of all of them together.

## Files already in your library

A file can look right when it arrives and turn out wrong once the rest of its release is there. The usual case is a release numbered one episode later than TMDB's list, because its source counts a special as episode 1: every file sits one episode late, and each has a plausible length for the episode it is on. Media Centaur checks a show's files again each time one of them is imported, and once for the whole library when it starts.

A file whose place no longer holds up is listed here and stays in your library, playable, where it is. Its row says "In your library as S1 E2." For each show:

- **A shifted release** is named in one sentence under the show's title ("These 7 files are numbered one episode later than the episode list.") and the pickers are filled in with each file moved by that count. **Confirm matches** moves them all. A file the shift leaves without an episode (the special) keeps waiting; choose its episode under **Specials**.
- **Keep a file where it is** by pressing **Keep as they are** twice, or by confirming it on the episode it is already on. It is not questioned again. It then appears under **Dismissed**, where **Restore** brings the question back.

Only files that sit on the episode their name gives are checked. A file you placed by hand is left alone.

When a move leaves an episode with no file, that episode is removed from your library, as it would be if you had deleted its file. Watch progress moves with the file: an episode you watched under its old number is marked watched under its new one, for every profile, and Continue Watching picks up from there. This applies to a file that was its episode's only file.

An episode that has aired but that TMDB has not listed yet also waits here. Confirm it once TMDB lists it; the picker shows the show's current episode list.

This is a separate step from the [Review Queue](Review-Queue). The Review Queue answers **which show** a file is — settled before a file ever reaches here. Episode Mapping answers **which episode**, given the show is already known.

## Working the page

Open **Review** in the sidebar and switch to the **Episode mapping** tab. (The Review entry only appears when files are waiting somewhere — if only mapping work exists, it takes you straight here.) The left list shows every show with files waiting and how many. Select one to see its mapping.

The detail pane names the show and, under it, why its files are waiting (for example, *"Season 1 has 13 episodes, and these file names number past it."*). When Media Centaur has a recommended mapping it adds a one-line rationale (for example, *"Fills the missing E29–E37, in order."*) and pre-selects the recommended episode for each file.

Each file is a row: the file name (hover it for the full path), what the name says ("The name says episode 14, no season"), what contradicts that when something does ("It runs 42 min, and that episode runs 21 min."), and a picker for the episode it belongs to. An episode the file's length rules out is never the recommendation. The picker lists the show's episodes under a heading per season, with **Specials** first, and marks an episode the library already has a file for with "(has a file)".

For each show you can:

- **Accept the recommendation** — if the pre-filled mapping is right, click **Confirm matches**.
- **Change one file** — pick a different episode in that file's picker, then confirm.
- **Use a different interpretation** — under *Other interpretations*, Media Centaur lists other ways it could read the batch (by gap-fill order, by episode titles, by the year in an episode's title or the year it aired), each with a confidence percentage. Click **Use these** to fill every picker from that interpretation, then confirm.
- **Leave a file for later** — leave its picker on **Choose an episode**. Confirming maps the rest and leaves that file waiting. Use this when only part of a batch is clear. **Confirm matches** is available once at least one file has an episode chosen.
- **Dismiss all** — if none of these files belong to this show, **Dismiss all** clears them from the queue. Press it twice: the first press arms it, the second clears. Dismissed files are listed under **Dismissed** below the list of shows; **Restore** puts one back.

## What confirming does

Confirming links each file to its episode on the show's existing episode list, creating the episode entry if TMDB hadn't filled it in yet. It never adds a season the show doesn't have. The library keeps TMDB's numbering; mapping only decides which file sits on which episode.

## Related

- [Review Queue](Review-Queue) — matching a file to the right show in the first place.
- [Searching & Downloading](Searching-and-Downloading) — how files reach your library.
