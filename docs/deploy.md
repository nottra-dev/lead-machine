# Deploy

Lead Machine is a standard Next.js app with a SQLite database. It has **no hosted instance**: you run it on your own machine or host. The database is a single file, so an ephemeral filesystem (Vercel, Netlify, Cloud Run) will lose your data on a cold start unless you switch to Postgres.

| Target | Cost | Guide |
|---|---|---|
| Cloudflare Workers + D1 | free, no card | [docs/CLOUDFLARE-FREE.md](CLOUDFLARE-FREE.md) |
| Docker Compose + Caddy | you need a host | [deploy/README.md](../deploy/README.md) |
| VPS with Caddy / Nginx | you need a host | [DEPLOY.md](../DEPLOY.md) |
| Vercel / serverless | — | read the caveat below |

## 1. Cloudflare Workers + D1 (recommended free path)

The repository ships the OpenNext adapter and the Wrangler scripts:

```bash
npm run cf:build
npm run cf:migrate:remote
npm run cf:deploy
```

`cf:migrate:remote` applies the D1 migrations to the remote database; `cf:seed:remote` loads the demo rows only if you want them. Backups and restores have their own scripts: `npm run backup:d1` and `npm run restore:d1`.

Full walkthrough, including the D1 binding and the secrets: [docs/CLOUDFLARE-FREE.md](CLOUDFLARE-FREE.md).

## 2. Docker Compose + Caddy

The ready-made stack in [`deploy/`](../deploy/README.md) runs the app, Caddy with automatic HTTPS, a named SQLite volume, restart policies and healthchecks. Use it on a VPS, Coolify or any Docker host.

## 3. Before you deploy

- [ ] `npm run build` succeeds locally.
- [ ] `prisma/dev.db` is backed up if it holds real leads.
- [ ] `.env` is filled from [`.env.example`](../.env.example).
- [ ] `APP_PASSWORD` is set to a strong value of at least 8 characters. The app is single-user, not no-login: without this variable every protected page and API fails closed with `503`.
- [ ] `NEXT_PUBLIC_BASE_URL` points to the public address, for example `https://leads.example.com`.

Required variables: `DATABASE_URL`, `NEXT_PUBLIC_BASE_URL`, `APP_PASSWORD`. Optional: AI providers (`GEMINI_API_KEY`, `GROQ_API_KEY`), SMTP for email, `GEOAPIFY_API_KEY` for geocoding. The full list with comments is in `.env.example`.

## 4. Build and run

```bash
npm ci
npx prisma generate
npm run build
npm start          # binds 127.0.0.1:3000 by default
```

`npm start` listens on `127.0.0.1`; to expose it on the network use `npm run start:public` behind a reverse proxy. Set `PORT` and `HOSTNAME` only if your host requires it.

## 5. Checks before a release

```bash
npm run qa
```

`qa` runs typecheck, lint, i18n, content, hygiene, schema checks and the test suite. The last full run passed 218 tests (see [TESTING.md](TESTING.md)).

## 6. Ops

- **Backups**: `npm run backup:d1` for D1, or a cron copy of `prisma/dev.db` plus `rclone` to S3-compatible storage; see [DEPLOY.md](../DEPLOY.md).
- **Postgres**: change `DATABASE_URL`, then `npx prisma migrate deploy`.
- **Health**: `/api/health` returns the app and database status. Check it after every deploy.
