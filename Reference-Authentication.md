# Reference: Authentication

A standing reference, not a milestone note. Written during [Milestone 3](Milestone-3-Authentication-and-per-user-isolation).

This page assumes [Reference: How the web talks](Reference-How-the-web-talks), in particular that HTTP has no memory and that a cookie is a value the browser attaches to every request automatically. Those mechanics are not repeated here.

---

## 1. The two questions, kept apart

**Authentication** answers *who are you?* A visitor proves they are a particular person.

**Authorization** answers *are you allowed to do this?* Asked after identity is settled.

They are constantly confused, including in the standard's own vocabulary: the status code named `401 Unauthorized` actually means unauthenticated.

The reason to keep them apart is that **a system can do one perfectly and still be wide open.** Cairn demonstrated this precisely. Sign-in worked, sessions were created, the server knew exactly which user was asking, and any signed-in user could still delete any other user's link with one request. Authentication was complete. Authorization did not exist.

**Authentication only makes identity available. Nothing uses it until you write the code that does.**

---

## 2. The three pieces

Almost every authentication system is some arrangement of these three.

### The credential

The thing only the real person has, presented once. A password, a phone, an email inbox, an account on another service.

### The session

What the server creates after the credential checks out: a record that this browser is person X, valid until some date. The session exists because HTTP has no memory, so proving identity once has to keep counting for later requests.

### The cookie

How the session travels. The server stores a token in the browser, and the browser sends it back on every subsequent request without being asked.

**The cinema analogy.** Showing ID at the box office is the credential. The wristband they give you is the session. That staff can see it without asking is the cookie. Where it stops being true: a wristband is checked by a human glancing at it, whereas the server must actively look the session up on every request and must assume the wristband might be forged.

---

## 3. Passwords, and why Cairn stores none

Cairn does not implement this. It is documented because the mechanism is the reference point everything else is measured against, and because a previous micro-project built it.

**What is stored is a hash, never the password.** A **hash** is the output of a one-way function: the same input always produces the same output, and there is no way to run it backwards to recover the input.

So the server cannot fetch a stored hash and turn it back into a password to compare. What it does instead is hash the password just submitted and compare the two hashes. Equal hashes means the same password was typed.

**Why it is built this way:** if the database is stolen, the thief has a table of hashes, not a table of passwords. This is also why no legitimate service can ever tell you what your password was. A system that can show it to you is a system that stored it in a recoverable form.

**What implementing this properly requires**, and the reason Cairn does not: a slow hashing function with per-user salting (bcrypt, argon2), a password reset flow that is itself an authentication system, rate limiting against guessing, and a plan for what to do when a breach happens. Each is a thing that must be got right and kept right forever.

---

## 4. OAuth: letting someone else hold the credential

**The picture.** Rather than asking for a password, Cairn sends the visitor to GitHub and asks GitHub to vouch for them. GitHub already knows who they are. Cairn never sees a password, so it has none to store, leak, or reset.

**OAuth** is the standard protocol for that vouching. A **provider** is a service that does the vouching: GitHub, Google, and so on.

### The three parties

| Party | Role in Cairn |
|---|---|
| The user | The person signing in |
| The client application | Cairn. The thing asking "who is this?" |
| The provider | GitHub. The thing that answers |

"Client" here means the application, not the browser. Unfortunate collision of vocabulary, worth noticing once.

### The flow

```mermaid
sequenceDiagram
    participant U as User's browser
    participant C as Cairn server
    participant G as GitHub
    participant D as Postgres

    U->>C: Click "Sign in with GitHub"
    C-->>U: 302 redirect to github.com<br/>carrying client_id + redirect_uri + state
    U->>G: Follows the redirect
    G->>U: Asks for password if not already signed in
    G->>U: "Cairn wants to know who you are." Allow / Deny
    U->>G: Allow
    G-->>U: 302 redirect back to<br/>/api/auth/callback/github?code=48fcd7...
    U->>C: Follows the redirect, delivering the code
    C->>G: POST: here is the code + client_id + client_secret
    G-->>C: The user's identity:<br/>account id, name, email
    C->>D: Find or create User + Account
    C->>D: INSERT INTO "Session"
    C-->>U: 302 to "/" + Set-Cookie: authjs.session-token=...
```

### Reading the flow

**Steps 1 to 3: the redirect out.** Cairn does not ask for a password. It sends the browser to GitHub with three things attached: which application is asking, where to come back to, and a random `state` value explained below.

**Step 4: GitHub authenticates.** Password, hash comparison, all of section 3, inside GitHub's system. If the user is already signed in to GitHub and has approved Cairn before, this and the consent screen are skipped entirely and the round trip is invisible. That is expected behaviour and it caused real confusion during Milestone 3: sign-in appeared instant, as though GitHub had not been contacted at all. The logs showed the callback arriving every time.

