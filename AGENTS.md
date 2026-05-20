## Cursor Cloud specific instructions

### Overview

This repo contains Proxmox VE Helper-Scripts (bash) and a Next.js 15 website frontend in `frontend/`. The bash scripts are for Proxmox hosts and cannot be run locally. The website frontend is the main developable component.

### Quick reference (frontend)

- **Install**: `cd frontend && npm install --legacy-peer-deps`
- **Dev server**: `cd frontend && npm run dev` (serves on http://localhost:3000)
- **Lint**: `cd frontend && npm run lint`
- **Tests**: `cd frontend && npx vitest run` (use `run` to avoid watch mode)
- **Type-check**: `cd frontend && npm run typecheck`
- **Format**: `cd frontend && npm run format:check`

### Gotchas

- `npm install` requires `--legacy-peer-deps` due to React 19 RC peer dependency conflicts with some Radix UI packages.
- The Next.js app uses `basePath: "/ProxmoxVE"` for GitHub Pages deployment, so the local URL is `http://localhost:3000/ProxmoxVE` (not `/`).
- Turbopack is used in dev mode (`next dev --turbopack`); some Webpack-specific config warnings appear but are harmless.
