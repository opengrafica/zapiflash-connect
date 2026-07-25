# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single client-side SPA: Vite + React 18 + TypeScript + shadcn/ui + Tailwind. No backend, database, auth, API, or environment variables are involved.

- Package manager: npm (`package-lock.json`). `bun.lock`/`bun.lockb` are also committed but `bun` is not installed; use npm.
- Standard commands are in `package.json` scripts: `npm run dev`, `npm run build`, `npm run lint`, `npm run test` (see `package.json`).
- Dev server runs on port **8080** (configured in `vite.config.ts`, `host: "::"`), not the Vite default 5173.
- `npm run lint` currently reports 3 pre-existing errors + warnings in template files (`src/components/ui/command.tsx`, `src/components/ui/textarea.tsx`, `tailwind.config.ts`). These exist on a clean checkout and are unrelated to new changes.
- Tests use Vitest + jsdom; run once with `npm run test` (`npm run test:watch` for watch mode).
