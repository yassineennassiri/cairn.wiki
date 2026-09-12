# Milestone 1: CRUD Core (Save a Link)

This is the reference note for the first milestone of Cairn. It records what
was built, how the pieces fit, and the concepts learned, so a future reader
with no memory of the work can rebuild the understanding without re-deriving
it. Read it top to bottom the first time; after that, jump to the section you
need.

---

## 1. What this milestone built

Cairn is a private "read it later" app. A user pastes a URL, saves it, and
sees the list of saved links, newest first. This milestone took it from an
empty project to a working feature deployed on the public internet.

From the user's chair, the finished feature does four things:

- **Save**: paste a URL into a box, click Save, and it is stored.
- **See**: the saved links appear as a list on the page.
- **Remove**: click Delete on a link and it is gone, from the page and the
  database.
- **Live**: the app runs on the internet, reachable by anyone, not just on the
  laptop it was built on.

Save, See, and Remove are the C, R, and D of CRUD (Create, Read, Update,
Delete). Cairn has no Update: there is nothing to edit on a saved link, so that
letter is deliberately absent. "CRUD core" here means Create, Read, Delete.

The goal of the milestone was not the feature for its own sake. It was to
build one complete CRUD feature end to end and ship it, and to understand
every layer well enough that AI-generated code could not fool me.

---

## 2. The cast: the four players and where each runs

Five files carry the feature. Each has one job, and each runs on a specific
machine. The machine each runs on is the single most important fact, because it
explains how they are allowed to talk to each other.

