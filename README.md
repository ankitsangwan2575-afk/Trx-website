# FreeTRX — local setup

One command now runs the whole thing.

```bash
cd server
node server.js
```

Open **http://localhost:4000** — that's the live site and the API, both from the same process.

No `npm install` needed (zero dependencies, plain Node `http` module).

## Layout

```
server/
  server.js          # serves the site AND the API
  public/
    index.html       # the actual site (edit this file for any frontend changes)
  wallets.json        # created automatically once a wallet connects
```

## What gets stored, and why

When a user clicks **Connect wallet** and approves the connection in TronLink or WalletConnect, the wallet itself returns the address — the user never types it in. That address (plus which wallet type was used, and a per-browser-session id) is sent to:

```
POST /api/wallets
{ "address": "T...", "walletType": "TronLink", "sessionId": "..." }
```

The backend checks the address looks like a real Tron address (`T` + 33 base58 characters) before storing it. Reconnecting with the same address bumps `connectCount` / `lastSeen` instead of duplicating the record.

There's also a **Demo wallet** option in the connect modal — generates a realistic-but-fake address client-side, clearly labeled "testing only," so you can exercise the full connect → save flow without installing TronLink or setting up WalletConnect first.

Other endpoints:
- `GET /api/wallets` — list everything stored (debug/admin use — add real auth before exposing this publicly)
- `GET /api/wallets/:address` — look up one record

## Before this goes anywhere near production

- Add authentication to the `GET /api/wallets` endpoints — right now anyone can list every address that's ever connected.
- Replace the JSON file with a real database (fine for local dev, not for concurrent users).
- Lock `Access-Control-Allow-Origin` down in `server.js` (currently `*`) once you're not testing locally.
- Get a real WalletConnect Cloud `projectId` and put it in `public/index.html` (currently a placeholder — the WalletConnect button will tell you this until it's set).
- Swap *execution* is still not implemented. Connecting a wallet only proves the user controls that address — actually moving funds needs an audited smart contract and should be built with a smart-contract developer.

## Deploying to Render (free tier)

This repo includes a `render.yaml` at the root, so Render can configure itself automatically instead of you typing settings into the dashboard.

1. Push this whole project (including `render.yaml` at the top level, with `server/` as a subfolder) to a GitHub repo.
2. On [render.com](https://render.com), sign in, then **New** → **Blueprint**.
3. Connect the repo. Render reads `render.yaml` and pre-fills everything (root dir, build command, start command, free plan).
4. Click **Apply** / **Create**. First deploy takes a few minutes.
5. You'll get a URL like `https://freetrx.onrender.com`.

**Free tier behavior to expect:**
- The service spins down after 15 minutes with no traffic, and the next visit takes ~30–60 seconds to wake back up. That's normal, not broken.
- There's no persistent disk on the free plan, so `wallets.json` resets on every redeploy or restart. Fine for testing the connect flow; not a place to keep real data long-term — move to a real database before that matters.

