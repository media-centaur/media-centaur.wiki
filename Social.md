# Social

Review a title for your friends, read what they review and want to watch, and — if you choose to share it — let them see what you finish watching and what you put on your watchlist. No account, no server run by us. **Social** is the whole of it: your identity, your relays, your friends, and the activity that travels between you. It lives on the **Social** page: the **Feed** (what you and your friends review and want to watch) and **Friends** (who you follow, and what each of them is watching and listing); your profile, identity, relays and sharing choices are under **Settings → Social**. What you saved is your [Watchlist](Watchlist), drawn on [Discovery](Discovery).

Social is a feature that is on by default: the page sits in the sidebar's Watch group, but nothing is shared or received until you join a relay — the Feed says so until then and offers **Join a relay**. To switch the whole feature off, turn off **Social** under [Settings → Feature Flags](Settings-Reference#feature-flags): the page, the Social settings section, the **Review** control on title pages and the relay connections all go off together, and `/social` says so with **Turn on Social**.

## How it works

Activity travels over [Nostr](https://nostr.com) relays that you choose.

- Your install has one **identity**: a key pair. The public half is your **npub** — the thing friends add. The private half is your **secret key** (`nsec1…`); anyone who has it can publish as you.
- A **relay** is a server that stores and forwards signed messages. You pick which relays to use. Your group's own relay first (see [running a relay](#running-a-relay)); public relays are extra entries. When you add a relay you choose who to follow on it: **Everyone on this relay**, for your group's own relay, or **Only people I add** (the default), for anything larger. Change it on the relay's row later.
- Your **profile** is the name your friends see you under, the colour of your circle and, if you choose one, your picture. You set it under **Settings → Social → Social profile**; it is sent to your relays like any other message, and a newer one replaces the old one for everyone.
- A **friend** is a public key you added by hand. On a relay set to **Everyone on this relay**, every member is on your Friends tab without adding them. Either way you see them under the name they publish in their profile, or under a name you give them yourself, which only you see and which takes its place. A person with neither shows as **Unnamed**. You see the picture they publish, unless you switch it off on their page. You only read activity from people you follow — your friends, and everyone on a relay set to Everyone on this relay — and only from the relays you configured; anything else that arrives is discarded.
- An **activity** is one signed message about one title. Three kinds:
  - A **review**: the title, your verdict if you give one — **Dislike**, **Like** or **Love** — and your words if you write any, up to 500 characters. Neither is required. Reviewing the same title again replaces your earlier message rather than adding a second one.
  - **Watched**: you finished a movie, or an episode of a series. On a series the message names the episode, and finishing the next one replaces it — your friends see the latest episode you finished, not every one. Sent only while **Share what you watch** is on.
  - A **listing**: you put a title on your watchlist. Sent only while **Share your watchlist** is on, the first time a title reaches **List** or above on its tracking control. Dropping the title below List (to **Off** or **Ignore**) withdraws the listing, whether or not the toggle is still on.

Whatever you publish is readable by anyone who can read the relays you publish to. On a private allowlist relay that is your group; on a public relay that is everyone.

## Setup

1. Turn on **Social** under **Settings → Preferences**.
2. Open **Settings → Social**, type your name under **Social profile** and press **Create social profile**. This creates your identity; **Your identity**, **Relays** and **Sharing** appear below. Press **Copy** beside your npub under **Your identity** and give it to your friends.
3. Under **Relays** on the same section, type your group's relay address (`wss://…`) and press **Add relay**. For your group's own relay choose **Everyone on this relay** first; the Friends tab fills on its own. The row shows **Connected** once the relay accepts you.
4. On a relay set to Only people I add, open **Social → Friends**, paste a friend's npub and press **Add friend**. The name field is optional: leave it empty to see the name they publish, or fill it to see them under your own name for them. Only you see that name.

Ask your friends to add your npub the same way, on the same relay. Nothing arrives until you have a relay and someone to follow on it — a friend you added, or a relay set to Everyone on this relay; until then the Feed and the Friends tab say what is missing. Your name reaches a friend the first time you are both connected to the same relay; change it later under **Social profile** and press **Save**. To add a picture, choose a file under **Social profile** and press **Save**: friends see it beside your name on their Feed rows, the Feed's rail and the Friends page. See [Settings → Social](Settings-Reference#social) for the file types and sizes.

## Reviewing a title

Open the movie or series and press **Review** (the pencil). Every title opens the same view — from the Library, search results, the Feed or your watchlist — and **Review** sits beside the bookmark on the row that carries Play for a title you own, or Download for one you don't. The dialog shows the title and the sentence you are about to make, *You ___ this*: press **Dislike**, **Like** or **Love** to fill it in, press the same one again to clear it. Add words in the box if you want; nothing is required, and **Share** works with a verdict, words, both or neither. If no relay is connected when you press **Share**, the review is kept and goes out once one connects. Press **Cancel** to back out.

Once you have reviewed a title, the detail shows your review under its description and the pencil reads **Edit your review**: the dialog opens with your verdict and words in place, **Save** replaces what your friends see, and **Remove review** withdraws it — press it twice, the first press asks for the second.

Reviewing the same title again replaces your earlier review, words included, for everyone.

The Review control only appears while the **Social** preference is on.

## Sharing what you watch and list

Reviewing is always shared — it is the act of sharing. Two more kinds are off until you turn them on under **Settings → Social → Sharing**:

| Toggle | Sends |
|---|---|
| **Share what you watch** | A *watched* message when you finish a movie or an episode. A series carries the latest episode finished. |
| **Share your watchlist** | A *listing* when a title first reaches **List** or above on its tracking control — from a search, from the Feed, from a title's page, or the tracking a one-click download sets up. Dropping the title to **Off** or **Ignore** withdraws it. |

Turning one on shares from then on, not what you watched or listed before. Turning **Share what you watch** off stops new messages; what was already sent stays on the relays and on your friends' Friends tab until you delete it from your own card there (see [Friends](#friends)). Turning **Share your watchlist** off stops new listings; a listing already sent is still withdrawn when you drop the title, because it is no longer true.

## Feed

**Social → Feed** is what you and your friends did, newest first: every review and every listing, one row each. A row is the person's picture in a circle, or their initial when there is none (yours is filled blue), the title's poster, who did what with the title's name and year, the review's words when there are any, and how long ago at the row's right edge. Two friends reviewing one title are two rows; a friend reviewing a title and then listing it is two rows; your own review sits among them. Nothing is grouped and nothing moves once it has landed. The tab's count is the number of rows shown. Beside the Feed, a rail shows the same person cards the Friends tab has, three titles each, newest activity first; press a name to open that person's page.

The pill at the right of the tabs picks whose rows you see:

| Scope | Shows |
|---|---|
| **Everyone** | Every review and listing, yours and your friends', in one timeline. The default. |
| **Friends** | Your friends' only. |
| **You** | Your own only — what you have broadcast. A review is always shared; a listing only while [Share your watchlist](#sharing-what-you-watch-and-list) is on. |

The choice stays in the address: a refresh, or coming back to Social from the sidebar, returns to it; switching to Friends and back through the tabs starts again at Everyone.

A row shows:

| Part | Content |
|---|---|
| First | Who — **You**, the friend's name (yours for them, else the one they publish), or **Unnamed** — and what they did: *reviewed*, with a thumbs down, a thumbs up or a heart after it when the review gives a verdict and nothing when it does not — in outline, silver or gold by how many people gave that verdict ([below](#where-a-friends-activity-shows)) — or *wants to watch* (*want to watch* on your own row). |
| Second | The title and its year, beside the poster. |
| Third | The words, on a review that has any, in full. |
| Right edge | How long ago. |

Hover a row for its toolbar:

| Control | Does |
|---|---|
| **List** | Puts the title on your watchlist at **List**, keeping who it came from — the watchlist row shows what friends did with it, and the friend's words travel with it. Reads **Listed** while it is there; click again to take it off. Reads **Tracking** (not a control) once Track release dates or Auto-grab is on; the [switches](Watchlist#tracking) on the title's page change it from there. |
| **Download** | The Download button — performs your default planning mode (Settings → Acquisition → Download button), the first missing season for a series; the title view's chevron offers the other mode and a scope select. Reads **Downloading**, **Planning** or **Needs review** while a plan is running, **In library** when you own the title. |
| **Ignore** | Removes every row for the title, whoever it came from, and offers **Undo** for a few seconds. An ignored title stays off the Feed and off Discovery's New Releases and Reviewed by Friends shelves whoever reviews or lists it next; it still shows on the Friends tab and in search results. Ignore is also offered on a Discovery tile's hover toolbar and, for a title you have not listed and do not own, on the title's page. Two ways back: **Stop ignoring** on the title's page, which forgets the title, or listing it again, which brings its rows back as well. |

Your own rows carry **List** and **Download** only. To withdraw one of your own reviews or listings, open the row and use **Delete review** / **Delete listing** in the title view (see [Friends](#friends)); turning **Listed** off on your own listing withdraws it too.

Click anywhere else on the row to open the title view, which carries every other action — the other planning mode and, for a series, the scope select, the tracking switches, and what friends did with it.

The Feed shows the newest twenty rows; **Show older** adds twenty more, up to sixty. Rows that arrive while you are scrolled down wait behind **N new** at the top of the column until you press it.

Not on the Feed: what anyone watches (the Friends tab has it), and activity from someone you removed or hid. Under **Everyone** and **Friends**, until you have a relay and someone to follow on it, the tab explains what is missing and offers both steps; under **You** it says what will land there once you review or list a title, with a **Settings → Social** button for the sharing toggles.

## Friends

**Social → Friends** is one card per person, sorted by who did something most recently. **You** is first. A card is the person's picture in a circle, or their initial when there is none, and their name (a person glyph in place of the initial for someone **Unnamed**), and under them a strip of posters — one per title the person did something with, newest first, five on this tab (three on the Feed's rail). Above each poster sit the glyphs for what they did with it, centred: a heart, a thumbs up or a thumbs down for a review's verdict (a speech bubble for a review without one), an eye when they watched it, a bookmark when they want to watch it. A glyph is drawn in outline when one person did that thing with that title, in silver when two did, and in gold when three or more did. You count too. A title with no poster yet shows its name in the slot. The card carries no clock; the Feed says when.

Press a person's name to open their page. The left side is everything they did, one row per title, newest first: *watched S01E07 of Sample Show* with the episode's name, *reviewed Movie B* with every glyph for what they did with it and their review in full, *wants to watch Show F*. A series shows once, at the last episode they finished, and moves to the top each time they finish another, so you can see what a friend is watching lately. Press a row to open the title with that person's latest act at the top and the same actions as everywhere else. The right side is **Your view of** them, which only you see: your name for them (**Rename** saves it; the empty field shows the name it replaces, and saving it empty goes back to the name they publish), **Show their picture** (on by default; off, their initial stands in), **Colour** (**Theirs**, the first swatch, is the colour they chose), **Hide**, which takes their activity off every page (their card moves to **Hidden** at the end of the Friends tab, where **Show** brings it back; their page then says so until you switch Hide off), the key, *added* and the date for a friend or *on* the relay for someone you follow through a relay set to Everyone on this relay, and **Remove friend**, for a friend — press it twice, the first press asks for the second. Hiding someone is yours alone; they are not told. A friend who has shared nothing shows the name alone; nothing says what a person chooses not to share. A friend you removed keeps nothing on this tab; their past activity is kept but shown nowhere.

**Your page** is your acts like anyone's — what you reviewed, and, once sharing is on, what you watched and listed — behind the filled blue circle; its rows are in the second person (*want to watch Show F*, *reviewed Movie B*), and your name, picture and colour are under Settings → Social. Opening one of your own titles here, or one of your own rows on the Feed, adds **Delete review** / **Delete watched activity** / **Delete listing**, which withdraws it: it leaves every relay, your friends' Feed and Friends tab, and your card. Do the act again to bring it back. Deletion needs a relay that carries deletions — [social-relay](Hosting-a-Private-Relay) v0.3.0 or later; an older one answers *blocked: kind 5 is not stored by this relay* on the relay row and keeps the copy until it is upgraded, at which point Media Centaur sends the deletion again on its own. Watched messages need v0.4.0 or later, listings v0.5.0 or later, reviews v0.6.0 or later, and your profile v0.7.0 or later the same way. See [Social Protocol](Social-Protocol).

A friend deleting their activity removes it from your Feed and from their card too, even if you were offline at the time.

Below the cards: **Add friend** takes a friend's npub and, optionally, a name you want to see them under instead of the one they publish. Only you see that name. Adding a friend you already have changes nothing; rename them from their page. Adding someone you follow through a relay set to Everyone on this relay makes them a friend, so they stay on the tab if that relay goes.

## Where a friend's activity shows

What your friends did with a title shows as glyphs, in this order:

| Glyph | Means |
|---|---|
| Heart | Loves it (a review) |
| Thumbs up | Likes it (a review) |
| Thumbs down | Dislikes it (a review) |
| Speech bubble | Reviewed it without a verdict |
| Eye | Watched it |
| Bookmark | Wants to watch it |

Each glyph is drawn by how many of the people you know did that thing with the title: in outline for one person, in silver for two, in gold for three or more. You count too — you and one friend liking a title makes the thumbs up silver. A glyph appears only when at least one friend did it; what you did alone is already shown by the title's own controls.

- **Discovery's tiles** carry the glyphs in a small pill, and **its search results** show them at the right of the row. Hover one for the sentence (*Nick and Sam watched this*, *Nick dislikes this*, *Cleo wants to watch this*).
- **The title's view** shows them in a dark capsule at the top right of the picture. Press it to see who: every review — the person, their verdict, how long ago and their words — then a line for each thing done without words (*Nick, Sam and you watched this*). Press it again, click elsewhere or press Back to close it.
- **A title opened from a review** — from the Feed or a friend's card — shows that review above the synopsis, under the reviewer's name.

A Feed row shows only its own verdict: each action is its own row there. The Library grid and Home's rows show none. Activity from someone you removed or hid shows nowhere.

## Relay status

Each row under **Relays** shows the relay's live connection state, and the relay's last complaint beside it when there is one.

| Status | Meaning |
|---|---|
| **Connected** | The relay accepted the connection and, where it requires one, your key |
| **Connecting** | Trying to reach it. Retries back off from 1 second up to a minute |
| **Not connected** | Unreachable right now — the row shows the last error |
| **Rejected** | The relay refused your key. On an allowlist relay, ask the operator to add your npub — nothing re-authenticates automatically once they do, so remove the relay and add it again (or restart Media Centaur) |

**Remove** on a row drops the relay and closes its connection. Adding a relay you already have changes nothing.

The **Status** page carries a **Social** tile summarising the same thing: how many relays are connected out of how many, the newest relay error, how many people you follow and show, and how many activities you have sent and received. Drill into the tile to read it. The tile itself does not turn amber or red when relays are down — relay health is recorded, but subsystem health does not colour the board yet, so read the relay rows under **Settings → Social** (or the tile's details) rather than the tile's colour.

## Moving or backing up your identity

Your identity is a single secret key. Back it up: it is the only way to keep the same identity on another machine, and losing it means your friends have to add you again under a new npub.

1. On **Settings → Social**, expand **Secret key** and press **Show secret key**.
2. Press **Copy** and store the `nsec1…` value somewhere safe — a password manager, not a note file next to your library.
3. Press **Hide** when you are done.

To move the identity to another machine:

1. On the new machine, open **Settings → Social** and expand **Secret key**.
2. Paste the `nsec1…` value into **Replace with another secret key**.
3. Press **Replace identity**. The button becomes **Press again to replace** — press it again to confirm.

Your npub updates immediately and relay connections re-sign with the new key. Friends do not need to re-add you. The profile you saved under the key comes back from your relays once they connect; if it never reached a relay, save your name again under **Social profile**. The old key is gone from this install once replaced, so keep the backup until you are sure.

## The wire protocol

Every message kind, its fields, how deletion and sync work, and what a relay must implement: [Social Protocol](Social-Protocol).

## Running a relay

A relay with a pubkey allowlist keeps your group's activity between you: only listed keys can connect, so nothing you publish is world-readable. [`social-relay`](https://github.com/media-centaur/social-relay) is that relay, packaged for Media Centaur groups: one container, one config file listing the members' npubs. Setup is on **[Hosting a Private Relay](Hosting-a-Private-Relay)**.

Any other relay that supports NIP-42 authentication with a pubkey allowlist works too, since Media Centaur speaks standard NIP-01 and NIP-42. Public relays need nothing set up; the trade is visibility, since a public relay serves your activity to anyone who asks.

## Troubleshooting

Common failures — a relay stuck on **Rejected** or **Not connected**, a friend's activity never arriving, or a friend shown as **Unnamed** — are covered under [Troubleshooting → Friends and relays](Troubleshooting#social-and-relays).

## Related

- **[Watchlist](Watchlist)** — where saved titles land: on Discovery, by release stage.
- **[Settings Reference](Settings-Reference#preferences)** — the Social preference.
- **[FAQ](FAQ#who-can-see-my-activity)** — who can read what you send.