| Player | File | Runs on | Its one job |
|--------|------|---------|-------------|
| Frontend | `app/page.tsx` | the browser (user's machine) | collect input, show the list, delete buttons |
| Backend (collection) | `app/api/links/route.ts` | the server | save (POST) and list (GET) links |
| Backend (one link) | `app/api/links/[id]/route.ts` | the server | delete (DELETE) one specific link |
| Prisma Client | `lib/prisma.ts` | the server | talk to the database on everyone's behalf |
| Database | Neon `Link` table | Neon's server | store the rows permanently |

Note the two backend files, and why there are two. `app/api/links/route.ts`
answers `/api/links`, the address of the whole collection, so it holds the
operations that act on the collection: save a new link and list them all.
`app/api/links/[id]/route.ts` answers `/api/links/5`, the address of one
specific link, so it holds the operation that acts on a single member: delete.
That split is not arbitrary; it follows the web convention that a collection
and one of its members have different addresses. Section 6 explains the `[id]`
folder in full.

Three supporting files stand around the cast:

- `prisma/schema.prisma`: the blueprint the Client and the table were built from.
- `.env`: holds the database's secret connection string. Never committed.
- `app/layout.tsx`: the frame every page renders inside.

---

## 3. The architecture map

Here is the still picture of the parts and how they connect.

```mermaid
flowchart LR
    P["page.tsx<br/>browser: form, list, delete buttons"]
    R["api/links/route.ts<br/>server: POST + GET"]
    RID["api/links/[id]/route.ts<br/>server: DELETE"]
    C["lib/prisma.ts<br/>Prisma Client, server"]
    DB[("Neon<br/>Link table")]
    P -->|"HTTP: POST, GET to /api/links"| R
    P -->|"HTTP: DELETE to /api/links/5"| RID
    R -->|"import and call (same program)"| C
    RID -->|"import and call (same program)"| C
    C -->|"SQL query (network crossing)"| DB
```

**The load-bearing insight: two of the three connections cross a network, and
only the middle one is a normal code import.** That single difference explains
the whole architecture.

- **`page.tsx` cannot import `route.ts`.** They run on different machines. The
  page runs in the browser on the user's laptop; the handler runs on the
  server. Two programs on two machines cannot call each other's functions
  directly, so they send messages over the network. That message is an HTTP
  request, and in the code it is the `fetch("/api/links", ...)` calls inside
  `page.tsx`.
- **`route.ts` can import `lib/prisma.ts`.** They both run on the server, in
  the same running program. Same machine, same process, so a plain import and
  function call works, no network involved. That is the
  `import { prisma } from "@/lib/prisma"` line and the `prisma.link.create(...)`
  call.
- **The Client to Neon connection crosses the network again.** The Client is
  on the server; the database is on Neon's server. Different machines, so that
  call travels the network too, this time as SQL.

The rule to keep: **same machine means import, different machines means send a
request over the network.** The separation is not an accident of how the code
was written. It is forced by where each part runs.

---

## 4. How a save travels

A single Save click sets off two full round trips: one to write the link, one
to read the list back. This sequence diagram shows every arrow firing in order.

```mermaid
sequenceDiagram
    participant U as User
    participant P as "page.tsx (browser)"
    participant R as "route.ts (server)"
    participant C as "Prisma Client (server)"
    participant DB as "Neon: Link table"
    U->>P: type URL, click Save
    Note over P: handleSave() runs
    P->>R: POST /api/links {url}
    Note over P,R: network crossing #1 (HTTP)
    R->>C: prisma.link.create({ data: { url } })
    Note over R,C: same program, plain call
    C->>DB: INSERT INTO Link
    Note over C,DB: network crossing #2 (SQL)
    DB-->>C: new row (id, url, createdAt)
    C-->>R: saved link (typed object)
    R-->>P: 201 Created + link
    Note over P: setUrl(""), then fetchLinks()
    P->>R: GET /api/links
    R->>C: prisma.link.findMany({ take: 100, orderBy })
    C->>DB: SELECT ... ORDER BY createdAt DESC LIMIT 100
    DB-->>C: rows
    C-->>R: array of links
    R-->>P: 200 + links
    P->>U: re-render list, newest first
```

**The top half is the save.** The click runs `handleSave` in `page.tsx`, which
sends a POST to `route.ts`. The handler makes a plain in-program call to the
Client, `prisma.link.create`. The Client sends SQL to Neon. Neon inserts the
row, fills in the `id` and `createdAt` from the schema defaults, and sends the
saved row back up the same path to the browser as `201 Created`.

**The bottom half is why the list refreshes.** After the save returns,
`page.tsx` does two things: `setUrl("")` clears the box, and `fetchLinks()`
fires a second, separate request, a GET, that fetches the fresh list. The new
link is in it because Neon now holds it. Then React re-renders the list.

### When the refetch triggers, and why it must

The refetch happens **immediately after the POST returns its `201`**, inside
`handleSave`. It exists because of one truth about React:

> The screen is not the database. It is a picture of the state. If you do not
> update the state, the screen goes stale even when the data is correct.

If `handleSave` sent the POST, cleared the box, and stopped there with no
`fetchLinks()`, the link would be safely saved in Neon, but the on-screen list
would not change until a manual reload. It would look broken while the data
was right. The save succeeding and the list showing it are two separate jobs.
`fetchLinks()` is the second job.

### The honest cost of this design

The diagram makes the tradeoff visible: one Save is two round trips, one to
write and one to read back. That is the cost of refetch, chosen deliberately
because it is always truthful (the screen always mirrors the database). The
two network crossings are the slow parts, which is why both the handler and
the frontend functions are `async`.

---

## 5. How a delete travels

Delete is the same shape as save, with one new twist: the request must name
*which* link to remove. Save and list act on the whole collection, so neither
needed to identify a specific row. Delete acts on one link, so the id of that
link has to travel with the request.

```mermaid
sequenceDiagram
    participant U as User
    participant P as "page.tsx (browser)"
    participant R as "route.ts in [id] (server)"
    participant C as "Prisma Client (server)"
    participant DB as "Neon: Link table"
    U->>P: click Delete on link 5
    P->>R: DELETE /api/links/5
    Note over R: Next.js captures id = 5 from the URL
    R->>C: prisma.link.delete({ where: { id: 5 } })
    C->>DB: DELETE FROM Link WHERE id = 5
    DB-->>C: row removed
    C-->>R: the deleted link
    R-->>P: 200 OK
    Note over P: fetchLinks() refetches
    P->>U: re-render list without link 5
```

### An HTTP request is method plus address, and sometimes a body

The delete makes visible something that was always true. An HTTP request is not
just an address. It carries three things:

- **A method**: the verb, `GET`, `POST`, or `DELETE`. It says what *kind* of
  action you intend.
- **An address**: the URL. It says *what* you are acting on.
- **Sometimes a body**: extra data, like the `{ url }` that Save's POST carried.

The three Cairn operations differ exactly along these lines:

- **Save**: `POST` to `/api/links`, body `{ url }`. Verb "create", address "the
  collection", body carries the new data.
- **List**: `GET` to `/api/links`, no body. Verb "read", address "the
  collection".
- **Delete**: `DELETE` to `/api/links/5`, no body. Verb "remove", address "this
  one specific link".

On the receiving end, the server reads both the method and the address to pick
exactly one handler: the address `/api/links/5` matches the `[id]` route, and
the method `DELETE` picks the `DELETE` function inside it. Method plus address
together select the handler. This is why one file can hold `POST` and `GET`
side by side, and why the single-link operations live in a different file from
the collection operations.

### Why the id rides in the address, not the body

A design decision sits here, and it was made deliberately. The id could have
travelled in the request body (`{ id: 5 }` sent to `/api/links`). Instead it
rides in the URL path (`/api/links/5`). The reason is a web convention, not
performance: **a specific resource has its own address.** `/api/links` is the
collection; `/api/links/5` is the one link with id 5. That address is
shareable, bookmarkable, and any tool can act on link 5 just by knowing it,
with no special knowledge of the app.

Two things this is *not* about, worth stating because they are tempting wrong
guesses:

- It is not about the browser "knowing" the id. The browser knows the id either
  way; the question is only whether the id becomes part of the address or hides
  in the body.
- It is not an optimisation. Path or body, the handler ends up running the same
  `prisma.link.delete({ where: { id: 5 } })` and the same SQL. And deleting by
  id never scans the table anyway, because the id is the primary key, which is
  indexed, so the database jumps near-directly to the row. Addressing and
  performance are separate matters.

---

## 6. Prisma's two moments

Most confusion about Prisma comes from collapsing two different moments into
one. There is a setup moment that happens once when you run commands, and a
request moment that happens on every save or list. The schema does its work at
setup and then sits idle while requests run.

```mermaid
flowchart TD
    subgraph setup["Setup time (run the commands once)"]
        S["schema.prisma<br/>blueprint: model Link"]
        S -->|"prisma generate"| C["Prisma Client<br/>(generated code)"]
        S -->|"prisma migrate"| T["Neon: Link table"]
    end
    subgraph run["Run time (every request)"]
        Code["your code: prisma.link.create(...)"]
        Code --> C2["Prisma Client"]
        C2 -->|"translates to SQL"| SQL["INSERT / SELECT ..."]
        SQL --> DB[("Neon: Link table")]
        DB -->|"returns rows"| C2
        C2 -->|"typed objects"| Code
    end
```

- **Setup time**: `schema.prisma` is the single blueprint. Two things are
  built from it. `prisma generate` writes the Prisma Client (generated code in
  `app/generated/prisma`). `prisma migrate` builds the real `Link` table in
  Neon. One source, two outputs.
- **Run time**: only the Client and the table are present. Your code calls a
  typed method on the Client, the Client translates it to SQL and sends it to
  Neon, and the result comes back up as a typed object. The schema is nowhere
  in this path.

**Why this matters.** The Client and the table are outputs, downstream of the
schema. That is the reason for two "never do this by hand" rules: never edit
the generated Client, and never change the Neon table by hand. Edit an output
and it no longer matches its blueprint, which is drift. To change anything,
change the schema and re-run the commands, and both outputs rebuild to match.
This is also why growing the model is safe: adding a field later means editing
one file, `schema.prisma`, then migrating, and both outputs follow.

---

## 7. The concepts, grouped

Roughly bottom to top, the way they were learned.

### The data model comes first

The data model is the set of decisions about what to store. Each field is a
claim that "the app needs this." It comes before any code because every layer,
database, backend, frontend, is shaped by what a link is. Settling it first
means the layers never disagree.

Cairn's model, decided by argument before any code:

```prisma
model Link {
  id        Int      @id @default(autoincrement())
  url       String
  createdAt DateTime @default(now())
}
```

- `id`: the stable unique handle a row needs so "delete this one link" can name
  a specific link. Auto-incrementing integer.
- `url`: the link itself. Required (no `?`), so the database guards that every
  link has a url.
- `createdAt`: the saved-at time, stamped automatically, so the list can be
  ordered newest first.

**Additive versus breaking change.** Adding a field a new milestone needs
(like `title` later) is cheap and safe: old rows simply have no title yet,
which is the truth, not a broken state. Reshaping a field that already holds
real data is the expensive kind, because it forces a migration and a decision
about existing rows. "Settle the model first" means getting the current shape
right so you never pay the expensive cost.

### The stack, as a stack

Each tool sits on the one below it.

- **JavaScript**: the base language. Runs in browsers natively.
- **TypeScript**: JavaScript plus labels on data, checked before the code runs.
  Catches type mistakes as you type instead of at runtime. It is the guardrail
  against AI-generated code that misuses the data model.
- **Node.js**: lets JavaScript run outside the browser, on the server.
- **React**: builds the interface from reusable components, where the screen is
  a function of the data.
- **Next.js**: a full-stack framework that bundles React (frontend), route
  handlers (backend), routing, and build tooling into one TypeScript project.

### Layout wraps page

```mermaid
flowchart TD
    L["layout.tsx: the frame (every page)"] -->|"drops page into {children}"| P["page.tsx: this page's content"]
```

One layout (the frame) wraps many pages (the content), one at a time. Shared
structure lives in the layout so it is written once. The two files are not
wired by any line of code between them: Next.js connects them by their names
and shared folder (a file named `layout`, a file named `page`, in the same
folder), and `{children}` is the slot in the layout where the current page is
dropped. The principle underneath: **say a thing once**, so a change touches
one place and cannot fall out of sync.

### ORM and Prisma

An ORM (Object-Relational Mapper) lets you read and write the database using
typed code instead of raw SQL, by generating that code from a description of
your tables. Prisma is one, built for TypeScript.

- Without it, you write SQL as text strings in your code, and a typo is
  invisible until it runs and fails, possibly in front of a user.
- With it, you call typed methods (`prisma.link.create`, `.findMany`,
  `.delete`) and Prisma writes the SQL and returns typed objects.

Prisma makes queries easy to write, which is exactly why you interrogate them:
easy to write is not the same as should exist.

### Migrations

A migration is a recorded, ordered change to the database's structure. Running
`prisma migrate dev` compares the schema (what you want) against the database
(what exists), generates the SQL to close the gap, saves it as a timestamped
file, and runs it against the database.

Two reasons migrations exist, and why you never change the database by hand:

1. **Prisma's memory.** The `migrations` folder (and a `_prisma_migrations`
   table in the database) records what has already been applied. This is how
   Prisma knows the current state next time. Skip it and hand-create a table,
   and Prisma later thinks the database is empty, collides with your table, and
   can no longer safely manage the schema.
