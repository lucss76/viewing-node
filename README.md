# Property viewing check on Node liveness

Verifies a prospect before an unaccompanied viewing. Written in JavaScript, targeting Node liveness.

The prospect verifies a selfie in the app, which unlocks the smart lock for the slot.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Running it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## A few caveats

There is no auth on this endpoint. Put it behind something before you expose it.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Lift whatever's useful here into your own project.
