**Level 1, Junior Builder. Merged to `main` and verified on production, September 2026.**

Companion pages: [Reference: How the web talks](Reference-How-the-web-talks) and [Reference: Authentication](Reference-Authentication).

**The lesson in one line:** before trying to make a slow thing faster, ask what the user actually needs to wait for. Here the fix was not a faster fetch, it was moving the fetch to after the answer.

---

## 1. The problem: saving was hostage to someone else's website

When the user clicked save, the server did two jobs before answering: it downloaded the saved website's page to read its title, then wrote the row. The user waited for both. So the speed of saving in Cairn was set by the slowest website ever saved, a website Cairn does not control.

This was a deliberate Milestone 2 choice: keep the fetch inside the save, feel the cost first, fix it later.

### Measured on the laptop, before the fix

| Saved URL | Save (POST) | List (GET) | Difference = time spent on the website |
|---|---|---|---|
| example.com | 1.44 s | 0.37 s | about 1.1 s |
| en.wikipedia.org/wiki/Cairn | 1.96 s | 0.46 s | about 1.5 s |
| httpbin.org/delay/8 | 6.3 s | 0.36 s | about 5.9 s |

`httpbin.org/delay/8` is a test address that waits 8 seconds before answering, a stand-in for a slow website. The save took 6.3 s instead of 8 because the Milestone 2 code gave up after 5 seconds (`AbortSignal.timeout(5000)`) and saved the link with no title.

---

## 2. How the time was located

### The method, reusable anywhere

Measure the whole. Measure a baseline that lacks the suspect step. Subtract. That gives a hypothesis. Then confirm it in the code, because numbers suggest and code proves.

Here: the GET does no outside work, so it is the baseline. The POST minus the GET is roughly the time spent waiting for the website, and it grew with the website, not with Cairn.

### The four players (corrections to my first mental model)

- **The server is not the database.** Locally, the server is the Next.js program running in the terminal (`npm run dev`) on the laptop. Neon is a separate computer, in `us-east-1` (Virginia), reached over the internet.
- **The server fetches the title, not the browser.** The browser only sends the URL. The browser could not do it anyway: the same-origin policy forbids it from reading another website's page.
- **The list is fast because it skips the website, not the database.** The GET still goes to Neon, to check the session and read the links. That round trip is its 0.4 s.

### One save, before the fix

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js server (laptop)
    participant D as Neon database (remote)
    participant W as Saved website (example.com)
    Note over B,W: SAVE: POST /api/links, about 1.4 s total
    B->>S: POST /api/links with the URL
    Note over B: waiting the whole time
    S->>D: Who is this? (session check)
    D-->>S: Yassine
    S->>W: GET the page
    Note over S,W: about 1.0 s, set by the website
    W-->>S: HTML page
    S->>S: Pull the title out of the HTML (a few ms)
    S->>D: INSERT the link with its title
    D-->>S: Row saved
    Note over S,D: both database trips together, about 0.4 s
    S-->>B: 201 Created
