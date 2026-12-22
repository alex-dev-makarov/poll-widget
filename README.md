A great discussion I came across on browser layer optimization: https://lnkd.in/p/dhCbhVcz
# Embeddable Poll Widget

A poll that any third-party site can embed with one `<script>` tag. React widget, REST API, PostgreSQL as the source of truth, Redis as a read cache.

The interesting part is running on somebody else's page: style and script isolation, two rendering modes, cross-origin communication, and anonymous identity without third-party cookies.

## Architecture

### iframe mode

```mermaid
flowchart TB
  host["Host website<br/>(third-party page)"]

  subgraph frame["Widget iframe (widget origin)"]
    doc["Widget document<br/>embed.html + embed.js"]
    state["Client state<br/>useState + auth token"]
    ui["Poll UI<br/>Poll, PollOptionList,<br/>PollOptionItem"]
  end

  app["App server<br/>/w/*"]
  api["API server<br/>/api/*"]
  redis[("Redis cache<br/>poll aggregates")]
  db[("PostgreSQL<br/>polls, options, votes")]

  host -->|"loader.js creates iframe"| doc
  doc -->|"GET HTML/CSS/JS"| app
  doc --> state
  state --> ui
  state <-->|"poll, vote, unvote<br/>Bearer token"| api
  api --> redis
  api --> db
  doc -.->|"postMessage: height"| host
```

A separate browsing context: host CSS and JS cannot reach it, and its requests are same-origin, so no CORS. The frame reports its height to the host via `postMessage` (origin, source and message type are validated, height is clamped to 40-2000 px).

### inline mode

```mermaid
flowchart TB
  subgraph page["Host website (third-party page)"]
    loader["loader.js"]
    state["Client state<br/>useState + auth token"]
    ui["Poll UI<br/>mounted in the host DOM"]
  end

  app["App server<br/>/w/*"]
  api["API server<br/>/api/*"]
  redis[("Redis cache<br/>poll aggregates")]
  db[("PostgreSQL<br/>polls, options, votes")]

  loader -->|"GET inline.js"| app
  loader -->|"mounts"| ui
  ui --> state
  state <-->|"CORS + Bearer token"| api
  api --> redis
  api --> db
```

No extra document and natural height, but it shares the host's CSS and globals, and API calls are cross-origin.

| | iframe | inline |
|---|---|---|
| CSS and JS isolation | full | none |
| Height | `postMessage` | natural |
| Requests | same-origin | cross-origin (CORS) |
| Use when | the host is untrusted | you control the host |

### Considered: Shadow DOM

A third mode that mounts the widget into a shadow root on the host page would isolate styles without an iframe and keep the natural height. It is deliberately not implemented: Shadow DOM isolates CSS but not JavaScript, so it shares inline mode's exposure to hostile scripts (the **Buggy polyfill** toggle in the demo would still affect it), and inherited properties such as `font` and `color` still cross the boundary unless reset. For untrusted pages the iframe stays the safer default, and inline covers hosts you control. Adding it later is a small change: `mountPollWidget` would render into `target.attachShadow({ mode: "open" })` instead of `target`.

### Considered: React Query / RTK Query

The widget's data layer is plain `fetch` plus `useState`/`useEffect`, wrapped in one hook (`src/hooks/usePoll.ts`) that holds all poll logic (loading, optimistic voting, reconciliation with the server, popularity ordering) while components only render. TanStack Query and RTK Query (which also pulls in Redux Toolkit) are deliberately not used: the widget is downloaded by every third-party page that embeds it, so bundle size is a direct cost to people who did not choose our dependencies. Its needs are one `GET` and two mutations on a single poll, so caching, request deduplication and refetch policies would add tens of kilobytes for features it does not use. Staying on React alone keeps the bundle small. Revisit if the widget grows many endpoints or needs shared cache across components.

## Quick start