2. **A replayable record.** Migration files are committed to git and are the
   recipe for building the exact structure anywhere, including the separate
   production database at deploy time.

### Route handlers

A route handler is a server-side function tied to a specific address and
request type. In the App Router:

- **Folder path is the web address.** A `route.ts` file in `app/api/links`
  answers requests to `/api/links`.
- **Function name is the request type.** `export async function POST` handles
  POST, `GET` handles GET, `DELETE` handles DELETE. One file can hold several,
  side by side.
- **POST versus GET versus DELETE.** A GET is "just show me something" and
  changes nothing. A POST is "here is data, create something." A DELETE is
  "remove this." Saving sends data and creates a row, so it is a POST. Using
  GET to save would be wrong, because GETs can be cached or repeated freely.
- **Status codes.** A short number telling the caller what happened: `200` is
  "ok", `201` is "created" (the honest code for a successful insert). A delete
  returns `200`, not `201`, because nothing was created.

### Dynamic routes: an address with a variable slot

Save and list live at a fixed address, `/api/links`. Delete needs to name one
specific link, `/api/links/5`, and you cannot make a fixed file for every
possible id. A dynamic route solves this: one route with a variable slot in its
address.

You create a folder whose name is in square brackets: `[id]`. The brackets tell
Next.js "this part of the address is a slot, not a fixed word; capture whatever
value appears here and call it `id`." So `app/api/links/[id]/route.ts` answers
`/api/links/1`, `/api/links/2`, `/api/links/anything`, and inside the handler
you read which value was used. Definition to keep: a dynamic segment is a folder
named in square brackets that matches any value in that position of the URL and
passes it to the handler as a named parameter.

