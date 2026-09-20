Two companion pages hold the reference material this milestone generated:

- [Reference: How the web talks](Reference-How-the-web-talks) for requests, endpoints, status codes and cookies.
- [Reference: Authentication](Reference-Authentication) for credentials, sessions, OAuth and secrets.

This page is the record of the milestone itself: what changed, what was decided, what broke, and what was left undone on purpose.

---

## 1. What Cairn was, and what it became

Before this milestone, Cairn was a public noticeboard. Anyone who opened the deployed URL saw every link ever saved, by anyone, and could delete any of them. There were no accounts. There was no concept of an owner.

Three ideas had to be added, and they are separate ideas that are routinely confused:

**Authentication** answers "who are you?" A visitor proves they are a particular person. Before authentication the server sees an anonymous request; after it, the server can put a name on it.

**Authorization** answers "are you allowed to do this?" It is asked *after* identity is established. A signed-in user is authenticated. Whether that user may delete link 47 is authorization.

**Per-user isolation** is the data consequence of both. Every link belongs to someone, and every query the app runs is narrowed to the person asking. Not "fetch everything and hide what is not yours in the interface", but "never fetch anyone else's rows at all".

The hotel analogy holds for the first two: the front desk checking your passport is authentication, your keycard opening room 312 but not 313 is authorization. Where it stops being true: in a hotel the door itself enforces the rule. On the web there is no door. The server must re-check the rule on every single request, because sending a request for room 313 costs an attacker nothing.

---

## 2. The destination, and how each point was verified

The milestone was defined up front by four properties. None of them counts as met because the code looks right; each was tested.

