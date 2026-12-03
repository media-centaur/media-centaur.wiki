# Profiles

A profile is one person who watches on this install. Each profile keeps its own:

- watch progress and resume points,
- Continue Watching on the [Home page](Home-Page),
- the [Watch History](Watch-History) page,
- remembered audio and subtitle tracks ([Playback](Playback#language--subtitle-preferences)),
- the prompt after finishing a title ([Playback](Playback#after-mpv-closes)).

Everything else is the install's, shared by every profile: the library, the [watchlist](Watchlist), release tracking and downloads, [Social](Social) (your identity, social profile, relays, friends and what you share), every setting, and the Status page.

A profile is not an account. There is no password and no permissions: every profile sees the whole library and every page, and any profile can edit any other under Settings → Profiles.

## One profile

A new install, and one upgraded from a version before profiles, has one profile, **Me**. With one profile nothing asks who is watching, the sidebar shows no profile, and the app behaves as it did before profiles. An upgraded install's existing progress and history belong to Me. Rename it, or give it a picture and a colour, under [Settings → Profiles](Settings-Reference#profiles).

## Who's watching?

With two or more profiles the app opens on **Who's watching?**: one circle per profile, showing its picture or the first letter of its name. Pick one and the page you were headed for opens as that person. That browser remembers the choice, through restarts of the browser and the computer, until someone picks another profile from the sidebar. A browser opening Media Centaur for the first time asks, and so does one that hasn't opened it for over a year.

To add a person here, press **Add profile**, the dashed circle at the end of the row, type a name and press **Add** (or Enter); **Cancel** or Escape closes it. Up to eight profiles. A new profile starts on a colour of its own, the first of the eight that nobody has, so the circles differ from the start; change it under [Settings → Profiles](Settings-Reference#profiles).

When you open **Who's watching?** from the sidebar to switch, the profile you are already using has a ring around its circle, and with a remote or gamepad the cursor starts on it.

With the keyboard or gamepad, the arrows move between the circles and Enter or A picks.

## Switching

With more than one profile the sidebar's **System** group shows the active profile's name, just above Status,, behind a person icon in the profile's colour. Press it and **Who's watching?** opens as a page, with the sidebar still there: pick someone else, or go anywhere else in the sidebar to stay who you are. The entry wears the profile's colour throughout: the icon, the wash while the page is open, and the ring when the keyboard or a controller is on it. Moving onto it with the keyboard or a controller opens the page like any other entry; you stay who you are until you pick a profile. Everything that opens after a pick is the new profile's: Continue Watching, the point **Play** resumes from, the History page, remembered settings.

A switch does not touch what is already playing. A film started by one profile keeps recording under that profile until mpv closes, whoever is active in the browser by then.

## Settings → Profiles

Add, rename, picture, colour and remove are under [Settings → Profiles](Settings-Reference#profiles).

Removing a profile removes its watching with it: progress, history and remembered settings. The library, your files and the watchlist are untouched. The last profile can't be removed. A browser that was using the removed profile goes back to **Who's watching?**.

## What's per profile and what's shared

| Per profile | Shared by everyone |
|---|---|
| Watch progress and resume | The library and your files |
| Continue Watching | The watchlist |
| The Watch History page | Release tracking and downloads |
| Remembered audio and subtitle tracks | Social: identity, social profile, relays, friends, sharing |
| The prompt after finishing a title | Every setting, including Preferences and Controls |
| | The Status page, including its Playback figures |

## Friends

Sharing is the install's, not the profile's. With **Share what you watch** on, whatever any profile finishes is sent under your one social identity, and your friends see one person. See [Social](Social).
