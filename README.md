# Grok Boss v2

A private activity panel for the owner of Grok Games, restyled for the Miami night Grok Games v2 look. It is not linked from the public hub.

Grok Boss v2 now lives on the same site as the hub so it can reuse a signed-in hub session (no separate Boss sign-in form):

- https://grok-games-v2.web.app/boss/

This repository only redirects here:

- https://grok-boss-v2.web.app/ → https://grok-games-v2.web.app/boss/
- https://jamesgregory5-svg.github.io/grok-boss-v2/ → https://grok-games-v2.web.app/boss/

The panel itself is served from the `grok-games-v2` repo under `/boss/`. It uses the same Firebase project (`grok-games-hub`). Only the owner account can read other users’ activity. If no hub session is present, or a non-owner account is signed in, the page shows “Owner only” and does not load admin data.

The original v1 panel remains at https://grok-boss.web.app/ and https://jamesgregory5-svg.github.io/grok-boss/. This repo does not deploy to the v1 Firebase Hosting site.

To change the owner password (while signed in as the owner on the hub), open https://grok-games-v2.web.app/boss/set-password/.
