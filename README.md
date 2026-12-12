# A Node liveness take on visitor sign-in check

Signs visitors into a building against a pre-approved list. Built for Node liveness in JavaScript.

Reception captures a face, the match runs against expected visitors, and a badge prints on a hit.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Small PRs welcome. Nothing here is set in stone.