The delete handler, `app/api/links/[id]/route.ts`:

```typescript
import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

export async function DELETE(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;

  const link = await prisma.link.delete({
    where: { id: Number(id) },
  });

  return NextResponse.json(link);
}
```

Two parts worth holding:

- **`{ params }` is how the captured id reaches the handler.** In current
  Next.js it arrives as a Promise, which is why the type is
  `Promise<{ id: string }>` and the next line does `await params`.
- **`Number(id)` matters.** Everything in a URL is text, so `id` is the string
  `"5"`. But the `Link` model's `id` is an `Int`. `Number(id)` converts the
  text to the number so it matches the column's type. Hand Prisma a string where
  it expects a number and the query fails. This is the type-alignment idea in
  action.

And `where: { id: ... }` is the id doing exactly the job it was created for back
in the data model: naming one specific row so the operation targets it and
nothing else.

The delete button, added to each `<li>` in `app/page.tsx`, plus its handler:

```typescript
async function handleDelete(id: number) {
  await fetch(`/api/links/${id}`, {
    method: "DELETE",
  });
  fetchLinks();
}
```

```tsx
<li key={link.id} className="flex justify-between items-center border rounded px-3 py-2">
  <span>{link.url}</span>
  <button onClick={() => handleDelete(link.id)} className="text-red-600">
    Delete
  </button>
</li>
```