**Steps 5 to 7: the code comes back.** GitHub redirects the browser to the registered callback URL with a short-lived, single-use **authorization code** in the address.

**Step 8: the exchange.** Cairn's server calls GitHub directly, server to server, trading the code for the user's identity. This request carries the **client secret**, which only Cairn's server holds.

**Why two steps rather than one.** The code travels through the user's browser, in a URL, where it is visible in history, logs, and to anyone watching. The identity does not: it comes back over a direct server-to-server call that requires the secret. So intercepting the code is not enough, because the interceptor cannot complete the exchange.

**Steps 9 to 11: the session.** Cairn finds or creates the user, creates a session row, and sets the cookie. From here on, authentication is over and everything runs on the session.

### What `state` is for

The random `state` value sent in step 2 and returned in step 7 exists to stop an attacker from feeding you *their* authorization code and silently signing you into their account. Cairn generates it, GitHub echoes it back, and Auth.js verifies it matches. Handled by the library; worth knowing it is there.

---

## 5. What registering an OAuth app actually establishes

This is the part that looks like bureaucracy and is not. Registering the app is how GitHub comes to know Cairn exists, and it creates three things.

### The client ID

A public identifier for the application. It travels in the redirect URL in step 2 and is visible to anyone. Its only job is to tell GitHub which application is asking, so GitHub can show the right name on the consent screen.

**Not a secret.** Nothing bad happens if it is seen.

### The client secret

The password of the application itself. It is used only in step 8, in the direct server-to-server exchange, and it never touches the browser.

**What it proves:** that the request to exchange the code really comes from Cairn. Without it, anyone who intercepted an authorization code could trade it for the user's identity.

**What a leak means:** an attacker with the client ID and client secret can impersonate Cairn to GitHub. Rotate immediately, which is a button on the app's page.

### The callback URL

The one address GitHub is willing to redirect back to after approval.

**This is the most important field on the registration form**, and it is a security control, not configuration. GitHub refuses to redirect anywhere else. Without it, an attacker could start a sign-in flow for Cairn but set the return address to their own site, harvesting authorization codes for real users.

Because the match must be exact, `http://localhost:3000/...` and `https://cairn-alpha-two.vercel.app/...` are different addresses, and **GitHub allows one callback URL per app.** Hence Cairn has two registered applications:

| App | Callback URL | Credentials live in |
|---|---|---|
| `Cairn (dev)` | `http://localhost:3000/api/auth/callback/github` | Local `.env` |
| `Cairn (production)` | `https://cairn-alpha-two.vercel.app/api/auth/callback/github` | Vercel, Production scope |

Separate apps are better than one app shared, because a leaked development secret then cannot be used against production.

**The consequence to remember:** sign-in cannot work on Vercel Preview deploys, because each preview gets a different URL that GitHub does not know. Not a misconfiguration. A structural limitation of one callback URL per app.

### Why the callback path is `/api/auth/callback/github`

Not arbitrary. Auth.js creates that route through the catch-all file at `app/api/auth/[...nextauth]/route.ts`. The registration must name the address the library is actually listening on.

---

## 6. Recognising the same person next time

Cairn stores no password, so what makes a returning visitor recognisable?

**GitHub's own account id**, stored as `providerAccountId` in the `Account` table. A number assigned when that GitHub account was created, which never changes even if the user renames themselves or changes their email.

**First visit.** GitHub says account `8472913`. Cairn finds no `Account` row for provider `github` with that id, so it creates a `User` row and an `Account` row linking them.

**Second visit, next week.** GitHub says `8472913` again. Cairn finds the existing `Account`, follows it to the `User`, and creates a new `Session`. Same user, new session, links still there because they hang off the `User`, not the session.

**Why the id and not the email.** Emails change and can be reassigned. The account id is stable and unique by construction. Cairn does store the email, with a unique constraint, but as a display and deduplication aid rather than as identity.

---

## 7. Where the session lives: database or JWT

Two designs, one decision, and the whole argument comes down to revocation.

### Database sessions

The session is a row in a `Session` table. The cookie holds only a token that points at it. Every request costs one database lookup.

### JWT sessions

**JWT** stands for JSON Web Token: the session data itself, packed into the cookie and cryptographically signed so the server can detect tampering. No database lookup, because the cookie carries everything.

### The comparison

| | Database session | JWT session |
|---|---|---|
| Cookie holds | A pointer | The data itself |
| Server keeps a record | Yes | No |
| Cost per request | One database read | None |
| Sign-out | Deletes the row. Immediate and total | Asks the browser to discard its copy |
| Can you revoke early | Yes | **No** |
| Scales across many servers | Needs a shared database | Trivially |

**The decisive point.** With a JWT session, the server has nothing to delete. If someone copied that cookie, it keeps working until its expiry, and there is nothing you can do. With a database session, deleting the row makes the cookie a key to a room that no longer exists.

