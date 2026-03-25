# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe UI components in a chat interface, and Claude generates/edits React code that renders in a sandboxed iframe in real time.

## Commands

```bash
npm run dev          # Start dev server (Next.js + Turbopack)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (unit tests)
npm run setup        # First-time setup: install deps + Prisma generate + migrate
npm run db:reset     # Reset SQLite database
```

Run a single test file: `npx vitest src/lib/__tests__/file-system.test.ts`

Environment: requires `ANTHROPIC_API_KEY` in `.env.local`. Without it, the app uses a mock provider.

## Architecture

### Three-Panel UI

`src/app/main-content.tsx` renders the main shell with resizable panels:
- **Left (35%)**: Chat interface (`src/components/chat/`)
- **Right (65%)**: Tabbed view — Live Preview (`src/components/preview/PreviewFrame.tsx`) or Code Editor (`src/components/editor/`)

### AI Code Generation Flow

1. User sends prompt → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Route streams a Claude response using the Vercel AI SDK
3. Claude calls two tools: `str_replace_editor` (view/create/edit files) and `file_manager` (create/delete files/dirs)
4. Tool implementations live in `src/lib/tools/`
5. File changes update the virtual file system → triggers live preview re-render

### Virtual File System

`src/lib/file-system.ts` — an in-memory `VirtualFileSystem` class. No disk writes. State is managed via `src/lib/contexts/file-system-context.tsx` and serialized to JSON in the database for authenticated users.

### Live Preview

`src/components/preview/PreviewFrame.tsx` — compiles JSX via Babel (`src/lib/transform/jsx-transformer.ts`), bundles into blob URLs with import maps, and executes in a sandboxed iframe. Hot-reloads on any file system change.

### Auth & Persistence

- JWT sessions via `jose` + `bcrypt` passwords (`src/lib/auth.ts`)
- Server actions in `src/actions/` handle auth and project CRUD
- `src/middleware.ts` protects `/api/projects` and `/api/filesystem` routes
- Anonymous users can use the app; projects are optionally saved on sign-in

### Database

SQLite via Prisma (`prisma/schema.prisma`). Two models: `User` and `Project`. Project stores `messages` and `data` (file system) as JSON blobs. Generated client outputs to `src/generated/prisma`.

### AI Prompt Rules

The system prompt (`src/lib/prompts/generation.tsx`) enforces:
- Entry point must always be `/App.jsx`
- Tailwind CSS only — no inline styles, no CSS files
- Use `@/` alias for internal imports
- Virtual filesystem root is `/`

### Path Alias

`@/*` maps to `src/*` (configured in `tsconfig.json`).