```

---

## 3. The principle: make the user wait only for what the answer depends on

**Latency** is the time a person waits between asking and getting an answer. The **critical path** is the set of steps the answer must wait for. Work moved off the critical path and done after the answer is sent is **background work**; whatever runs it is the **worker**.

Restaurant version: the waiter writes your order down, then walks to the market for ingredients, and only then says "order received". You pay for the whole walk, although "order received" never needed the ingredients. Code does this by default, because it runs lines in the order they are written.

### Why "make the fetch faster" was the wrong target

A fetch has two parts: waiting for the website to start answering, and downloading what it sends. My first idea was to download only the title (read the page as it arrives and stop at `</title>`). It is valid, but it only shortens the download. The httpbin case was 5 seconds of pure waiting and zero bytes, and no code on my side can make someone else's server answer sooner. Parked as a possible later improvement.

### The split

Test for each step: does the answer to the user depend on it?

| Before the 201 (the answer depends on it) | After the 201 (nobody waits for it) |
|---|---|
| Receive the URL | Fetch the page |
| Check the session: a row needs an owner | Pull out the title |
| Validate the URL: a bad one must be refused | Update the row with title and status |
| Insert the row, title empty | |
| Send 201 | |

The cost of the split, accepted: one extra database write (insert, then update), a short moment where the link is shown without its title, and the question of what guarantees the later work happens.

---

## 4. The design decisions

### Explicit state: a `titleStatus` column

Before, `title` was `null` both when the fetch had not happened yet and when it had failed. A page cannot show "loading" for one and "unavailable" for the other if the data cannot tell them apart. So the stage is now stored explicitly, in an enum column (a column that only accepts a fixed list of words):

| Value | Meaning | Page shows | Written by |
|---|---|---|---|
| `PENDING` | Saved, fetch not finished | Title loading... | The database, as the default on insert |
| `DONE` | A real title was found | The title | The background work |
| `FAILED` | Fetch failed, or the page had no title | Title unavailable | The background work |

Each value exists because a real outcome needs a name. Without `FAILED`, a failed fetch would stay `PENDING` forever and show "loading" for a promise Cairn can never keep.

Rejected: a `titleFetchedAt` timestamp (same states, but you reason through a combination of fields); guessing from age ("no title and under 10 s old means loading"), which lies whenever the fetch is slower than the guess.

This refines a Milestone 2 decision: `null` title now only means "no title", and `titleStatus` says why.

### Polling: the page asks again until the title arrives

On the web the browser asks and the server answers; the server cannot start a conversation. So the page asks again: every **2 seconds** while any link is `PENDING`, and stops by itself as soon as none is. This is **polling**.

A **30 second ceiling** stops the asking even if something stays `PENDING`. It is a seatbelt, never used in a normal save: it only matters if the background work dies, where without it an open tab would ask every 2 seconds forever. Each new save gets a fresh 30 seconds.

Rejected: push (WebSockets, server-sent events), where the server keeps a connection open and sends the update. Instant, but needs long-lived connections Vercel does not host simply, and buys nothing for one person saving a few links a day.

### Who runs the background work: `after()`

Three families of "later":

1. **The server function keeps going after answering** (Next.js `after()`). Simple, no new machinery. No retry: if it dies, the work is lost silently.
2. **The browser sends a second request** after the 201. Simple, but the work depends on the user keeping the tab open.
3. **A queue**: a durable list of jobs, taken by a worker, retried on failure. The only real guarantee, at the cost of a new service, account and secret.

How to choose, in order: what does it cost if the work is lost; does it depend on the user staying; how much machinery does the guarantee need. For Cairn a lost title costs little (the link is saved), family 2 fails the second test, and family 3 buys a guarantee Cairn does not need. **Chosen: `after()`.** Requires Next.js 15.1 or newer; Cairn runs 16.3.4. On Vercel Hobby with fluid compute, functions may run up to 300 s, so the background work has room.

### Fetch timeout raised from 5 s to 20 s

The 5 s limit existed because the user sat waiting. Now nobody waits, so the fetch can wait longer. The new limit is set by the polling ceiling: the title must land before the page stops asking. 20 s leaves about 10 s of margin inside the 30 s ceiling. The two numbers are linked across two files, and each file has a comment pointing to the other.

### One save, after the fix

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js server
    participant D as Neon database
    participant W as Saved website
    Note over B,W: 1. SAVE: the user waits only for this part
    B->>S: POST /api/links with the URL
    S->>D: Session check
    D-->>S: Yassine
    S->>S: Validate the URL
    S->>D: INSERT link, title empty, titleStatus PENDING
    D-->>S: Row saved
    S-->>B: 201 Created
    Note over B,W: 2. From here, two things run at the same time
    Note over S,W: Background work, inside after()
    S->>W: GET the page, gives up after 20 s
    B->>S: GET /api/links (reload the list)
    S->>D: Session check, read my links
    D-->>S: Link is PENDING
    S-->>B: List. Page shows Title loading...
    Note over B: Something is PENDING, ask again in 2 s
    W-->>S: HTML page
    S->>S: Pull out the title
    S->>D: UPDATE title, titleStatus DONE
    Note over B,W: 3. The next poll finds the change
    B->>S: GET /api/links (2 s later)
    S->>D: Session check, read my links
    D-->>S: Link is DONE, with its title
    S-->>B: List. Page shows the title
    Note over B: Nothing PENDING, polling stops
```

