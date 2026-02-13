## Kodnest Monorepo

This repository contains the Kodnest web app, background workers, shared modules, and infrastructure.

### Structure

- **apps/web**: Next.js web frontend (auth, dashboard, APIs, features)
- **apps/worker**: Background worker / queue processors
- **packages/db**: Prisma schema and database client
- **packages/modules**: Domain modules (auth-profile, job-tracker, readiness, resume, notifications, analytics)
- **packages/ai-gateway**: AI gateway and model router
- **packages/events**: Event outbox and publishers
- **packages/shared**: Shared types, errors, logger, utilities, validators
- **packages/config**: Env, feature flags, security config
- **infra**: Docker and helper scripts for local infra
- **docs**: PRD, architecture, runbooks, testing

### Prerequisites

- Node.js (LTS recommended)
- pnpm (v9+)
- Docker and Docker Compose

### Quick local setup

1. **Install dependencies**

   ```bash
   pnpm install
   ```

2. **Start local infrastructure (Postgres, Redis, Mailpit)**

   ```bash
   docker compose -f docker-compose.local.yml up -d
   ```

3. **Set up environment**

   - Copy `.env.example` to `.env` at the repo root
   - Fill in any missing secrets / API keys as needed

4. **Run apps (once they are implemented)**

   - Web app:

     ```bash
     pnpm dev:web
     ```

   - Worker:

     ```bash
     pnpm dev:worker
     ```

   - Or via Turbo:

     ```bash
     pnpm dev
     ```

### Testing (future)

- Unit tests: `pnpm test`
- Integration tests: TBD
- E2E tests: TBD

### Notes

- This repo is configured as a pnpm workspace; each app/package will define its own `package.json` and `tsconfig.json`.
- `docker-compose.local.yml` is intended for local development only and is not production-ready.

