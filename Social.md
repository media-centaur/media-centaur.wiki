# Social

Recommend a title to your friends, read what they recommend to you, and — if you choose to share it — let them see what you finish watching and what releases you start tracking. No account, no server run by us. **Social** is the whole of it: your identity, your relays, your friends, and the activity that travels between you. It lives on the **Discovery** page: the **Feed** (what your friends did), the **Watchlist** (what you saved), and **Friends** (who you follow); your identity, relays and sharing choices are under **Settings → Social**.

Discovery is an early preview. Turn on **Discovery** under [Settings → Preferences](Settings-Reference#preferences) to add it to the sidebar's Watch group; the pages stay reachable at `/discovery`, `/discovery/watchlist` and `/discovery/friends` either way.

## How it works

Activity travels over [Nostr](https://nostr.com) relays that you choose.

- Your install has one **identity**: a key pair. The public half is your **npub** — the thing friends add. The private half is your **secret key** (`nsec1…`); anyone who has it can publish as you.
- A **relay** is a server that stores and forwards signed messages. You pick which relays to use. Your group's own relay first (see [running a relay](#running-a-relay)); public relays are extra entries.
- A **friend** is a public key you follow, under a name you choose. You only read activity from keys on your list, and only from the relays you configured — anything else that arrives is discarded.
- An **activity** is one signed message about one title. Three kinds:
  - A **recommendation**: the title, how much you recommend it — **Like** or **Love** — and an optional note of up to 500 characters. Recommending the same title again replaces your earlier message rather than adding a second one.
  - **Watched**: you finished a movie, or an episode of a series. On a series the message names the episode, and finishing the next one replaces it — your friends see the latest episode you finished, not every one. Sent only while **Share what you watch** is on.
  - **Tracking**: you started tracking a release. Sent only while **Share what you track** is on. Stopping tracking later sends nothing.

Whatever you publish is readable by anyone who can read the relays you publish to. On a private allowlist relay that is your group; on a public relay that is everyone.

## Setup

1. Turn on **Discovery** under **Settings → Preferences**.
2. Open **Settings → Social**. Your identity is created the first time you open the section. Press **Copy** beside your npub under **Your identity** and give it to your friends.
3. Under **Relays** on the same section, type your group's relay address (`wss://…`) and press **Add relay**. The row shows **Connected** once the relay accepts you.
4. Open **Discovery → Friends** and paste a friend's npub, give them a name, and press **Add friend**. The name is local — only you see it.

Ask your friends to add your npub the same way, on the same relay. Incoming stays empty until you have at least one relay and one friend.

## Recommending a title

Open the movie or series page and press the paper-plane **Recommend** control beside the bookmark. The dialog shows the title, two pennants to say how much — **Like** (a thumbs up, preselected) or **Love** (a heart on rose) — exactly as your friends will see it, an optional note ("Why they should watch it"), and the relay state — *Connected to 2 of 3 relays*, or *No relay configured — it will send when you add one*. Press **Send** to publish, **Cancel** to back out. A recommendation with no relay connected is stored and published when one connects.

Recommending the same title again replaces your earlier recommendation, note included, for everyone.

The Recommend control only appears while the **Discovery** preference is on.

## Sharing what you watch and track

Recommending is always shared — it is the act of sharing. Two more kinds are off until you turn them on under **Settings → Social → Sharing**:

| Toggle | Sends |
|---|---|
| **Share what you watch** | A *watched* message when you finish a movie or an episode. A series carries the latest episode finished. |
| **Share what you track** | A *tracking* message when you start tracking a release — from a search, from the Discovery page, or the tracking a one-click download sets up. Titles the library scan tracks on its own are never shared. |

Turning one on shares from then on, not what you watched or tracked before. Turning it off stops new messages; what was already sent stays on the relays and in your friends' feeds until you delete it from **Yours**.

## Reading the feed

**Discovery → Feed** lists activity newest first, each row leading with who did what and how long ago — *Sam recommended · 2h ago*, *Sam watched S02E05 · yesterday*, *Sam started tracking · 3d ago*. Two scopes at the top of the list:

| Scope | Shows |
|---|---|
| **Incoming** (default) | What your friends did. The tab's count is this number. A row from a friend you have since removed reads *a former friend* — the activity is kept, the name is not. |
| **Yours** | What you did, marked **You**. |

Each row shows the title, the statement, a recommendation's note, its pennant flying from the row's right edge (a thumbs up for Like, a heart for Love), and a quiet state marker — **On watchlist**, **In library**, or what is happening to it (**Planning**, **Downloading**, **Needs review**). The whole row is the control: click it to open the title. The view carries the same actions as a [watchlist row's](Watchlist#opening-a-title) — **Download** (one click; for a series, season 1 or **Download all** from the chevron), **Track release**, **In library**, **Add to watchlist** — plus, on your own rows, **Delete recommendation** / **Delete watched activity** / **Delete tracking activity**, which withdraws it: it leaves every relay and your friends' feeds, and your row goes. Do the act again to bring it back. Deletion needs a relay that carries deletions — [social-relay](Hosting-a-Private-Relay) v0.3.0 or later; an older one answers *blocked: kind 5 is not stored by this relay* on the relay row and keeps the copy until it is upgraded, at which point Media Centaur sends the deletion again on its own. Watched and tracking messages need v0.4.0 or later the same way. See [Social Protocol](Social-Protocol).

A friend deleting their activity removes it from your feed too, even if you were offline at the time.

A title added from the Feed keeps who it came from: the watchlist row flies the friend's pennant, and a recommendation's note travels with it.

## Where a recommendation shows

Wherever a recommended title appears, a **pennant** flies from the right edge naming who recommended it and how much: the friend's name with a thumbs up for Like, or with a heart on rose for Love, and **You** for your own. Several friends stack on the same edge, Love above Like; past two names the pennant counts (*Nick +2*). The pennant appears on Feed rows (without the name — the row already says who), watchlist rows, search results on the Incoming page, the title view opened from Discovery, and the detail view of a title in your library. A recommendation from someone no longer on your Friends list shows no pennant.

## Relay status

Each row under **Relays** shows the relay's live connection state, and the relay's last complaint beside it when there is one.

| Status | Meaning |
|---|---|
| **Connected** | The relay accepted the connection and, where it requires one, your key |
| **Connecting** | Trying to reach it. Retries back off from 1 second up to a minute |
| **Not connected** | Unreachable right now — the row shows the last error |
| **Rejected** | The relay refused your key. On an allowlist relay, ask the operator to add your npub — nothing re-authenticates automatically once they do, so remove the relay and add it again (or restart Media Centaur) |

**Remove** on a row drops the relay and closes its connection. Adding a relay you already have changes nothing.

The **Status** page carries a **Social** tile summarising the same thing: how many relays are connected out of how many, the newest relay error, your friend count, and how many activities you have sent and received. Drill into the tile to read it. The tile itself does not turn amber or red when relays are down — relay health is recorded, but subsystem health does not colour the board yet, so read the relay rows under **Settings → Social** (or the tile's details) rather than the tile's colour.

## Moving or backing up your identity

Your identity is a single secret key. Back it up: it is the only way to keep the same identity on another machine, and losing it means your friends have to add you again under a new npub.

1. On **Settings → Social**, expand **Secret key** and press **Show secret key**.
2. Press **Copy** and store the `nsec1…` value somewhere safe — a password manager, not a note file next to your library.
3. Press **Hide** when you are done.

To move the identity to another machine:

1. On the new machine, open **Settings → Social** and expand **Secret key**.
2. Paste the `nsec1…` value into **Replace with another secret key**.
3. Press **Replace identity**. The button becomes **Click again to replace** — press it again to confirm.

Your npub updates immediately and relay connections re-sign with the new key. Friends do not need to re-add you. The old key is gone from this install once replaced, so keep the backup until you are sure.

## The wire protocol

Every message kind, its fields, how deletion and sync work, and what a relay must implement: [Social Protocol](Social-Protocol).

## Running a relay

A relay with a pubkey allowlist keeps your group's activity between you: only listed keys can connect, so nothing you publish is world-readable. [`social-relay`](https://github.com/media-centaur/social-relay) is that relay, packaged for Media Centaur groups: one container, one config file listing the members' npubs. Setup is on **[Hosting a Private Relay](Hosting-a-Private-Relay)**.

Any other relay that supports NIP-42 authentication with a pubkey allowlist works too, since Media Centaur speaks standard NIP-01 and NIP-42. Public relays need nothing set up; the trade is visibility, since a public relay serves your activity to anyone who asks.

## Troubleshooting

Common failures — a relay stuck on **Rejected** or **Not connected**, or a friend's activity never arriving — are covered under [Troubleshooting → Friends and relays](Troubleshooting#friends-and-relays).

## Related

- **[Watchlist](Watchlist)** — the Discovery tab where saved titles land.
- **[Settings Reference](Settings-Reference#preferences)** — the Discovery preference.
- **[FAQ](FAQ#who-can-see-my-activity)** — who can read what you send.
