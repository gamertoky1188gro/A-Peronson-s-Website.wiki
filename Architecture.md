# Architecture

GarTexHub is a React/Vite single-page app talking to an Express API, backed by PostgreSQL via Prisma. Full detail is in [[Docs-developer-architecture]] — this page is the 60-second map.

## System shape

```
React 19 + Vite  ──fetch/WS──►  Express API (server/)  ──►  Prisma ──► PostgreSQL
      │                              │
      └─ Tailwind v4 + Lenis         ├─ WebSockets (chat, calls, notifications, /ws/logs)
                                     ├─ Upload pipeline (private, HMAC-signed URLs)
                                     ├─ OpenSearch (optional search backend)
                                     └─ opencode runtime (AI investigation tooling)
```

## Where things live

| Concern | Location |
|---|---|
| Pages/routes | `src/pages/`, `src/App.jsx` (route manifest + role guards) |
| Components | `src/components/` |
| API routes | `server/routes/`, mounted in `server/server.js` |
| Services | `server/services/` (uploads, document access, assistant, queues) |
| Authorization | `server/utils/permissions.js`, `server/middleware/` |
| Schema | `prisma/schema.prisma` |
| Shared config | `shared/` |

## Cross-cutting rules worth knowing

- **Role-based access everywhere**: public, buyer, buying_house, factory, admin, owner. Nav hides what you can't open; direct URLs get access-denied (see [[History-Map]] for the hardening commits).
- **Private files** are served only via short-lived HMAC-signed URLs through `/api/files/content` — see [[Docs-developer-security]].
- **Viewport-locked dashboards** on `/owner`, `/contracts`, `/leads`, `/verification` — `h-dvh overflow-hidden` + internal scroll areas.
- **Generated references**: API/database/env references are generated — see `scripts/docs/generate-reference.mjs` and [[Docs-developer-api-reference]].

## Learn more

- [[Docs-developer-database]] — data model
- [[Docs-developer-security]] — auth, signed URLs, hardening
- [[Docs-developer-deployment]] — Render deployment, env vars, `render.yaml`
- [[Docs-developer-testing]] — test strategy and CI
- [[Site-Index]] — every architecture/service doc by folder