| # | Property | How it was verified | Result |
|---|---|---|---|
| 1 | An unauthenticated visitor cannot see the list, save, or delete | Incognito window, no session: `POST /api/links` returned `401`, `GET /api/links` returned `401`, page showed "Not signed in" | Met |
| 2 | Two accounts see two different lists | Signed into a second GitHub account in incognito, saved a link from each, confirmed two `User` rows and correctly tagged `Link` rows | Met |
| 3 | A signed-in user cannot reach another user's link via a direct API call | Temporary attack button sending `DELETE /api/links/<other user's id>` from user B's browser. Before the fix: `200`, row destroyed. After: `404`, row intact | Met |
| 4 | Merged to `main`, deployed, documented | Merged, sign-in and save tested on the live Vercel site against the production database | Met |

Point 3 is the one that matters most and the one that is easiest to fake. The delete button in the interface only ever sends ids from your own list, so the interface alone can never produce the attacking request. It had to be sent deliberately, from code, as an attacker would.

---

## 3. The decisions, and where each could have gone another way

### 3.1 Auth.js with GitHub sign-in, not hand-rolled passwords

**Chosen:** Auth.js v5 (`next-auth@beta`), one provider, GitHub. Cairn stores no passwords.

**Why:** the three ideas in this milestone are not equally solved problems. Authentication is thoroughly handled by existing libraries and genuinely dangerous to build yourself: password hashing, reset flows, breach response. Authorization and isolation are where your own code decides whether the app is safe, and no library saves you there. Time goes to the part where the dangerous bugs are yours.

**Counterpoint:** a library hides mechanics, and hidden mechanics cannot be interrogated. This was answered by reading the artifacts rather than trusting the abstraction: the `Session` row in the database, the cookie in the browser, and the request path from one to the other were all inspected directly.

**Alternative rejected:** email and password built from scratch. It teaches password authentication specifically, which was already covered by a previous micro-project, and it permanently adds password storage to the list of things that must be kept correct.

### 3.2 Database sessions, not JWT

**Chosen:** `session: { strategy: "database" }`. A session is a row in a `Session` table; the cookie holds only an identifier pointing at it.

**Why:** revocation. Deleting the row makes the cookie worthless immediately. With a JWT session, the session data lives inside the cookie itself and the server keeps no record, so signing out can only ask the browser to discard its copy. Anyone who had already copied that cookie keeps access until it expires, and nothing can be done about it.

**Cost, stated honestly:** one database lookup on every request. Slower than JWT. Paid deliberately.

**Verified:** signing out was observed deleting exactly one `Session` row, leaving other sessions of the same user untouched.

### 3.3 No registration control

**Chosen:** anyone with a GitHub account can sign in.

**Why:** proving point 2 of the destination requires at least two users. Restricting Cairn to one account would leave the isolation code never exercised by a real second account.

**Cost:** the deployed app has an open front door. A stranger who finds the URL can create an account and store rows in the database. Judged acceptable for a personal project; it is a deliberate choice, not a default.

**Where it could go another way:** roughly ten lines in the Auth.js config restricting sign-in to an allowlist of GitHub account ids. Deferred, not forgotten.

### 3.4 `userId` required, not optional

**Chosen:** `userId String` on `Link`, with no `?`.

**Why:** there is no such thing as an ownerless link in Cairn. Making the column optional would mean every query forever has to handle a link belonging to nobody, and a bug could silently create orphan rows that no user can see or delete. The database refusing to store that state is worth more than the convenience of an easier migration.

**What it cost:** exactly the migration failure described in section 5.2. That failure is the design working.

### 3.5 Scoped delete, and 404 instead of 403

**Chosen:**

```ts
const result = await prisma.link.deleteMany({
  where: { id: Number(id), userId: session.user.id },
});
if (result.count === 0) {
  return NextResponse.json({ error: "Not found" }, { status: 404 });
}
```

**Why `deleteMany` rather than `delete`:** `delete` throws when nothing matches; `deleteMany` reports how many rows it removed. Zero means either the link does not exist or it is not yours, and both are handled identically.

**Why the ownership condition is inside the delete:** the alternative is fetch the row, compare `link.userId` to the session user, then delete. That is three steps with a gap between the check and the action. Putting both conditions in one statement means the database evaluates them together and there is no window in between.

**Why 404 and not 403:** `403 Forbidden` is the honest answer, and it tells the requester "this link exists and belongs to someone else", which confirms the existence of data they cannot see. `404 Not Found` tells them nothing. For a personal link saver that leak is trivial; the habit of not confirming existence is worth building anyway.

**Known limitation:** when `count` is zero, the code cannot distinguish "already deleted" from "someone is probing other users' ids". Detecting the second would need logging, which is Milestone 5 territory.

---

## 4. The data model

### 4.1 The shape

```mermaid
erDiagram
    User ||--o{ Account : "signs in through"
    User ||--o{ Session : "currently has"
    User ||--o{ Link : "owns"

    User {
        string id PK
        string name
        string email UK
        datetime emailVerified
        string image
    }

    Account {
        string id PK
        string userId FK
        string provider
        string providerAccountId
        string type
        string access_token
        string refresh_token
        int expires_at
        string scope
        string token_type
        string id_token
        string session_state
    }

    Session {
        string id PK
        string sessionToken UK
        string userId FK
        datetime expires
    }

    Link {
        int id PK
        string url
        string title
        datetime createdAt
        string userId FK
    }

    VerificationToken {
        string identifier
        string token
        datetime expires
    }
```

Read the crow's foot notation as: one `User` to zero-or-many of each of `Account`, `Session` and `Link`. `VerificationToken` stands alone and connects to nothing, for reasons in 4.5.

There is no hierarchy beyond that. `User` is the root; everything else hangs off it. That single fact is what makes isolation possible: every row that matters can be traced to exactly one owner in one hop.

### 4.2 `User`: the person

One row per human, created automatically on first sign-in.

| Field | Why it exists |
|---|---|
| `id` | The identifier everything else points at. A `cuid`, a collision-resistant random string, rather than a sequential number. Sequential ids leak information: user 7 tells you there are at least seven users and lets an attacker guess neighbouring ids |
| `name` | Display name from GitHub. Nullable, because a provider may not supply one |
| `email` | Nullable and unique. Unique so that one person signing in through two providers with the same email is recognised as one user rather than two |
| `emailVerified` | A timestamp, not a boolean. Auth.js sets it during email-link sign-in. Unused here |
| `image` | Avatar URL from the provider. Not used in the interface yet |

**Note what is absent: there is no password column.** That is the point of the OAuth choice made visible in the schema.

### 4.3 `Account`: a way of signing in

This is the table that surprises people, and it is where the identity from GitHub actually lives.

| Field | Why it exists |
|---|---|
| `provider` | Which service vouched. Holds the literal text `github` |
| `providerAccountId` | **The recognition key.** GitHub's own numeric id for that account, assigned at creation and never changed, even if the user renames themselves or changes their email. This is what makes the second visit recognisable without a password |
| `type` | The kind of provider, here `oauth`. Auth.js supports several kinds and branches on this |
| `access_token` | The token that would let Cairn call GitHub's API as that user. Stored, unused |
| `refresh_token`, `expires_at` | For obtaining a new access token when the current one expires. Unused |
| `scope` | What permissions the user granted. Cairn asks only for identity |
| `token_type`, `id_token`, `session_state` | Protocol fields Auth.js populates for providers that use them |
| `userId` | Foreign key to `User` |

**Why `Account` is separate from `User`:** one person can have several ways in. Sign in with GitHub today, add Google next year, and you get one `User` row with two `Account` rows. If the GitHub id lived directly on `User`, adding a second provider would mean changing the shape of the user table. Providers are rows, and rows are cheap to add.

The unique constraint on `(provider, providerAccountId)` is what prevents the same GitHub account from being linked twice.

### 4.4 `Session`: one active sign-in

| Field | Why it exists |
|---|---|
| `sessionToken` | The random value that also goes into the browser cookie. Unique, because it is how a request is resolved to a session |
| `userId` | Who this session belongs to. The whole point: this is how a cookie becomes a user |
| `expires` | When the session stops being valid regardless of anything else. Defaults to thirty days |

**Why `Session` is separate from `User`:** `User` is permanent and says who someone is. `Session` is temporary and says they are currently signed in, in this browser, until this date. One user can hold several sessions at once, one per browser or device. Signing out deletes one row and leaves the others alone.

**Observed directly:** with three sessions in the table, signing out of one deleted exactly that row. The other two survived because a sign-out can only destroy the session whose cookie it holds. Sessions abandoned by closing a browser stay until their `expires` date, because closing a browser tells the server nothing. A real system runs a periodic job deleting expired rows; Cairn does not need one yet.

### 4.5 `VerificationToken`: dead weight, kept on purpose

Used for email sign-in links, the "we sent you a magic link" flow. Cairn does not use it. It exists because the Prisma adapter's TypeScript types expect the table to be present. Documented here so that a future reader does not assume it is load-bearing.

### 4.6 `Link`: the change to Cairn's own table

Two lines added:

```prisma
  userId String
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
```

`@relation` declares a **foreign key**: Postgres itself now refuses to store a link whose `userId` does not match a real `User` row. Not application code checking, the database refusing.

`onDelete: Cascade` answers "what happens to a user's links when the user is deleted?" They go too. The alternative, refusing to delete a user while links remain, would make removing an account impossible without manual cleanup.

**One inconsistency worth noting:** `Link.id` is an `Int` with autoincrement, inherited from Milestone 1, while every auth table uses a `cuid` string. That mismatch caused a real bug (section 6.6) and means link ids are guessable and leak how many links exist. Not changed here because migrating a primary key is a large operation; recorded as known debt.

---

## 5. Two databases, and how a schema change reaches production

This section is long on purpose. Until this milestone, every migration and every test save went against the live database.

### 5.1 The setup

**The problem.** One database, and it was the real one. Every migration was a rehearsal performed on opening night. It worked only because the changes were small and the audience was one person.

**The mechanism.** Neon can create a **branch** of a database, and the word is borrowed from git deliberately. A branch is a copy taken at a point in time, with its own connection string, and writes to it do not touch the parent. It is not a slow full copy: Neon shares the underlying storage and only stores what changes, which is why it takes seconds.

**What was built:**

| | Development | Production |
|---|---|---|
| Runs on | The laptop | Vercel |
| Database | Neon `dev` branch | Neon original branch |
| Configured by | `DATABASE_URL` in `.env`, gitignored | `DATABASE_URL` in Vercel, scoped to Production |
| Preview deploys | Point at `dev`, so a pull request never touches production data | |

The only thing separating the two is which value one environment variable holds. Worth sitting with how thin that is.

**Where the git analogy stops.** A git branch holds code and merging brings it back. A Neon branch holds data and is almost never merged back. The dev branch drifts from production the moment a test link is saved, and that is expected. What travels from dev to production is not data. It is the schema change, carried in a migration file in the repository.

**A detail that caused real confusion:** a new Neon branch is not empty. It is a snapshot of the parent, so the six test links from Milestones 1 and 2 were present in the fresh `dev` branch. That surfaced immediately in the migration failure below.

### 5.2 How migrations travel

**What a migration physically is.** A folder under `prisma/migrations` with a timestamped name, containing `migration.sql`: plain SQL text describing a change, written once and committed to git alongside the code.

**How a database knows what it has run.** Prisma keeps a table called `_prisma_migrations` in every database it manages, listing which migration files that database has applied. This is a **ledger**, not a description of the schema.

**The comparison, stated precisely.** `prisma migrate deploy` does two reads and one comparison:

1. Read the migration folders present in the code it was handed.
2. Read the `_prisma_migrations` ledger in the target database.
3. Run anything in the first list and not the second, oldest first, recording each as it goes.

**Nothing ever inspects the schema.** This is the part that is easy to get wrong, and the consequence has teeth. If a column is added to production by hand through the Neon console, no migration file exists for it. A later migration that adds the same column will still run, because the ledger has no row for it, and Postgres will refuse because the column already exists. The migration fails, the build stops, and the deploy dies.

**The rule that falls out: every schema change goes through `schema.prisma` and a generated migration file. Never by hand, in any database, including dev.** One console edit and the ledger becomes fiction.

**Two commands, two places.**

| Command | Who runs it | Against | What it does |
|---|---|---|---|
| `npx prisma migrate dev` | You, on the laptop | `dev` | Compares schema to database, writes a new migration file, applies it. May reset the database if things do not line up, which is exactly why it must never see production |
| `prisma migrate deploy` | Vercel, during the build | Production | Applies migration files not yet in the ledger. Never resets anything |

Nobody types the second. It runs because of one line in `package.json`:

```json
"build": "prisma migrate deploy && next build",
```

`&&` means run the second command only if the first succeeded. If a migration fails, the build stops and the broken deploy never goes live. The ordering matters: production's shape is updated a moment *before* the new code starts serving. Reversed, there would be a window where the running code asks for a column that does not exist and every request fails.

**The full sequence, four steps:**

1. `npx prisma migrate dev` locally: writes the migration file, applies it to `dev`, records it in dev's ledger.
2. `git push` of the branch: Preview deploy, migration already in dev's ledger, nothing happens.
3. Merge to `main`: Production deploy, `migrate deploy` finds the file missing from production's ledger, runs it, records it.
4. The new code starts serving against a database that now matches it.

### 5.3 The migration that was refused

Making `userId` required on a table that already held six rows produced this:

```
Step 0 Added the required column `userId` to the `Link` table without a
default value. There are 6 rows in this table, it is not possible to
execute this step.
```

**The principle: a schema change on a populated table must answer what happens to the rows already in it.** Adding a required column means every existing row needs a value. Prisma cannot invent one. There are only three possible answers, ever:

1. Give the column a default, so existing rows take it.
2. Put real values into the existing rows as part of the migration.
3. Delete the existing rows.

Notice what Prisma did *not* do: it did not guess, and it did not silently drop data. It refused and handed the decision back.

**Why the fix had to live inside the migration file.** The tempting shortcut is to delete the six rows in the Neon console and re-run. That would produce a migration that only adds the column, and *that same file* is what `prisma migrate deploy` later runs against production, which also has rows, where it would fail and kill the deploy.

**The rule: the migration is the unit that travels, so it must be self-sufficient on every database it lands on.** The data fix belongs in the SQL, not in a console.

**What was done.** Option 1 was out: there is no sensible default owner. Option 2 would mean inventing a placeholder user to own six throwaway links, leaving a fake row to remember to delete. Option 3 was chosen *because the data was genuinely disposable*, not because it was easier. With real user data this would have been the wrong answer and a three-step migration would have been required: add the column as optional, backfill it, then make it required.

```
npx prisma migrate dev --create-only --name add-auth-and-link-owner
```

Then, at the very top of the generated `migration.sql`, above the `ALTER TABLE`:

```sql
DELETE FROM "Link";
```

Position matters. SQL runs top to bottom, so the delete must happen before the column is added.

---

## 6. The problems, in the order they were hit

This section is the substance of the milestone. Each entry is problem, principle, fix.

### 6.1 A development branch that did not exist

**Problem.** The dev branch was reported as working. A migration later failed with `P1000: Authentication failed`, and the connection string revealed that local work had been pointing at production the whole time.

**Principle.** "It seemed to work" is not verification. Two things that look identical from the outside need a test that distinguishes them. The check that would have caught this in seconds: save a link locally and confirm it does *not* appear on the live site.

**Fix.** Created the branch properly, and adopted the habit of naming an observable difference before declaring something done.

### 6.2 Creating a link failed after the migration

**Problem.** `Argument 'user' is missing` on every save. `POST /api/links` was written before the `userId` column existed.

**Principle.** The database's rule and the code's behaviour disagreed, and the stricter one won. This is the required column earning its keep: the contradiction surfaced immediately and loudly instead of quietly creating ownerless rows.

**Fix.** Section 7.1.

### 6.3 "Nothing happens" when clicking save

**Problem.** In an incognito window, clicking save produced no visible result, no network request, and no terminal line.

**Principle.** **Localise before diagnosing.** A click travels a fixed path: JavaScript runs, a request is sent, the server answers, JavaScript reacts. Each stage leaves a different trace, so the first stage with no trace is where it stopped. Silence is evidence, not mystery.

**Cause.** The dev server was not running. Nothing was broken.

**Cost.** Several rounds of investigation on a non-bug. Worth it: the alternative reading was that the auth check was failing open, which would have been serious.

### 6.4 `links.map is not a function`

**Problem.** After scoping `GET /api/links` to the owner, the page crashed for anonymous visitors. `fetchLinks` called `res.json()` without checking `res.ok`, stored `{ error: "Not signed in" }` into a state variable expected to be an array, and React crashed on render.

**Principle.** **When an endpoint gains a new failure mode, every caller of that endpoint becomes suspect.** The fault was not in the code that changed. It was in code that was not looked at, written when `200` was the only possible outcome. The habit: after changing what an endpoint can return, find every caller and check each handles the new case.

**Fix.**

```ts
async function fetchLinks() {
  const res = await fetch("/api/links");
  if (!res.ok) {
    setLinks([]);
    return;
  }
  const data = await res.json();
  setLinks(Array.isArray(data) ? data : []);
}
```

Two defences. `res.ok` handles the known failure. `Array.isArray` handles the unknown one: even on a `200`, a body that is not an array is refused rather than crashing the render. A blank list is a far better failure than a blank page.

### 6.5 Anyone could delete anyone's link

**Problem.** `DELETE /api/links/[id]` took the id from the URL and deleted it. It never asked whether the requester owned the row. User B deleted user A's link and got `200`.

**Principle.** **An id in a URL is a claim by the requester, not a fact about ownership.** For every endpoint that accepts an identifier from the client, ask: whose is it, and who said so? Somewhere before the operation runs, the server must connect that id to the session user. There is no exception.

And the sharper half: the app *felt* safe because the interface only renders delete buttons for your own links. That protection is worth nothing. The interface is not the gate. Anyone can send any request. The rule lives on the server or it does not exist.

**Fix.** Section 3.5.

### 6.6 String id against an integer column

**Problem.** `Expected IntFilter or Int, provided String`. URL segments are always strings; `Link.id` is an `Int`.

**Principle.** Everything arriving from a URL or a request body is text until converted. Type systems catch this at the boundary only if the boundary is typed.

**Fix.** `Number(id)`. The underlying inconsistency, `Link` using `Int` while the auth tables use `cuid`, remains as known debt.

### 6.7 Session rows that would not disappear

**Problem.** After signing out of two accounts, three `Session` rows remained in the table. It looked like sign-out was not revoking anything, which would have been a genuine security hole.

**Diagnosis.** A clean single pass: count rows, sign out once, count again. One row disappeared, exactly the one belonging to the browser that signed out. The others were earlier sign-ins from windows that were closed rather than signed out of.

**Principle.** The behaviour was correct and looked wrong. The error in reasoning was treating "rows exist" as evidence of a fault when the question was always "is *this* row gone". One user holds many sessions on purpose.

**Also worth keeping:** it was still right to stop and check. The alternative reading, sign-out running and deleting nothing, is a real vulnerability, and the two are indistinguishable without a controlled test.

### 6.8 A crash that nearly cost the milestone

**Problem.** The laptop crashed mid-session. Afterwards git reported `No commits yet`, `detached HEAD`, and `reference broken` on the branch ref. Every file appeared as new. The earlier `git push -u origin milestone-3-auth` had not actually succeeded, so nothing from the milestone existed on GitHub.

**Principle.** **Committing is not a milestone ceremony. It is the act that makes work survivable.** A full session ran with every change existing in exactly one place on one machine. And a push whose result was never verified is a push that did not happen.

**Fix.** Copy the working files out to a backup folder before touching anything. Rename the damaged repository aside rather than deleting it. Clone fresh from GitHub, recreate the branch, copy the files in, `npm install`, verify the app behaves as before, then commit and push and *look at GitHub to confirm*.

**Habit adopted:** commit at every point where something works, and verify a push landed.

### 6.9 Links still on screen after signing out

**Problem.** Signing out cleared the header but left the list of links visible until a manual refresh.

**Three failed fixes before the right one**, and the failure pattern is instructive. The first attempt added `redirectTo: "/"` to `signOut`, on the assumption that navigating would rebuild the page. It did not work. The second attempt was a variation of the same idea. It also did not work. The evidence that settled it had been available from the first attempt: the Network tab showed three requests of type `fetch` and not one of type `document`, which means no full page load ever happened.

**Principle.** **A client component's state survives soft navigation to the same route.** React preserves it deliberately, because that is what makes navigation feel instant. Two copies of the truth exist, the server's and React's memory, and changing the first does not update the second. Anything security-relevant held in client state must be cleared explicitly.

The structural reason it could not be fixed from the server: `AuthButton` lives in `app/layout.tsx` and the page is `{children}`. A soft navigation re-renders the layout while leaving the client component mounted with its state intact.

**Fix.** Stop relying on framework navigation and force a real page load:

```tsx
"use client";
import { signOut } from "next-auth/react";

export default function SignOutButton() {
  return (
    <button
      type="button"
      onClick={async () => {
        await signOut({ redirect: false });
        window.location.href = "/";
      }}
    >
      Sign out
    </button>
  );
}
```

`window.location.href` is a **hard load**: the browser discards the entire page including all JavaScript state. Nothing can survive it.

**The blunt fix was chosen deliberately.** The surgical alternative is to have the page detect it is no longer authorized and clear its own state, which requires restructuring how the page gets its data. A hard reload on sign-out is two files and guarantees that *nothing* stale survives, including anything added to the page later that would otherwise need remembering. Sign-out is rare and holds no work in progress, so the cost of a full reload is near zero. If either of those stops being true, the surgical version becomes correct.

**Method note.** Three wrong proposals in a row came from reasoning about how the framework *should* behave instead of reading evidence that was already collected. The correct move after the first failure was to stop proposing and go and look.

### 6.10 A false alarm worth recording

**Problem reported.** A link apparently saved while signed out appeared after signing in.

**Diagnosis.** Check production's `Link` table for a row with that URL and that timestamp. There was none matching the anonymous attempt; the row was from the previous day.

**Principle.** Verifying the alarming interpretation cost three minutes. Assuming it was nothing would have cost nothing *if the assumption held*, and the milestone if it did not. When the two readings are "everything is fine" and "the central guarantee is broken", check.

---

## 7. What changed in the code

### 7.1 `app/api/links/route.ts`

Both handlers gained the same guard as their first statement:

```ts
const session = await auth();
if (!session?.user?.id) {
  return NextResponse.json({ error: "Not signed in" }, { status: 401 });
}
```

**Placement is a decision, not tidiness.** Identity is checked before any work. `POST` fetches the page title from an external site; with the check later, an anonymous stranger could make the server fetch arbitrary URLs all day and only be refused afterwards. Cheap checks first, expensive work after.

`POST` then attaches the owner:

```ts
userId: session.user.id,
```

**The critical part:** `session.user.id` comes from the server's own session lookup. Not from the request body, a query parameter, or a header. The browser is never asked who it is and is never believed. If ownership came from anything the client sent, anyone could write links into anyone's account.

`GET` gained a `where` clause:

```ts
const links = await prisma.link.findMany({
  where: { userId: session.user.id },
  orderBy: { createdAt: "desc" },
});
```

**The shape matters.** Filtering in the query means other users' rows never leave the database. Fetching everything and filtering in code would load the whole table into memory, where any later bug that skips the filter leaks all of it.

### 7.2 New files

| File | Purpose |
|---|---|
| `lib/auth.ts` | Auth.js configuration. Exports `handlers`, `auth`, `signIn`, `signOut` |
| `app/api/auth/[...nextauth]/route.ts` | Two lines, wiring `handlers` to every `/api/auth/*` path |
| `app/components/AuthButton.tsx` | Server component. Shows sign-in or the user's email plus sign-out |
| `app/components/SignOutButton.tsx` | Client component forcing a hard reload after sign-out |

`[...nextauth]` is a **catch-all route**: a folder named `[...something]` matches that path and everything below it. One file therefore serves `/api/auth/signin`, `/api/auth/callback/github`, `/api/auth/signout` and the rest. This is why the callback URL registered with GitHub is `/api/auth/callback/github`.

### 7.3 The GitHub OAuth apps

GitHub allows one callback URL per app, so two apps exist:

| App | Homepage | Callback |
|---|---|---|
| `Cairn (dev)` | `http://localhost:3000` | `http://localhost:3000/api/auth/callback/github` |
| `Cairn (production)` | `https://cairn-alpha-two.vercel.app` | `https://cairn-alpha-two.vercel.app/api/auth/callback/github` |

Separate apps also mean a leaked development secret cannot be used against production.

**Why the callback URL matters:** it is the address GitHub redirects the browser back to after the user approves. GitHub refuses to redirect anywhere else, which is what stops an attacker from pointing a sign-in flow at their own site to harvest the authorization code.

**Known limitation:** sign-in does not work on Vercel Preview deploys. Each preview gets a different URL and GitHub only accepts the registered one. Verification therefore happens locally and then on production after merge. The fix, if it becomes annoying, is a third app pointed at a stable preview domain.

### 7.4 Environment variables

| Variable | Local `.env` | Vercel Production | Vercel Preview |
|---|---|---|---|
| `DATABASE_URL` | Neon `dev` | Neon production | Neon `dev` |
| `AUTH_SECRET` | Local random value | Different random value | not set |
| `AUTH_GITHUB_ID` | `Cairn (dev)` client id | `Cairn (production)` client id | not set |
| `AUTH_GITHUB_SECRET` | `Cairn (dev)` secret | `Cairn (production)` secret | not set |

`AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` are never referenced in the code. Auth.js reads them from the environment by convention, which is why `lib/auth.ts` mentions neither.

**A secret was exposed and rotated.** `.env` was opened in a screenshot, which is exactly what gitignoring it is meant to prevent, and then it left the machine anyway. The GitHub client secret and `AUTH_SECRET` were both regenerated.

**The principle: a secret is compromised at the moment of exposure, not when someone misuses it.** Whether it was seen is unknowable, so assume it was and replace it. Replacing a secret is cheap; judging a leak harmless is not something anyone can do reliably.

**Rotation verified by a visible consequence:** replacing `AUTH_SECRET` signed the existing session out immediately, because the old cookie's signature no longer verified against the new key. That is not a side effect, it is the proof the rotation took.

---

## 8. What was deliberately left undone

Recording these as decisions rather than oversights, so a future reader does not mistake them for things nobody noticed.

| Gap | Why it was left | When it would matter |
|---|---|---|
| Signed-out visitors still see the save form, which always fails | Cosmetic. Nothing can be saved without a session, and the server refuses correctly. Judged not worth the work | Whenever the app is shown to someone other than the builder |
| No registration control | Two accounts were needed to test isolation | If the deployed URL is ever shared or discovered |
| Abandoned `Session` rows are never cleaned up | Two rows. A cleanup job is real work for no current benefit | When sessions accumulate enough to matter |
| `Link.id` is an autoincrementing `Int` while auth tables use `cuid` | Migrating a primary key is a large operation | Guessable ids leak how many links exist. Revisit if links are ever shared by URL |
| No logging of failed authorization attempts | Logging is the Milestone 5 concept cluster | Right now a probe for other users' ids is indistinguishable from an ordinary miss |
| The Neon database password was in the same exposed screenshot and has not been rotated | The database is not publicly listed and holds test data | Rotate before Cairn holds anything real |
| The interrogation checklist was not run on the diff before merging | Merged first, by choice | Owed. Being run after this note is written |

---

## 9. What this milestone actually taught

Compressed to the ideas that transfer beyond Cairn:

1. **Authentication only makes identity available. It changes nothing by itself.** After sign-in worked perfectly, the app was exactly as public as before, because nothing used the identity yet.
2. **The interface is never the gate.** Hiding a button prevents confusion, not attack. Every rule must be enforced where the request is handled.
3. **An identifier from the client is a claim, not a fact.** Connect it to the session user before acting on it.
4. **Scope the query, do not filter the result.** What is never loaded cannot leak.
5. **A schema change on a populated table must answer what happens to the existing rows.** And the answer belongs inside the migration, because the migration is what travels.
6. **Ledgers, not inspection.** Migration tools compare lists of applied files, which is why a hand-edit to a database silently poisons the whole mechanism.
7. **Changing what an endpoint can return makes every caller suspect.**
8. **Client state survives soft navigation.** Server state changing does not update it.
9. **Localise before diagnosing.** Find the stage where the trace stops before proposing a cause.
10. **Verify, do not assume.** The dev branch, the push to GitHub, the sign-out revocation, and the false alarm all turned on this, in both directions: two of them were fine and two were not, and the only way to know was to look.
