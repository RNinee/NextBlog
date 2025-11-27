# Blog2 – Next.js Data Fetching Lab

## Overview
A small blog playground for experimenting with the Next.js App Router, React Server Components, and client-side data fetching patterns. It exposes a `/posts` route with filtering, detail pages, and a server action that inserts new posts into a LibSQL database.

## Stack Highlights
- **Next.js App Router** with `next/form` search, shared layout, and API routes for `/api/posts`.
- **TanStack Query (React Query)** for client components that call the API, manage loading/error states, and avoid race conditions through `queryKey`s.
- **LibSQL (@libsql/client)** accessed from server actions/queries plus a seeding script in `src/scripts/createDatabase.mjs`.
- **Zod** schemas (`src/data/schema.ts`) to validate everything that crosses the network boundary.
- **Error handling UX** via `react-error-boundary`, a `Loading` skeleton, and explicit error messages.

## TanStack Query Cheat Sheet
- `Providers` (`src/components/Providers.tsx`) creates the shared `QueryClient` so every route can access cached data.
- `PostList` (`src/components/PostList.tsx`) calls `useQuery` with `['posts', criteria]` to dedupe/search posts, surface `isPending`/`error`, and throw to the error boundary when the fetch fails.
- `PostDetail` (`src/components/PostDetail.tsx`) uses `useQuery` with `['post', id]` so navigating between IDs refetches safely without race conditions.
- `NewPost` (`src/components/NewPost.tsx`) wires `useMutation` to the `createPost` server action and invalidates `['posts']` so the lists refresh after a successful insert.

## What I Practiced / Learned
- Wire up React Query `useQuery` hooks (`src/components/PostList.tsx`, `PostDetail.tsx`) so each `queryKey` (`['posts', criteria]`, `['post', id]`) isolates cached data and prevents stale overwrites.
- Build API routes (`src/app/api/posts`) that fan out to reusable LibSQL query helpers (`src/data/queries.ts`) and keep the client limited to HTTP GETs that can be cached/deduped.
- Implement a server action (`src/data/createPost.ts`) marked with `'use server'`, perform mutations safely on the server, and call `revalidatePath('/posts')` so the next request sees fresh content.
- Use `useMutation` + `queryClient.invalidateQueries` (`src/components/NewPost.tsx`) to bridge client UI with the server action and refresh React Query caches after writes.
- Surface predictable UX states: a header search form (`src/app/Header.tsx`) streams criteria through URL params, skeleton placeholders appear while queries run, and throwing errors in fetchers triggers the boundary/fallback UI.

## Project Tour
- `src/app/posts/page.tsx` – resolves `searchParams`, renders create button + `PostList`.
- `src/components/PostList.tsx` – client component fetching `/api/posts` with schema validation and shared loading/error UI.
- `src/components/PostDetail.tsx` – fetches one post by id and shows the detail screen.
- `src/components/NewPost.tsx` – triggers the `createPost` server action via `useMutation` and invalidates `['posts']` queries.
- `src/data/createPost.ts` – LibSQL insert + `revalidatePath` helper for writes.
- `src/scripts/createDatabase.mjs` – seeds the SQLite-compatible file DB with sample posts.

## Running Locally
1. Install deps: `pnpm install`.
2. Create `.env.local` with `DB_URL=file:src/data/blog.db` (or your Turso/libsql URL + auth token).
3. Seed the database (optional but handy): `pnpm tsx src/scripts/createDatabase.mjs`.
4. Start dev server: `pnpm dev` and visit `http://localhost:3000`.

Adjust the seed data or LibSQL connection to keep experimenting with React Server Actions, React Query caching, and Next.js App Router features.
