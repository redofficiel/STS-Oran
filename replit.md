# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

This project is a maritime port STS crane operator tracking application — "STS Portique Tracker". It has two views:
- **Operator interface** (`/`): Mobile-first form for operators to log daily crane shifts
- **Admin interface** (`/admin`): Table view with filters for reviewing all recorded shifts

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── sts-tracker/        # React frontend (operator + admin views)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package
```

## Database Schema

### `operateurs` table
- `id` serial PK
- `nom` text — operator's name
- `brigade` text — brigade (A, B, C, D)

### `shifts` table
- `id` serial PK
- `date` date — shift date
- `shift` text — Matin / Soir / Nuit
- `sts` integer — STS crane number (1, 2, 3)
- `navire` text — ship name
- `brigade` text — brigade (A, B, C, D)
- `operateur` text — operator name
- `mouvements` integer — number of container moves
- `heures` real — hours worked
- `rendement` real — auto-computed (mouvements / heures)
- `created_at` timestamp

## Business Logic

- **Rendement** = mouvements / heures (auto-computed server-side)
- **Duplicate protection**: one shift per operator per date (server returns 409 on duplicate)
- Operators are seeded in the `operateurs` table; brigades/operator lists are also embedded in frontend constants

## API Endpoints

- `GET /api/healthz` — health check
- `GET /api/shifts` — list shifts (filters: date, sts, brigade)
- `POST /api/shifts` — create shift (returns 409 on duplicate)
- `GET /api/shifts/stats` — summary stats (totalShifts, totalMouvements, avgRendement, etc.)
- `GET /api/operators` — list operators (filter by brigade)

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json`. Root `tsconfig.json` lists all lib packages as project references.

- `pnpm run typecheck` — full typecheck
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API client/Zod from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes

## Root Scripts

- `pnpm run build` — runs typecheck then recursively builds all packages
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references