**Cairn chose database sessions**, set by one line:

```ts
session: { strategy: "database" }
```

Without that line, Auth.js defaults to JWT and the `Session` table stays empty forever.

**Verified directly:** signing out was observed deleting exactly one row in Neon, the one belonging to that browser.

---

## 8. The session lifecycle

**Created** at the end of a successful sign-in. One row: `sessionToken`, `userId`, `expires`.

**Used** on every request. `auth()` reads the cookie, looks up the row, and returns the user. No cookie, no row, or an expired row means `null`, which is an ordinary answer meaning anonymous, not an error.

**Destroyed** by signing out, which deletes that row and only that row.

**Expires** on its own after thirty days by default.

### One user, many sessions

This is the point that looks like a bug and is not. Each sign-in creates a new row, so one user signed in on a laptop and a phone holds two sessions. Signing out on the laptop deletes one and leaves the other, which is correct: a sign-out can only destroy the session whose cookie it holds.

**Closing a browser tells the server nothing.** The cookie is discarded locally, the row survives until its expiry. Abandoned rows accumulate, and production systems run a periodic job deleting expired ones. Cairn does not need one yet.

**The reasoning trap, recorded because Milestone 3 fell into it:** seeing rows in the `Session` table after signing out looks like revocation failing. The question is never "are there rows", it is "is *this* row gone". The two readings are indistinguishable without a controlled test: count, sign out once, count again.

---

## 9. The secrets, and what each protects

| Secret | Where it lives | What it protects | If leaked |
|---|---|---|---|
| `AUTH_SECRET` | `.env` locally, Vercel in production. Different values | Signs the session cookie so a user cannot edit it into someone else's token | Anyone can forge a valid cookie for any account. Rotate immediately |
| `AUTH_GITHUB_SECRET` | Same, per environment | Proves the code-for-identity exchange really comes from Cairn | An attacker can impersonate Cairn to GitHub. Regenerate on GitHub |
| `AUTH_GITHUB_ID` | Same | Nothing. Public identifier | Nothing |
| `DATABASE_URL` | Same | Direct access to all data | Full read and write on the database. Rotate the password |

**Auth.js reads `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` from the environment by convention**, which is why they appear nowhere in `lib/auth.ts`. Rename them and sign-in breaks with no obvious cause.

### What `AUTH_SECRET` actually does

The cookie sits in the user's browser, where they can read and edit it freely. Auth.js signs it with this key and verifies the signature on the way back. A user who edits their cookie breaks the signature and is rejected.

**Rotating it signs everyone out immediately**, because no existing cookie's signature verifies against the new key. Observed in Milestone 3, and it is the proof that a rotation took effect rather than a side effect to work around.

### The rule about exposure

**A secret is compromised at the moment of exposure, not when someone misuses it.** Whether it was seen is unknowable, so assume it was and replace it. Replacing a secret is cheap. Judging a leak harmless is not something anyone can do reliably.

Local and production secrets should be different values. Then a development leak costs nothing in production.

---

## 10. Auth.js in Cairn

### The configuration

`lib/auth.ts`, in full:

```ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";

export const { handlers, signIn, signOut, auth } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [GitHub],
  session: { strategy: "database" },
});
```

Three lines of configuration, each a decision:

- `adapter: PrismaAdapter(prisma)` stores everything through your Prisma client, in your tables, in your database. The library owns no storage of its own.
- `providers: [GitHub]` is the single way in.
- `session: { strategy: "database" }` is section 7.

### The four exports

| Export | Used for |
|---|---|
| `handlers` | Serves every `/api/auth/*` route. Wired up in `app/api/auth/[...nextauth]/route.ts` |
| `auth` | Answers "who is making this request". The one used constantly |
| `signIn` | Starts the OAuth flow |
| `signOut` | Deletes the session row |

### The guard, and why it goes first

```ts
const session = await auth();
if (!session?.user?.id) {
  return NextResponse.json({ error: "Not signed in" }, { status: 401 });
}
```

**As the first statement in the handler, before any work.** Cairn's `POST /api/links` fetches the page title from an external site. With the check later, an anonymous stranger could make the server fetch arbitrary URLs all day and only be refused afterwards. Cheap checks first, expensive work after.

`session?.user?.id` uses optional chaining: if `session` is `null`, evaluation stops and yields `undefined` rather than throwing.

### Server components and server actions

`auth()` reads a cookie and queries a database, so it can only run on the server.

By default in the Next.js app router a component **is** a server component: it runs on the server, renders to HTML, and never ships to the browser as JavaScript. A component marked `"use client"` is the opposite.

Cairn's `page.tsx` is `"use client"` because it is entirely interactive, so it cannot call `auth()`. The sign-in control therefore lives in a separate server component, `AuthButton`, rendered in the layout.

