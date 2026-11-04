# Apps

A launcher for programs that live outside your media library — Steam games, emulators, anything you can start with a shell command. Click a card (or press Select on a gamepad) and the program starts; Media Centaur doesn't track or manage it after that.

The launcher is a feature that is off by default: turn on **Apps** under [Settings → Feature Flags](Settings-Reference#feature-flags) and the page appears in the sidebar at `/apps`. Off, the page says so and offers **Turn on Apps**.

## Adding a Steam game

1. Open **Apps** and click **Manage**, then **Add app**.
2. The **Steam** tab lists your installed Steam games with their artwork. Games you've already added are marked.
3. Click a game to add it.

Media Centaur finds Steam in its usual install locations (native, XDG, and Flatpak) and reads the list of installed games from Steam's own files — no Steam login or API key is involved. Artwork comes from each game's current Steam store listing, with Steam's local cache and servers as fallbacks, so tiles match what the store shows today. Added apps keep up on their own: launching one refreshes its stored art in the background, so cards stay current as publishers rotate their banners.

Launching a Steam game starts it through the Steam client, so Steam must be able to run on the machine.

## Adding any other app

1. Open **Apps** and click **Manage**, then **Add app**, then the **Manual** tab.
2. Enter a **Name** and the **Command** that starts the program — one line, exactly as you'd type it in a terminal. `env` variables, quoting, and `&&` chains all work.
3. Optionally, give it a **Banner**: click **Choose image** and pick a JPEG, PNG or WebP up to 10 MB. A box in the card's shape appears over the image — drag it to choose what shows, and drag its corners to make it bigger or smaller. *How it will look* shows the card as it will be.
4. **Save**.

A manual app without a banner shows a monogram tile.

## Editing and removing

In **Manage** mode, clicking a card opens it for editing (name and command, and for a manual app its banner: **Choose image** replaces it, **Remove** then **Save** goes back to the monogram), and the edit dialog carries **Remove**: press it twice to remove the app (the first press asks for the second). A Steam game's banner always follows its store page, so its edit form has no banner. Removing an app deletes its entry and cached artwork; the program itself is untouched.

## How launching works

The command is started detached, in its own session — it keeps running if Media Centaur restarts, and closing Media Centaur never closes the app. There is no "running" indicator and no close button: for Steam games the Steam client owns the process, so Media Centaur genuinely can't know whether the game is still open, and it doesn't pretend otherwise for other apps either.

If a launch appears to do nothing, run the app's command in a terminal — whatever error it prints there is the actual problem. Launch attempts are also logged — see **Status → System**, or `/console` filtered to the `apps` component ([Troubleshooting](Troubleshooting)).