The key line is `onClick={() => handleDelete(link.id)}`. Each `<li>` is drawn
from one `link`, so `link.id` here is that link's own id. Clicking its button
calls `handleDelete` with that specific id, which builds the address
`/api/links/5` and sends the DELETE. Then `fetchLinks()` refetches, the same
pattern as save, so the list redraws without the removed link. This is why each
link object had to carry its id: it is what the button hands to the request.

### The single shared Prisma Client

`lib/prisma.ts` creates one Client and shares it, for two reasons. First, say
it once: every file that needs the database imports the same instance. Second,
and the one that would bite: the dev server reloads your code every time you
save a file, and a bare `new PrismaClient()` in a normal file would build a
fresh Client on every reload, each opening its own connections to Neon, until
Neon refuses new ones. The file caches the Client on `globalThis`, which
survives reloads, so one Client is reused. The pattern to keep: create the
expensive thing once, cache it where reloads cannot destroy it, reuse it.

### Client versus server components, and `"use client"`

In the App Router, page code runs on the server by default. A page that must
react to typing and clicking has to run in the browser, so it is marked a
client component with `"use client"` at the very top of the file. That single
line is what ships `page.tsx` to the browser to run, which is what puts it on
the far side of the network from `route.ts`. Same folder, different runtime,
because you told it so.

### React state

State is a remembered value that can change and, when it changes, makes the
screen redraw. You never edit the screen directly; you change the state and
React redraws to match. This is "the screen is a function of the data" made
concrete.

- `useState`: creates a piece of state and gives you the current value plus a
  function to change it. Cairn holds `url` (what is typed) and `links` (the
  list to show).
- `useEffect` with an empty `[]`: runs code once when the page first loads.
  Cairn uses it to fetch the list on arrival.
- **Refetch**: after saving, re-ask the server for the fresh list and update
  state, so the screen shows the new link.

### Secrets and `.env`

An environment variable is a value loaded when the app runs, from outside the
code. The database connection string lives in `.env`, which is gitignored, for
two reasons: secrets stay out of the code and are never committed, and the same
code can point at a development database locally and a production database when
deployed, just by swapping the value. A committed database password on a public
repo is found by bots within minutes.

### Build back to front

The feature was built database first, then Client, then handler, then form.
The reason is **provability**: each layer can be tested only once the layer
beneath it exists and works. You could prove the table existed before any
handler existed, and prove the handler inserted a row before any form existed.
Building top-down, the first testable moment is the very end, when a failure
could be in any of four places at once.

### The scale lesson: unbounded reads

