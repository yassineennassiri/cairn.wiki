# Reference: How the web talks

A standing reference, not a milestone note. Written during [Milestone 3](Milestone-3-Authentication-and-per-user-isolation) because the vocabulary was getting in the way, and kept separate because it will be needed again in every milestone after.

Every example on this page is taken from Cairn's actual code and logs.

---

## 1. Client and server are roles, not machines

A **client** is whatever sends a request. A **server** is whatever answers it. These are roles in a single exchange, not descriptions of hardware.

This matters because the same laptop is both at once when Cairn runs locally. The browser tab is the client; the Next.js process in the terminal is the server; they are two programs on one machine talking over the network to each other. Nothing about the relationship changes when the server later runs on Vercel and the browser is in another country.

The consequence that governs everything else: **the server is the only side you control.** Anything running in the browser is running on someone else's computer, where they can read it, change it, or replace it with code of their own. This is the trust boundary, and it is why validation and authorization live on the server without exception.

---

## 2. What a request actually is

A request is a short block of text the client sends. It has four parts.

```
POST /api/links HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Cookie: authjs.session-token=b62c1649-4f26-4ccc-b713-f11d15a5b73b

{"url":"https://example.com"}
```

**The method**, `POST` here. A short verb saying what kind of operation is wanted.

**The path**, `/api/links`. Which resource on the server.

**The headers**, the `Host`, `Content-Type` and `Cookie` lines. Metadata about the request: what format the body is in, what cookies the browser is carrying, who is asking. Headers are name and value pairs, one per line.

**The body**, the JSON at the bottom. The actual payload. `GET` and `DELETE` requests usually have none.

That block of text is the whole request. Everything the server knows about who you are and what you want is in there, which is worth internalising: **there is nothing else.** The server has no other channel to the browser and no memory of the previous request.

---

## 3. What a response is

