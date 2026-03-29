# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run Vitest tests
npm run setup        # Install deps + Prisma generate + migrate
npm run db:reset     # Reset the SQLite database
```

Run a single test file: `npx vitest run src/path/to/test.test.ts`

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates them and edits them via tool calls in real time.

### Request Flow

1. User message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Route calls `streamText()` (Vercel AI SDK) with Claude Haiku 4.5 via `src/lib/provider.ts`
3. AI uses `str_replace_editor` and `file_manager` tools (defined in `src/lib/tools/`) to create/modify files in the virtual file system
4. File changes stream back to the client via `FileSystemContext` (`src/lib/contexts/`)
5. `PreviewFrame` (`src/components/preview/`) compiles files at runtime using `@babel/standalone` and renders the component live

### Virtual File System

All generated code lives in memory — nothing is written to disk during generation. `src/lib/file-system.ts` implements the in-memory FS. Projects serialize this FS to JSON and store it in SQLite via Prisma (`prisma/schema.prisma`).

### AI Provider

`src/lib/provider.ts` returns a `MockLanguageModel` when `ANTHROPIC_API_KEY` is not set, enabling development without credentials. The real provider uses `@ai-sdk/anthropic` with prompt caching enabled on the system prompt.

### Auth

JWT-based auth (`src/lib/auth.ts` + `src/middleware.ts`) using `jose`. Sessions stored in Prisma (SQLite). Anonymous usage is supported — projects are ephemeral until the user logs in.

### UI Layout

`src/app/main-content.tsx` is the primary shell: three resizable panels (Chat | Code Editor | Preview). Chat state and FS state are managed via React contexts in `src/lib/contexts/`.

## Key Paths

| Path | Role |
|------|------|
| `src/app/api/chat/route.ts` | Streaming AI endpoint |
| `src/lib/file-system.ts` | In-memory virtual FS |
| `src/lib/provider.ts` | Claude / mock model selector |
| `src/lib/tools/` | AI tool definitions (`str_replace_editor`, `file_manager`) |
| `src/lib/prompts/` | System prompts sent to Claude |
| `src/lib/contexts/` | React contexts for FS and Chat state |
| `src/components/preview/` | Runtime Babel compilation + live render |
| `src/actions/` | Next.js server actions (project CRUD) |
| `prisma/schema.prisma` | SQLite schema (User, Project) |

## Environment

Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY` (optional — mock fallback works without it). The `JWT_SECRET` env var is required for auth in production.
