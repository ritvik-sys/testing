# Address Vault

A private full-stack address book with cookie-based login and Cloudflare D1 storage.

## HTTP API

- `POST /api/auth/register` — `{ name, email, password }`
- `POST /api/auth/login` — `{ email, password }`
- `POST /api/auth/logout`
- `GET /api/me`
- `GET /api/addresses`
- `POST /api/addresses` — `{ label, line1, line2?, city, state, postalCode, country }`
- `DELETE /api/addresses/:id`

The production database schema is in `drizzle/0000_initial.sql`.

## Run locally

Install the local development dependency, initialize the local D1 database, then
start the application:

```bash
npm install
npm run db:migrate
npm run dev
```

Open the local URL printed by Wrangler (normally `http://localhost:8787`). The
local D1 data is stored under `.wrangler/` and is separate from production.

Use this starter for a static microsite, click counter, or simple internal UI whose state is browser-scoped. It has no dependencies and needs no install.

Edit `worker/index.js`, then publish through the Sites hosting workflow with this starter's build and validation in `commands`.

The build copies only `worker/index.js` and `.openai/hosting.json`. Do not add standalone asset files. Embed any essential raster bytes in `worker/index.js` and serve or reference them as a data URL.

Pass these argument arrays as `commands`:

```json
[
  ["bash", "scripts/build.sh"],
  ["node", "scripts/validate-artifact.mjs"]
]
```

The deterministic build produces:

```text
dist/
├── .openai/
│   └── hosting.json
└── server/
    └── index.js
```

`dist/server/index.js` is an ES module with a default export containing `fetch(request, env, ctx)`. Edit `worker/index.js`, not the generated file under `dist/`.
