# Quickstart

Get GarTexHub running locally. For the canonical, always-current guide see [[Docs-developer-local-setup]] — this page stays deliberately short.

## Prerequisites

- Node.js 22+ (see `.nvmrc` / `package.json` engines)
- PostgreSQL 15+ (or the provided Docker Compose stack)
- Redis (optional, enables caching and queues)

## Steps

```bash
git clone https://github.com/gamertoky1188gro/A-Peronson-s-Website.git
cd A-Peronson-s-Website
npm ci
cp .env.example .env       # fill in DATABASE_URL etc.
npx prisma migrate deploy
npm run dev:full           # API + Vite dev server
```

- Frontend: http://localhost:5173
- API: http://localhost:4000
- Log TUI: `npm run logs` (optional)

## First login

Seed data creates demo users of each role (see `prisma/seed.js` if present). Otherwise register at `/signup` and pick a role. See [[Roles]] for what each role can do.

## If something breaks

- Port in use? Change `PORT` in `.env`.
- Prisma errors? `npx prisma migrate status` and see [[Docs-developer-database]].
- Blank page on mobile? See the environment notes in [[Docs-developer-deployment]].
- Anything else: [[Docs-developer-contributing]] and the issue tracker.
