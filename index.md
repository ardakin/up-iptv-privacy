# Privacy Policy — UP IPTV Player

Last updated: 2026-11-29

**Publisher:** Arda Atlı, contact: ipfeedbackdev@gmail.com

## In short

UP IPTV Player plays the playlists and accounts **you** add. It has no user
accounts, no advertising and no analytics, and the publisher does not receive
your viewing, your playlists or your credentials. Everything the app stores
stays on your computer.

## What the app stores on your device

- **Profiles:** the profile name and which provider type you use.
- **Provider details:** the playlist or server address and the user name you enter are kept in the app's local database on your computer. Passwords and tokens, and the account part of stream addresses, are kept in the platform's encrypted secure storage (tied to your Windows account), not in the database or the logs.
- **Profile PIN or password** (optional): stored only as a salted hash, never in readable form.
- **Your library data:** channels, categories, movies and series copied from your provider, favorites, recently watched channels, watch history and resume positions, downloads and recordings you create, and your settings (language, appearance, player and subtitle preferences).
- **Downloads and recordings** are saved in the folders you choose.

This data lives in the app's data folder (`%APPDATA%\IPTVPlayer`; in the Store
version inside the app's private folder) and, for downloads and recordings, in
the folders you choose. It is not uploaded anywhere by the app. Uninstalling the app and deleting those folders
removes it.

## What the app sends over the network

The app connects **only to servers that you configure or that your provider
points to**:

- your IPTV provider (playlist, catalog, streams, program guide / EPG address, posters and artwork addresses it supplies);
- the program guide (XMLTV) address you or your provider set.

Those servers can see your IP address and the requests you make, as with any
media player. Their privacy practices are their own; read your provider's policy.

The only server of the publisher that the Microsoft Store version can contact
is the feedback endpoint described under "Feedback you choose to send", and only
when you press Send. The Store version contains no analytics, telemetry or crash
reporting.

## Optional online features (not part of the Microsoft Store version)

Development and direct-download builds can include features that talk to a
small proxy run by the publisher, which forwards requests to third parties:

- **TMDB** (movie and series ratings): the title and year of an item you are viewing are sent so a rating can be found.
- **OpenSubtitles.com** (subtitle search and download): the title, year and language you search for. If you choose to sign in to an OpenSubtitles account, your OpenSubtitles **username and password are relayed through the proxy to OpenSubtitles** to log you in; the app then keeps only the session token, in the Windows secure storage.

The proxy applies rate limits per IP address and session; the publisher does not
build profiles from these requests. These features are turned off in the
Microsoft Store version.

## Diagnostics

If you switch on playback diagnostics, the app writes a diagnostic file to its
data folder. It stays on your computer unless you share it. Playlist and
server addresses are redacted in the app's own logs.

## Feedback you choose to send

Settings > About > "Send feedback to the developer" sends a message **only when
you press Send**. The window shows exactly what will be sent: the type you chose
(problem or suggestion), the text you typed, the app version and, only if you
leave the box ticked, the last error report of the app (app and Windows version,
error text, stack trace; web addresses and your Windows user name are removed).
It never includes playlists, links, accounts, channel names or viewing history.

The message is stored on our server for **30 days** and used only to fix
problems. It is not linked to your IP address or an account and is not shared or
sold. To have a message removed earlier, write to the contact address below.

## Children

The app is a general media player and is not directed at children. Content
comes entirely from the provider you choose; parental control of that content
is your responsibility.

## Your choices and rights

You decide what to store: you can delete a profile (which removes its provider
details, favorites, history and cached catalog), clear watch history in
Settings, and delete downloads and recordings. Because the publisher holds no
copy of your data, requests for access or deletion are answered by those local
controls. The only data the publisher ever holds is a feedback message you
chose to send (see above); to have it deleted before the 30 days are over, or
to ask anything about your data, write to the contact address below.

## Changes

If this policy changes, the new version will be published at this same address
with a new date.

## Contact

ipfeedbackdev@gmail.com
