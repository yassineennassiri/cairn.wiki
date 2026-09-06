## Problem
Build and deploy a complete feature end to end: paste a URL, save it,
and see the saved links listed. Ship it live, not just running locally.

## Principle
- The data model comes first. It is the foundation every layer is built
  on. Deciding the fields (id, url, createdAt) before any code meant the
  frontend, backend, and database never disagreed about what a link is.
  Adding a field later is cheap (additive); getting the shape wrong after
  real data exists is expensive (a breaking change plus a backfill).
- Same machine means a plain import; different machines mean a request
  over the network. page.tsx (browser) and route.ts (server) cannot call
  each other directly, so they talk over HTTP. route.ts and the Prisma
  Client share a server, so that is an ordinary function call.
- The screen is a picture of state, not the database. After a save, the
  list only refreshes because we update state (refetch). The save
  succeeding and the list showing it are two separate jobs.
- Build back to front (database, Client, handler, form) so each layer is
  provable before the one above it depends on it.
- schema.prisma is the blueprint. The Prisma Client and the Neon table are
  built from it at setup. Never edit either by hand; change the schema and
  re-run migrate.

## Fix
Four players carry a save:
page.tsx (form + list, browser)
  -> POST /api/links over HTTP
route.ts (route handler, server)
  -> prisma.link.create (in-program call)
Prisma Client (server)
  -> SQL over the network
Neon Postgres (Link table)
Then the browser refetches (GET /api/links) and re-renders the list,
newest first.

## Problem met and parked
findMany with no limit does not scale: at large row counts the database
ships everything, the server can run out of memory, the browser is handed
more than it can draw, and it all works fine until scale exposes it.
Capped at take: 100 for now. Pagination is the real answer, deferred to a
later milestone.