Requires Node.js 22+, [pnpm](https://pnpm.io) and Docker (Compose v2).

```bash
pnpm setup:demo   # once: install, start Postgres + Redis, build the widget, create tables, seed the poll and demo votes (React and Vue at 16 each, so the popularity sorting is visible)
pnpm demo         # API + widget files on :3001, demo host on :2000
```

Open **http://localhost:2000**. Things to try:

- Vote in both widgets and reload: votes persist.
- Tick **Hostile CSS** and **Buggy polyfill** (`?css=1&js=1`) and compare the two modes.
- Open a private window: you get a new anonymous identity.

The demo page (`localhost:2000`) loads the widget from `127.0.0.1:3001`, so it is genuinely cross-origin. Stop the databases with `pnpm infra:down`.

## Embedding

```html
<div data-poll-widget data-poll="frameworks" data-mode="iframe" data-max-options="4"></div>
<script async src="https://YOUR-SERVER/w/loader.js"></script>
```

| Attribute | Meaning |
|---|---|
| `data-poll-widget` | Marks the element the widget renders into |
| `data-poll` | Poll id (required) |
| `data-mode` | `iframe` (default) or `inline` |
| `data-max-options` | Maximum number of options to render |

The loader finds the server origin from its own `src`. The server sends `frame-ancestors *`, so anyone can frame it; restrict that to your customers' origins before real use.

## API

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/identity` | none | Issues a signed anonymous token |
| `GET` | `/api/polls/:id` | optional | Poll with counts; `userVotedForOption` needs a token |
| `POST` | `/api/polls/:id/vote` | required | Body `{ "optionId": "react" }`, idempotent |
| `DELETE` | `/api/polls/:id/vote?optionId=react` | required | Removes the user's vote |

Writes return the full, fresh poll so the client can reconcile its optimistic update. Errors: `400` bad input, `401` bad token, `404` unknown poll or option. `totalVotes` is the number of respondents, not of votes (multi-select).

## Data model

```mermaid
erDiagram
  POLLS ||--|{ POLL_OPTIONS : has
  POLL_OPTIONS ||--o{ VOTES : receives
  POLLS {
    text id PK
    text question
    timestamptz last_updated
  }
  POLL_OPTIONS {
    text poll_id PK, FK
    text id PK
    text label
    int position
  }
  VOTES {
    uuid id PK
    text poll_id FK
    text option_id FK
    text user_id
    timestamptz created_at
  }
```

- `count` and `totalVotes` are derived from `votes`, never stored, so they cannot drift.
- `UNIQUE (user_id, poll_id, option_id)` makes voting idempotent (`INSERT ... ON CONFLICT DO NOTHING`).
- Option ids are unique only within a poll, hence the composite foreign key and `poll_id` on `votes`.
- Redis holds the per-poll aggregates (`poll:{id}:counts`, TTL 1 h). A write commits to Postgres first and deletes the key **after** commit, so a concurrent reader cannot re-cache stale data. `userVotedForOption` depends on the viewer, so it is queried per request and not cached.

## Identity

The server issues an HMAC-signed anonymous token (`POST /api/identity`). The client keeps it in `localStorage` and sends `Authorization: Bearer <token>`; on a `401` it fetches a new one and retries once. A cookie would be a third-party cookie (blocked by Safari, restricted elsewhere) and would force credentialed CORS in inline mode, so a bearer token is used instead. It is an anonymous identity, not authentication: clearing storage creates a new one.

## Project structure

```
apps/
  server/   Hono API (src/app.ts, routes.ts, config.ts), Postgres + Redis store in src/db
  widget/   React widget: src/api (client, auth), src/hooks (usePoll: business logic), src/components (rendering only), src/lib, mount + entry points
  demo/     Demo host page
```

Tests live in a `__tests__` folder next to the code they cover.

## Testing

- **Widget** (vitest + jsdom + Testing Library): components, `mount`, API client and auth. No services needed.
- **Server**: API tests run against a real Postgres and Redis (a separate `poll_test` database and Redis db 1), truncating `votes` and flushing the cache before each test.

```bash
pnpm --filter @poll/widget test   # widget tests
pnpm infra && pnpm test:setup   # once: creates and seeds poll_test
pnpm test:server                # server tests
pnpm build:check                # lint + cycles + typecheck + widget tests + build
pnpm e2e                        # Playwright against the real stack (see below)
```

### E2E

Playwright (`e2e/`) drives the demo page in Chromium against the real API, Postgres and Redis, for both iframe and inline mode: render, vote, reload persistence, unvote, a fresh anonymous identity, and the iframe under hostile CSS and a broken `JSON.stringify`. It starts the API and the demo host itself and uses the `poll_test` database.

```bash
pnpm infra && pnpm test:setup && pnpm build   # once
pnpm exec playwright install chromium         # once
pnpm e2e
```

### CI

GitHub Actions (`.github/workflows/ci.yml`) runs on every pull request and push to `main`, so you do not have to run anything locally to get a verdict:

| Job | What it runs |
|---|---|
| `check` | `pnpm build:check`: ESLint, circular dependencies (madge), `tsc`, widget tests, build |
| `integration` | builds the widget, starts Postgres and Redis from `docker-compose.yml`, runs the server tests and, only if they pass, the Playwright e2e tests; the HTML report is uploaded on failure |
| `ci-ok` | single status to require in branch protection |

## Configuration

| Variable | Default | Notes |
|---|---|---|
| `PORT` | `3001` | |
| `DATABASE_URL` | `postgres://poll:poll@localhost:5432/poll` | |
| `REDIS_URL` | `redis://localhost:6379` | |
| `CORS_ORIGIN` | `*` | Narrow it if the API is not meant to be public |
| `TOKEN_SECRET` | `dev-secret` | Required when `NODE_ENV=production`; the server refuses to start without it |

`GET /health` returns `{ "status": "ok" }` for probes.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Widget does not appear | Check the console and network tab: is `loader.js` served from the right origin, is the poll id correct? |
| `404 poll_not_found` | Empty database: `pnpm db:init` |
| `ECONNREFUSED` on 5432 or 6379 | Docker is not running: `pnpm infra` |
| iframe is blank | The host's CSP blocks framing our origin (`frame-src`) |
| Port 2000 or 3001 is busy | Stop the other process or change the port (`PORT` for the API, `apps/demo/server.ts` for the demo) |

## Roadmap

- Accessibility pass.
- Admin endpoint for creating polls, rate limiting (notably `POST /api/identity`, which currently mints tokens without limits).