`findMany` with no limit is a trap. At scale (say ten million rows):

- **Database**: it ships every row; there is no hidden "he meant the recent
  ones."
- **Server**: the whole result must sit in memory at once, which can exhaust it
  and crash the server for every user, not just the one who asked.
- **Browser**: it receives more than it can draw, and hangs.

The danger is that it works perfectly today with a few rows and degrades
silently as the table grows, so it passes every test and fails in production
months later. The stopgap is a cap (`take: 100`). The real answer is
pagination, deferred until a milestone forces it.

---

## 8. Deployment: the one lesson, in five costumes

Deploying taught the single hardest truth of shipping software:

> "Works on my machine" and "works in production" are different claims, and the
> gap between them is where the real problems live.

The root cause every time: the development machine (a Windows laptop) and the
production machine (Vercel's Linux servers) are different, and things built for
one do not automatically arrive on the other. The same idea appeared five
times:

1. **The secret did not travel.** `.env` is gitignored, so `DATABASE_URL` was
   not in the repo Vercel pulled. Fix: set it by hand in Vercel's environment
   settings.
2. **The generated Client did not travel.** The Prisma Client is generated code
   and is gitignored. Fix: a `postinstall: "prisma generate"` script so Vercel
   rebuilds it on every deploy.
3. **The Query Engine was built for the wrong OS.** Prisma's default engine is a
   compiled binary for one operating system. Fix attempt: `binaryTargets` to
   build the Linux engine too.
4. **The engine binary would not bundle.** Next.js traces files by imports, but
   the engine is a binary loaded at runtime, so the tracer left it out of the
   deployed function. Fix attempt: `outputFileTracingIncludes`.
5. **The final, clean fix.** Rather than keep coaxing the binary into place,
   switch to the driver-adapter approach: `engineType = "client"` in the
   schema plus `@prisma/adapter-pg` and `pg`, so Prisma uses a WASM engine and
   the standard Postgres driver, with no platform-specific binary to bundle.
   This removes the whole class of "engine not found" errors rather than
   patching it.

The transferable skill from this fight: **read the actual error, and check its
timestamp against the deployment that produced it.** A log line is worthless
until you know it came from the code you think it did. Each fix changed the
error, and a changed error means progress.

### The final Prisma setup for Vercel

`prisma/schema.prisma` generator block:

```prisma
generator client {
  provider   = "prisma-client"
  output     = "../app/generated/prisma"
  engineType = "client"
}
```

`lib/prisma.ts`:

```typescript
import { PrismaClient } from "@/app/generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const connectionString = process.env.DATABASE_URL;
if (!connectionString) {
  throw new Error("DATABASE_URL is not set");
}

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

const adapter = new PrismaPg({ connectionString });

export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

---

## 9. Problems met (the loop's record)

The pile of real problems the build surfaced, which is the record of what was
learned.

- **Unbounded `findMany` does not scale.** Capped at `take: 100`. The open
  question, parked for a later milestone: when does pagination become
  necessary, and what are the approaches (offset versus cursor) and their
  trade-offs?
- **Prisma engine not found on Vercel.** A known rough edge of the newer Prisma
  generator plus a custom output folder plus Next.js bundling. Resolved by
  switching to the driver-adapter (WASM) approach.
- **SSL mode warning from Postgres.** A non-breaking warning that the
  `sslmode` in the connection string is a loose setting. Parked; tighten later.

---

## 10. Principles to carry forward

- The data model is the foundation every layer is built on. Decide it first.
- Same machine means import; different machines mean a request over the network.
- The screen is a picture of state, not the database. Update state or the screen
  goes stale.
- Build back to front so each layer is provable before the one above depends on
  it.
- The schema is the source of truth; the Client and the table are rebuilt from
  it. Never edit an output by hand.
- A request is method plus address, sometimes a body. A collection and one of
  its members have different addresses (`/api/links` versus `/api/links/5`), and
  a variable slot in an address is a dynamic route.
- Things not committed to the repo do not travel to production. Set them up on
  the production side deliberately.
- When production breaks, read the actual error and confirm which deployment
  produced it. A changed error is progress.
- Reach for the simplest thing that works; adopt complexity only when a real
  problem forces it.