A **server action** is a function marked `"use server"` that lives on the server but can be triggered by a form in the browser. It is how a button can delete a database row without an API endpoint being written for it. Cairn's sign-in button is one.

**One trap, learned the hard way.** A client component's state survives soft navigation to the same route: React preserves it deliberately, because that is what makes navigation feel instant. So a server action that changes session state does **not** clear data already sitting in a client component. Cairn's sign-out left the link list on screen for exactly this reason, and no amount of server-side redirecting fixed it. The fix was a hard page load:

```ts
await signOut({ redirect: false });
window.location.href = "/";
```

**The general rule: anything security-relevant held in client state must be cleared explicitly.** Two copies of the truth exist, the server's and React's memory, and changing the first does not update the second.

---

## 11. Authorization: the other question

Authentication produces a user id. Authorization is every decision made with it, and it is all code you write.

### Pattern 1: scope the read

```ts
const links = await prisma.link.findMany({
  where: { userId: session.user.id },
  orderBy: { createdAt: "desc" },
});
```

**The shape matters more than the correctness.** Filtering inside the query means other users' rows never leave the database. Fetching everything and filtering afterwards loads the whole table into memory, where any later bug that skips the filter leaks all of it. What is never loaded cannot leak.

### Pattern 2: ownership from the session, never from the request

```ts
userId: session.user.id,
```

Never from the request body, a query parameter, or a header. **The browser is never asked who it is and is never believed.** If ownership came from anything the client sent, anyone could write rows into anyone's account by editing one field.

### Pattern 3: scope the mutation

```ts
const result = await prisma.link.deleteMany({
  where: { id: Number(id), userId: session.user.id },
});
if (result.count === 0) {
  return NextResponse.json({ error: "Not found" }, { status: 404 });
}
```

The ownership condition is part of the delete rather than a separate check before it. One statement, evaluated by the database together, with no window between deciding and acting.

`deleteMany` rather than `delete` because `delete` throws when nothing matches, while `deleteMany` reports a count. Zero covers both "does not exist" and "not yours", handled identically.

### The rule underneath all three

**An identifier that arrives from the client is a claim, not a fact.** For every endpoint that accepts one, ask: whose is it, and who said so? Somewhere before the operation runs, the server must connect that id to the session user. There is no exception.

### What does not count as authorization

**The interface.** Cairn's delete buttons only ever render for links in your own list, so through the interface the attack is impossible. That protection is worth nothing, because the interface is not the gate. Anyone can send any request with any id.

Hiding a control prevents confusion, not attack. Build the server rule first and the interface second.

### How to actually test it

Not by clicking around. The interface cannot generate the attacking request, so it has to be written:

```ts
await fetch("/api/links/<another user's link id>", { method: "DELETE" });
```

Sent from a second real account, against a real id from the other user. Before Cairn's fix this returned `200` and destroyed the row. After, `404` and the row survived. **Two accounts are required**: with one user in the database, a query that filters by user behaves identically whether the filter works or not.

---

## 12. What Cairn does not do

| Not built | What it would need | Why it matters |
|---|---|---|
| Registration control | An allowlist of provider account ids in the Auth.js config, roughly ten lines | Anyone with a GitHub account can create a Cairn account |
| Roles and permissions | A `role` column and checks per operation | Every user is equivalent. No admin, no sharing |
| Multiple providers | Add to the `providers` array. The `Account` table already supports it | One person could sign in with GitHub or Google as one user |
| Email sign-in links | The `VerificationToken` table, which already exists, plus an email sender | |
| Session cleanup | A scheduled job deleting rows past `expires` | Abandoned sessions accumulate |
| Logging of failed authorization | Structured logging, Milestone 5 | A probe for other users' ids is currently indistinguishable from an ordinary miss |
| Rate limiting on sign-in | Middleware or a provider-level control | Less critical with OAuth, since GitHub absorbs the password guessing |

---

## 13. The short version

1. Authentication asks who you are. Authorization asks what you may do. Doing the first perfectly protects nothing.
2. Credential, session, cookie. The credential is presented once; the session and cookie carry the result.
3. Passwords are stored as one-way hashes, compared by hashing the attempt. Cairn stores none, because GitHub holds the credential.
4. OAuth returns a code through the browser, which is then exchanged server to server using the client secret. Two steps, because the browser is not trusted with the second.
5. Registering an OAuth app establishes a public client ID, a secret, and one exact callback URL. The callback URL is a security control.
6. The provider's stable account id is what recognises a returning user.
7. Database sessions can be revoked. JWT sessions cannot. That is the whole argument.
8. One user holds many sessions. Signing out kills one.
9. A secret is compromised the moment it is exposed. Rotate rather than judge.
10. Ownership comes from the session, never from the request. Scope the query, scope the mutation, and test it from a second real account.
