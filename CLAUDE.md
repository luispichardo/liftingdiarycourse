# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server (localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture

- **Next.js 16 App Router** — all routes live under `src/app/`. Each folder becomes a route segment; `layout.tsx` wraps child pages, `page.tsx` is the route entry point.
- **React 19 / TypeScript** — strict mode enabled; use the `@/*` path alias for imports (maps to `src/`).
- **Tailwind CSS v4** — imported via `globals.css`; PostCSS handles the build pipeline.
- No custom domain logic exists yet — the app is at the create-next-app boilerplate stage.