The same shape, coming back.

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{"error":"Not signed in"}
```

**The status code**, `401`. A three-digit number saying how it went.

**The headers**, metadata again. This is also where the server tells the browser to store a cookie, using a `Set-Cookie` header.

**The body**, the data or the error.

---

## 4. Methods

| Method | Meaning | In Cairn |
|---|---|---|
| `GET` | Give me this. Should change nothing on the server | Fetching the link list |
| `POST` | Here is something new, do something with it | Saving a link |
| `PUT` / `PATCH` | Replace this / change part of this | Not used yet |
| `DELETE` | Remove this | Deleting a link |

The rule that `GET` changes nothing is a convention the whole web depends on: browsers prefetch, cache, and retry `GET` requests freely. A `GET` that deletes something will eventually be triggered by something that was only trying to look.

---

## 5. Endpoints

**An endpoint is one path plus one method, handled by one piece of code.**

One path with two methods is two endpoints, because two different pieces of code answer them. Cairn has three:

| Endpoint | What it does |
|---|---|
| `GET /api/links` | Returns this user's links, newest first |
| `POST /api/links` | Creates a link owned by this user |
| `DELETE /api/links/[id]` | Deletes one link, if it belongs to this user |

The building analogy: the server is a building with several doors, each door does one thing, and a request knocks on exactly one of them. The set of all the doors is the **API**, which is how programs talk to your server as opposed to how people look at your pages.

### Where they live in the code

In the Next.js app router, the folder structure under `app/api` creates the paths, and the names of the functions you export create the methods.

```
app/api/links/route.ts          exports GET, POST   →  /api/links
app/api/links/[id]/route.ts     exports DELETE      →  /api/links/<anything>
```

A folder in square brackets, `[id]`, is a **dynamic segment**: it matches any value in that position and hands it to the code. So `DELETE /api/links/25` and `DELETE /api/links/4718` reach the same function, which reads `25` or `4718` out of `params`.

A folder in square brackets with dots, `[...nextauth]`, is a **catch-all segment**: it matches that path and everything below it. That is why one file at `app/api/auth/[...nextauth]/route.ts` serves `/api/auth/signin`, `/api/auth/signout`, `/api/auth/callback/github` and every other Auth.js path at once.

**Everything arriving in a dynamic segment is text.** `/api/links/25` gives the string `"25"`, never the number `25`. Cairn hit this directly: `Link.id` is an integer column, and passing the raw string produced `Expected IntFilter or Int, provided String`. Conversion at the boundary is the caller's job.

---

## 6. Status codes

Three digits. The first digit gives the family, and knowing the five families is most of what is needed.

| Family | Meaning |
|---|---|
| `2xx` | It worked |
| `3xx` | Go somewhere else to finish this |
| `4xx` | The client did something wrong |
| `5xx` | The server broke |

The `4xx` / `5xx` split is the useful one when debugging: it says whose fault it is. A `4xx` means the request was wrong, and sending it again unchanged will fail the same way. A `5xx` means the server failed on a request it should have been able to handle.

### The ones Cairn actually uses

| Code | Name | When Cairn returns it |
|---|---|---|
| `200` | OK | A request succeeded |
| `302` / `303` | Found / See Other | Redirects during the GitHub sign-in flow |
| `400` | Bad Request | The URL sent was not parseable |
| `401` | Unauthorized | No valid session. The server does not know who you are |
| `404` | Not Found | The link does not exist, **or it is not yours** |
| `500` | Internal Server Error | Something in the route handler threw |

**`401` versus `403`** is worth holding precisely, because the names are historically misleading:

- **`401 Unauthorized`** actually means *unauthenticated*: I do not know who you are.
- **`403 Forbidden`** means: I know exactly who you are, and you may not do this.

Cairn returns `401` for anonymous requests. For a signed-in user reaching for someone else's link, it deliberately returns `404` rather than `403`, so that the response does not confirm the link exists. Reasoning in the milestone note, section 3.5.

---

## 7. HTTP has no memory

This is the fact that creates the need for cookies, and it is the single most important idea on this page.

**Each request arrives with no knowledge of any previous request.** The server handles it and forgets. Two requests from the same browser, one second apart, are as unrelated to the server as two requests from strangers on different continents. There is no open connection holding state between them.

This is called being **stateless**, and it is deliberate: it is what lets any server handle any request, which is what makes the web scale.

But it creates an obvious problem. If identity had to be proved by the request itself, every single request would have to carry a password. Loading a page that makes three requests would mean sending the password three times.

The solution, in one sentence: **prove identity once, then carry a token that stands for that proof.**

---

## 8. Cookies

**A cookie is a small named value the server tells the browser to store, which the browser then attaches to every later request to that site, automatically.**

The two halves of that sentence are the whole mechanism.

**The server sets it** by including a header in a response:

```
Set-Cookie: authjs.session-token=b62c1649-4f26-4ccc-b713-f11d15a5b73b; Path=/; HttpOnly; SameSite=Lax
```

**The browser sends it back**, without being asked, on every subsequent request to that origin:

```
Cookie: authjs.session-token=b62c1649-4f26-4ccc-b713-f11d15a5b73b
```

Nothing in the application code does this. The browser does it because that is what cookies are.

### The flow, in Cairn

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Cairn server
    participant D as Postgres

    Note over B,S: Sign-in has just completed
    S->>D: INSERT INTO "Session" (sessionToken, userId, expires)
    S-->>B: 200 + Set-Cookie: authjs.session-token=b62c1649...

    Note over B: Cookie stored. Nothing else changed.

    B->>S: GET /api/links + Cookie: authjs.session-token=b62c1649...
    S->>D: SELECT * FROM "Session" WHERE sessionToken = 'b62c1649...'
    D-->>S: row → userId = cmu8q701q0000...
    S->>D: SELECT * FROM "Link" WHERE userId = 'cmu8q701q0000...'
    D-->>S: that user's links
    S-->>B: 200 + [ ... ]

    Note over B,S: Next request repeats the lookup from scratch
```

The important detail in that diagram: the server does the `Session` lookup **on every single request**. It has no memory of the previous one. The cookie is not a connection; it is a key presented again each time.

### Two copies of the session, and why both exist

| | The cookie | The `Session` row |
|---|---|---|
| Lives in | The user's browser | Your database |
| Contains | Only the token | The token, the `userId`, the expiry |
| Trustworthy | No | Yes |
| Can be edited by the user | Yes | No |
| Can be destroyed by you | No | Yes, instantly |

The cookie is a **key, not a fact**. It carries no claim about who you are. Only the row can answer that.

Cairn's sign-out relies entirely on this split: deleting the row makes the cookie a key to a room that no longer exists. If the session data lived inside the cookie instead, there would be nothing to delete.

**This was verified directly during Milestone 3**: the `sessionToken` value in the Neon `Session` table and the cookie value in the browser's developer tools are character for character identical.

### Cookie attributes that matter

