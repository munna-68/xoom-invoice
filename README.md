# xoom / ledger

A minimal, mobile-first invoice workspace for sending Xoom Bangladesh bank-deposit details to clients.

## Run locally

```bash
npm install
npm run dev
```

The local fallback admin passcode is `xoom-admin`. Set `VITE_ADMIN_PASSWORD` when running or deploying if you want a different passcode.

## Deploy to Vercel

Import the repository into Vercel with the default Vite settings. Add `VITE_ADMIN_PASSWORD` as an environment variable before deploying. `vercel.json` keeps public `/invoice/<token>` links on the SPA entry point.

To store public invoices on the server, add `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or the Vercel KV equivalents `KV_REST_API_URL` / `KV_REST_API_TOKEN`). Without them, invoice links fall back to carrying their own snapshot and still work.

## Storage model

Admin records and the session are stored in browser local storage. When creating an invoice, the app first asks `/api/invoices` to save a snapshot in Upstash Redis. If that storage is not configured or is unavailable, it falls back to a self-contained link: the snapshot is encoded into the URL so a client can open it on another device without a database or login.

Self-contained links are long and contain the receiving details in encoded (not encrypted) form — anyone with the link can read them. Configure Upstash Redis for short, revocable links that keep those details on the server. For multi-device admin persistence or multiple users, replace the small storage helpers in `src/main.jsx` with a database-backed API and server-side session auth.
