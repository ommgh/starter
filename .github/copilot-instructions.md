# Copilot instructions for `starter`

## Build, lint, and local run commands

- Preferred package manager: Bun (`bun.lock` is present).
- Start dev server: `bun run dev` (serves on `http://localhost:3000`)
- Create production build: `bun run build`
- Run production server: `bun run start`
- Lint: `bun run lint` (Biome check)
- Format: `bun run format` (Biome write mode)
- Tests: there is currently no `test` script and no `*.test`/`*.spec` files in the repo.

## High-level architecture

- This is a Next.js 16 App Router app. Route segments live under `src/app`, including grouped auth pages in `src/app/(auth)`.
- The root layout (`src/app/layout.tsx`) composes global providers:
  - `ThemeProvider` from `next-themes`
  - `TRPCReactProvider` for TanStack Query + tRPC client state
- tRPC is wired end-to-end:
  - Procedures/routers: `src/trpc/routers/_app.ts`
  - Context factory: `src/trpc/init.ts`
  - API adapter route: `src/app/api/trpc/[trpc]/route.ts`
  - Client provider/hooks: `src/trpc/client.tsx`
  - Server utilities for server components: `src/trpc/server.tsx`
- Better Auth is wired through Next.js route handlers:
  - Auth config: `src/lib/auth.ts` (Prisma adapter + email/password enabled)
  - Auth API handlers: `src/app/api/auth/[...all]/route.ts`
  - Browser auth client: `src/lib/auth-client.ts`
- Prisma is the data layer:
  - Schema/models: `prisma/schema.prisma` (auth-focused models)
  - Generated client output: `src/generated/prisma`
  - App singleton client: `src/lib/db.ts`

## Key codebase conventions

- Use `@/*` path aliases (see `tsconfig.json`) instead of deep relative imports.
- Import Prisma client from `@/generated/prisma/client` (not `@prisma/client`) because generator output is customized.
- Treat `src/generated/prisma/**` as generated code; do not hand-edit it.
- Use Biome (`biome.json`) for linting/formatting; this repo does not use ESLint/Prettier scripts.
- Respect server/client boundaries explicitly:
  - Client components/providers declare `"use client"`.
  - Server-only modules use `import "server-only"` where applicable.
- React Compiler is enabled in `next.config.ts`; preserve compatibility with modern React patterns.
- UI primitives come from local shadcn-style components under `src/components/ui` and use `cn()` from `src/lib/utils.ts` for class composition.
- Form pattern in auth components is `react-hook-form` + Zod schemas with shared field primitives from `src/components/ui/field.tsx`.