| Attribute | What it does | Why it matters |
|---|---|---|
| `HttpOnly` | JavaScript in the page cannot read the cookie | Stops a script injected into your page from stealing the session token |
| `Secure` | Only sent over HTTPS | Stops the token being readable on the wire. Auth.js sets this automatically in production, not on `localhost` |
| `SameSite=Lax` | Not sent on most requests originating from other sites | Stops another site from making your browser perform authenticated actions on Cairn while you are signed in |
| `Path` | Which paths the cookie is sent for | Scoping |
| `Expires` / `Max-Age` | When the browser discards it | Separate from the server's `expires` column, which is the one that actually counts |

Note the asymmetry in that last row. The browser discarding a cookie is a convenience. The server's expiry is the rule. Closing a browser discards cookies locally and tells the server nothing at all, which is why abandoned `Session` rows sit in the table until their own expiry date.

### Cookies are why sign-in survives a page reload, and why it does not survive a secret rotation

Auth.js signs the cookie using `AUTH_SECRET`. On each request it verifies the signature before trusting the value, which is what stops a user from editing their cookie to someone else's token. Rotating `AUTH_SECRET` invalidates every existing cookie at once, because none of their signatures verify against the new key. Observed during Milestone 3: replacing the secret signed the current session out immediately.

---

## 9. Origins, and why the browser is strict about them

An **origin** is the combination of scheme, host and port: `http://localhost:3000` is one origin, `https://cairn-alpha-two.vercel.app` is another.

The **same-origin policy** is the browser rule that a page from one origin cannot freely read responses from another. **CORS** is the mechanism by which a server can grant exceptions.

Cairn does not encounter this, because the browser requests `/api/links` from the same origin that served the page. It is stated here because the absence is the reason: relative paths in `fetch` keep everything same-origin, which is the simplest possible arrangement and worth preserving.

---

## 10. Making requests from the browser

```ts
const res = await fetch("/api/links", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ url }),
});
```

`fetch` returns a promise that resolves to the response. The path is relative, so it goes to the same origin. No cookie appears in this code because the browser attaches it.

### The distinction that causes the most bugs

**A failed request and a failed operation are different things, and `fetch` treats them differently.**

`fetch` rejects only when the request could not be made at all: no network, DNS failure, server not running. A response of `401`, `404` or `500` is a *successful request* carrying a *failure result*. `fetch` resolves normally, and the `try/catch` block does not fire.

Which is why the check must be explicit:

```ts
if (!res.ok) {
  // the request arrived and the server said no
}
```

`res.ok` is `true` for any `2xx` status and `false` otherwise.

**Cairn hit the consequence of forgetting this.** `fetchLinks` called `res.json()` without checking `res.ok`. Once `GET /api/links` started returning `401` to anonymous visitors, the error object `{ error: "Not signed in" }` was stored into a state variable expected to hold an array, and the page crashed with `links.map is not a function`.

The general rule: **when an endpoint gains a new failure mode, every caller of that endpoint becomes suspect.** The bug was not in the code that changed.

---

## 11. Reading the evidence

Two places show the same exchange from opposite ends.

### The terminal

```
POST /api/links 401 in 25ms
```

Method, path, status, duration. One line per request the server handled.

**Silence is evidence.** If a click produces no line here, the request never reached the server, and the fault is in the browser or the server is not running.

### The Network tab

F12, Network. One row per request, with Status, Type and Initiator columns.

**Type** is the column that answers the most confusing questions. `fetch` means JavaScript made the request. `document` means the browser loaded a whole page. The difference identified the sign-out bug in Milestone 3: three `fetch` rows and no `document` row proved that no full page load had occurred, which meant React state had survived, which was the entire cause.

**Tick "Preserve log"** before testing anything involving navigation, or a full page load clears the list and destroys exactly the evidence being looked for.

### The method

**Localise before diagnosing.** A click travels a fixed path, and each stage leaves a different trace:

| Stage | Trace if it ran |
|---|---|
| Browser code runs and calls `fetch` | A row in the Network tab |
| The request reaches the server | A line in the terminal |
| The server answers | A status code in both |
| Browser code reacts to the answer | A change on screen |

Find the first stage with no trace. That is where it stopped, and only then is it worth proposing a cause. Guessing at a cause before localising means changing code that may already be correct.

---

## 12. The short version

1. A request is text: method, path, headers, body. There is nothing else.
2. An endpoint is one path plus one method plus the code that answers it.
3. Status codes come in families. `4xx` blames the client, `5xx` blames the server.
4. HTTP has no memory, so identity must be carried on every request.
5. A cookie is a value the browser attaches automatically to every request to a site.
6. The cookie is a key. The database row is the fact.
7. `fetch` only rejects when the request failed to happen. Check `res.ok` for everything else.
8. The server is the only side you control. Every rule lives there.
