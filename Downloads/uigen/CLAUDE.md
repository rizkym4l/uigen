# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style

Use comments sparingly — only for logic that is non-obvious or complex.

## Commands

```bash
# First-time setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm lint

# Run all tests
npm test

# Run a single test file
npx vitest src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the database
npm run db:reset

# Re-run Prisma migrations after schema changes
npx prisma migrate dev
```

## Architecture Overview

UIGen is a Next.js 15 App Router application where users chat with Claude to generate React components, which are previewed live in an iframe.

### Request Flow

1. User types a prompt in `ChatInterface` → submitted to `POST /api/chat`
2. The API route (`src/app/api/chat/route.ts`) calls Claude via the Vercel AI SDK with two tools:
   - `str_replace_editor` — create/edit files with string replacement
   - `file_manager` — rename/delete files
3. As Claude streams tool calls back, the client's `onToolCall` handler (in `ChatContext`) calls `handleToolCall` from `FileSystemContext`, which mutates the in-memory `VirtualFileSystem`
4. Every `VirtualFileSystem` mutation increments `refreshTrigger`, causing `PreviewFrame` to re-render the iframe

### Virtual File System

The entire generated codebase lives **only in memory** — nothing is written to disk. `VirtualFileSystem` (`src/lib/file-system.ts`) is a tree of `FileNode` objects. It serializes to/from plain JSON for API transport and database persistence.

When a project is saved to DB, `fileSystem.serialize()` stores the file tree as JSON in `Project.data` and the chat history in `Project.messages`.

### Live Preview Pipeline

`PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) drives the preview:

1. Calls `createImportMap()` from `src/lib/transform/jsx-transformer.ts`
2. That function uses `@babel/standalone` to transpile each JSX/TSX file in the VFS into a blob URL
3. Third-party npm packages are mapped to `https://esm.sh/<package>`
4. The resulting import map + entry point HTML is injected into an `<iframe srcdoc>`
5. Tailwind CSS is loaded via CDN (`https://cdn.tailwindcss.com`) inside the iframe

The preview auto-discovers the entry point: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx`.

### Authentication

JWT-based sessions using `jose`, stored in an `httpOnly` cookie (`auth-token`). Auth is server-only (`src/lib/auth.ts` imports `"server-only"`). The middleware (`src/middleware.ts`) protects routes. Users can also use the app anonymously; anonymous work is tracked in `src/lib/anon-work-tracker.ts` and can be claimed after sign-up.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models:
- `User` — email + bcrypt-hashed password
- `Project` — belongs to a nullable `userId`, stores serialized file tree (`data`) and chat history (`messages`) as JSON strings

Prisma client is generated to `src/generated/prisma`.

### Key Contexts

- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — owns the `VirtualFileSystem` instance, exposes file CRUD, `handleToolCall`, and `refreshTrigger`
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — wraps `useChat` from `@ai-sdk/react`, wires AI tool calls into `FileSystemContext`

Both contexts must wrap together; `ChatProvider` depends on `FileSystemProvider`.

### Environment Variables

- `ANTHROPIC_API_KEY` — if absent, a mock provider returns static code (useful for development without billing)
- `JWT_SECRET` — defaults to `"development-secret-key"` if not set

### Testing

Tests use Vitest + jsdom + React Testing Library. Test files live in `__tests__/` subdirectories alongside the code they test.