For a failed fetch only the update differs: it writes `FAILED`, and the next poll shows "Title unavailable".

---

## 5. What was built: three changes

1. **Schema and migration.** `enum TitleStatus { PENDING DONE FAILED }` and `titleStatus TitleStatus @default(PENDING)` on `Link`. The migration adds the column, then backfills existing rows inside the same file: `DONE` where a title exists, `FAILED` where it is null. Without the backfill, every old link would have shown "Title loading..." forever. Production received it automatically at merge, through `prisma migrate deploy` in the build command.
2. **`app/api/links/route.ts`.** `POST` inserts the row with no title, calls `after(() => fetchAndStoreTitle(link.id, url))`, and returns 201. `fetchAndStoreTitle` is the old fetch code moved, ending with an update that writes `DONE` only if a non-empty title was found (an empty `<title></title>` now counts as `FAILED`).
3. **`app/page.tsx`.** The `Link` type gains `titleStatus`; the list shows one of three labels; a polling effect re-arms a 2 s timer while anything is `PENDING`, stops at 30 s, and every new save resets the 30 s.

---

## 6. Problems hit, and what each taught

**Migration error P3006, "column titleStatus does not exist".** The field had been written `TitleStatus` (capital T), so the column was created with that name, while the backfill wrote to `titleStatus`. In Postgres, a name in double quotes must match exactly, capitals included. Convention to keep: types and models start with a capital (`TitleStatus`, `Link`), fields start lowercase (`titleStatus`, `links`). The error happened in Prisma's **shadow database**, a temporary empty copy where it rehearses every migration before touching the real one, so the dev database was never changed.

**The save took about 1 s, not the predicted 0.4 s.** Both POSTs cost the same, so the website was no longer the cause. Likely cause: distance multiplied by round trips. The laptop in Genova talks to Neon in Virginia at roughly 0.1 s per trip, and a write needs more trips than a read (session check, then an insert wrapped in a small transaction). On Vercel, the server sits next to the database, so each trip costs milliseconds.

**A bug avoided: overlapping polling rounds.** If a new save did not reset the 30 s clock, a link stuck `PENDING` from earlier would exhaust the ceiling, and a later link would stay "Title loading..." until reload even though its title had arrived. Every single-save test would pass. Pattern: a rule correct for one round breaks when rounds overlap.

**A flaw fixed before merge: deleting a link while its title is loading.** The background work later updated a row that no longer existed. The user noticed nothing, but `update` raises an error on a missing row, so the server logged one each time. Fixed with `updateMany`, which reports "zero rows affected" instead. Same pattern as `deleteMany` in Milestone 3.

---

## 7. Results

| Saved URL | Save before | Save after |
|---|---|---|
| example.com | 1.44 s | 1.06 s |
| httpbin.org/delay/8 | 6.3 s | 0.99 s |

Laptop measurements. The website still takes 8 seconds; the user no longer feels it. Verified working on production: "Title loading...", then the title or "Title unavailable".

---

## 8. Deliberately left undone

- **No guarantee for the background work.** If the server function is killed mid-fetch, the row stays `PENDING` forever and nothing notices. Accepted for Cairn's scale. The upgrade is a queue with retries, which belongs to the Level 2 milestone on retries and workers.
- **Download only the title.** Parked; it shortens only the download part of a fetch.
- **Production save time not recorded.** The distance hypothesis is untested with a number.
- **Interrogation checklist.** Skipped by choice for this milestone.
