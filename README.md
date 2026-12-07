# Grok Boss v2

A private activity panel for the owner of Grok Games, restyled for the Miami night Grok Games v2 look. It is a separate site, not part of the public hub, and it is not linked from the launcher.

- Firebase Hosting (use this if GitHub Pages is blocked): https://grok-boss-v2.web.app/
- GitHub Pages: https://jamesgregory5-svg.github.io/grok-boss-v2/ (redirects to the Firebase site)

It uses the same Firebase project and data as the hub (`grok-games-hub`). Only an admin account can read other users’ activity. Firestore rules live in the `grok-games` repo and are admin-only for this data.

Sign in with the Grok Games username `james` (create that account on the hub first, using the site password to register). Account passwords are handled by Firebase Authentication and are never shown or stored in this panel, in Firestore, or in this repo.

This is the v2 panel. The original v1 panel remains at https://grok-boss.web.app/ and https://jamesgregory5-svg.github.io/grok-boss/. This repo does not deploy to the v1 Firebase Hosting site.

The **Who's online** tab is a live list of signed-in players on the hub or a game (by account name, plus the page they are on). Presence is stored in the Firebase Realtime Database under `presence/{uid}/{session}` and cleared with `onDisconnect` when they leave. From that list the owner can send an alert to one online user; it pops up on their screen. The Users list still shows each account, their last time on the site (`lastSeen`, updated on every hub page load), games they opened, and pasted YouTube links. The owner can Block or Unblock a user. The **All chats** tab lists every Messages conversation (newest first, 50 at a time) and opens any chat read-only; the owner cannot post, edit, or delete messages from here. Who's online and alerts are admin-only to read (or send); players can only write their own presence and dismiss alerts sent to them. Admin access is granted only to the owner account UID in the hub's Realtime Database and Firestore rules; the username james is reserved so nobody else can claim it.

To change the owner password, open https://grok-boss-v2.web.app/set-password/ (or https://jamesgregory5-svg.github.io/grok-boss-v2/set-password/).
