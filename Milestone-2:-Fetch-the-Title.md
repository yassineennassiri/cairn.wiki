This is the reference note for the second milestone of Cairn. It records what
was built, the concepts the build forced me to learn, the decisions I made and
why, and the problems I hit along the way.

It assumes Milestone 1 has been read. Milestone 1 built a system entirely out of
parts I own. This milestone is the first time Cairn depends on a machine that
belongs to a stranger, and almost everything difficult in it follows from that
one change.

---

## 0. What this note covers

| Section | What you will find there |
|---------|--------------------------|
| 1 | What the milestone built, from the user's chair |
| 2 | The new shape of the system, and how a save now travels |
| 3 | The schema change: nullable columns and what NULL means |
| 4 | CORS and the same-origin policy: why the server fetches, not the browser |
| 5 | The trust boundary: why browser validation is never enough |
| 6 | Validation versus reachability: two different questions |
| 7 | Failed request versus failed operation: the trap inside `fetch` |
| 8 | Synchronous versus asynchronous: the cost I chose to pay |
| 9 | The complete save path, every branch drawn |
| 10 | The final code, file by file |
| 11 | Decisions made, and decisions deliberately deferred |
| 12 | Problems met: problem, principle, fix |
| 13 | Interrogation still owed |

---

## 1. What this milestone built

Cairn now shows the title of each saved page instead of the raw URL.

From the user's chair, three things changed:

- **Nonsense is rejected.** Typing `Hello` and clicking Save produces a red
  error message and the text stays in the box. Before this milestone it was
  saved as if it were a link.
- **Titles appear.** Saving `https://www.prisma.io/` shows
  `Prisma | Agent Infrastructure for TypeScript` in the list, with the URL
  underneath in smaller grey text.
- **Saving visibly takes time.** The button dims, reads "Saving...", and cannot
  be clicked again until the save finishes.

When a page cannot be reached, the link is still saved and the list shows
**Unavailable** in place of a title.

The goal was never the feature. The goal was to depend on something outside my
control and still behave sensibly when it fails.

---

## 2. The new shape of the system

Milestone 1 had four players and every one of them was mine:

```
browser -> route handler -> Prisma -> Neon
```

This milestone adds a fifth, and it is the only one I do not own: **the website
being saved**. My server now sends it an HTTP request and depends on the answer.

The word for that role is **client**. A client is whatever initiates a request;
a server is whatever answers one. These are roles in a conversation, not types
of machine, and the same program can be both. Cairn's backend is a server when
the browser calls it, and a client when it calls a website. Recognising that a
backend is routinely a client of other systems is the shift this milestone
turns on.

Here is one complete save, with time running downward:

```mermaid
%% One save request, across four parties. Time flows downward.
sequenceDiagram
    participant B as Browser
    participant S as Cairn server
    participant W as The website
    participant D as Neon database

    B->>S: POST /api/links with the url string
    S->>S: Validate the string as an http or https URL
    S->>W: GET the page
    W-->>S: HTML, or an error status, or nothing
    S->>S: Scan for the title tag, or fall back to null
    S->>D: Insert the row with url and title
    D-->>S: The saved row
    S-->>B: 201 Created
    B->>S: GET /api/links
    S-->>B: The refreshed list
```

The third arrow is the whole milestone. Everything below it in this note exists
because that arrow points at someone else's computer.

---

## 3. The schema change

One field was added to the `Link` model:

```prisma
title String?
```

The `?` marks the field **optional** in Prisma, which becomes a **nullable**
column in Postgres and the type `string | null` in TypeScript.

### Why nullable, and why that made the change safe

A table is strict about shape: every row carries the same columns. So adding a
column to a table that already has rows raises a question. What value do the
old rows get?

- If the column is **required**, every existing row needs a value, and the
  database refuses the change until I invent one. I would be making up data for
  rows that predate the question.
- If the column is **optional**, the database has a built-in answer: nothing.
  The old rows are not touched.

**The rule worth carrying: adding a nullable column to an existing table is a
safe, non-destructive change. Adding a required one is not.** This is the first
thing to check about any schema change, mine or somebody else's.

### NULL is not an empty string

`NULL` is a distinct value meaning *no value here*. It is not `""` and it is not
`0`.

The difference is a difference in claims. `title = ""` asserts that this page's
title is the empty string. `title = NULL` admits that I do not have this page's
title. Those are different statements about the world, and only one of them is
true when a fetch fails.

### What I chose not to do

The alternative was to store the URL as the title whenever the fetch failed, so
that the column is never empty and no downstream code needs a null check.

I rejected it because it stores a lie. The column would claim to hold a page
title while holding something else, and nothing downstream could ever tell a
real title from a placeholder. That forecloses every future feature that depends
on knowing the difference: showing an "unavailable" label, offering a retry,
letting me type my own title.

**Keep absence honest in the data, and decide how to present it at the edge,
where the user is.**

The cost is real: every place in the code that touches a title carries a null
check, forever. TypeScript enforces it, which is why it declares
`title: string | null` rather than `title: string`.

---

## 4. CORS and the same-origin policy

**Why the server fetches the page and the browser never could.**

### How I met this

I put the fetch in `page.tsx` by mistake, which runs in the browser, and got:

```
TypeError: Failed to fetch
    at handleSave (app/page.tsx:30:32)
```

Moving the identical code into `route.ts`, which runs on the server, made it
work. Same function, same arguments, different machine.

### The mechanism

Browsers enforce a rule called the **same-origin policy**. JavaScript running on
a page may not *read* a response from a different origin unless that origin
explicitly grants permission. An origin is the combination of scheme, host and
port: `https://neon.com` and `https://www.prisma.io` are different origins, and
so is my own app.

The permission mechanism is a set of response headers called **CORS**,
Cross-Origin Resource Sharing. A site opts in by returning headers that name who
is allowed to read it. Ordinary websites do not grant this to arbitrary
strangers, so a browser attempting to read a random site's HTML is blocked
before it starts.

### Why the rule exists, and why servers are exempt

The policy protects **users**, not websites. A browser carries the user's
cookies and logged-in sessions and attaches them automatically to requests. If
any page could read any other origin's responses, a malicious page could quietly
read my bank account while I am logged in.

My server carries nobody's session. It has no cookies to leak, so there is
nothing to protect and the rule does not apply. **Servers talk to servers
freely.** This is not a loophole; it is the point.

### The diagnostic worth remembering

The browser deliberately refuses to say *why* the fetch failed, because "the
site blocked you" and "the site does not exist" are different facts about the
world, and leaking the difference would let any page probe the internet through
the user. So it returns a bare `TypeError: Failed to fetch` with no detail.

**A bare `Failed to fetch` in the browser, against a third-party domain, is
almost always CORS.**

---

## 5. The trust boundary

**Why validation had to go on the server.**

The URL check could have lived in `page.tsx`: look at the box, refuse to submit
if it does not look like a URL. That would work, and it would give instant
feedback without a round trip.

It is also worth nothing as a defence, because `page.tsx` is not the only route
to `route.ts`.

```mermaid
%% Two different callers reach the same handler: only the server side can enforce anything
flowchart LR
    subgraph User["The user's machine, which you do not control"]
        P["Your form in page.tsx"]
        X["curl, devtools, any script"]
    end
    subgraph Server["Your server, which you do control"]
        R["route.ts validation"]
        DB["Neon database"]
    end
    P --> R
    X --> R
    R --> DB
```

The route handler lives at a public web address. Anyone can send it a request
directly, without ever loading the page:

```bash
curl -X POST https://cairn-example.vercel.app/api/links -d '{"url": "Hello"}'
```

One person, one line, and the form never enters the picture.

### The principle

`page.tsx` runs on the user's machine. I wrote it, but I do not control it: the
user can edit it in devtools, disable JavaScript, or bypass it entirely as
above. **Code running on someone else's machine cannot enforce anything.**

`route.ts` runs on my server. Nobody can edit it, skip it, or reach the database
without passing through it.

The line where data crosses from a place I do not control into a place I do is
the **trust boundary**. For Cairn it sits exactly at the route handler, and
everything arriving there is unverified input from a stranger.

**Browser validation is for user experience. Server validation is for
correctness. The first is optional. The second never is.**

### Two habits that transfer

1. **Validate immediately past the boundary**, before the database and before
   any other work. Bad input should travel the shortest possible distance into
   the system.
2. **Define what you accept, not what you reject.** You cannot enumerate
   everything bad in the world. State the narrow shape allowed and refuse the
   rest by default. Cairn accepts absolute `http` and `https` URLs; everything
   else is out without my having had to think of it.

---

## 6. Validation versus reachability

Two questions that sound like one, and separating them is what made the design
simple.

| | Syntactic validation | Reachability |
|---|---|---|
| The question | Is this text shaped like a URL? | Does anything exist at that address? |
| About | The string | The world |
| Needs the network | No | Yes |
| Cost | Instant, free | Hundreds of milliseconds to seconds |
| Certainty | Total | Provisional |
| Stable over time | Yes | No, it can change minute to minute |

`Hello` fails the first question. `https://this-site-does-not-exist-9x7q.com`
passes the first and fails the second. `https://hello` passes the first and
almost certainly fails the second, and Cairn deliberately lets it through.

### Why this mattered in practice

**The second check was already being built.** The title fetch *is* a
reachability test. So Cairn does not have a separate existence check; it has one
fetch whose outcome is read two ways: did I get a title, and by implication, is
anything there.

### The ordering rule

**Cheap and certain checks run before expensive and uncertain ones.** Never
spend a network request to learn something a string inspection could have told
you.

### Why the syntax check uses the built-in parser

JavaScript ships a URL parser, the same one browsers use. `new URL(str)` either
returns a parsed object or throws. Using it rather than writing a regular
expression avoids reimplementing a standard badly.

It does accept URLs that are valid but are not web pages:

```ts
new URL('ftp://files.example.com')   // fine
new URL('javascript:alert(1)')        // fine
```

So the protocol is checked separately. The full check is: does it parse, and is
it web.

---

## 7. Failed request versus failed operation

**The trap inside `fetch`, met twice in one milestone, in both directions.**

### The concept

Two different failures, and `fetch` only treats one of them as an error.

- **The request failed.** The server could not be reached at all: no network, no
  such domain, connection refused, timed out. Nothing came back. `fetch`
  **throws**.
- **The operation failed.** The server was reached, understood the request
  perfectly, and said no. `400`, `404`, `403`, `500`. Something did come back.
  `fetch` **does not throw**, because from its point of view the exchange
  succeeded completely. It has no opinion about whether I liked the answer.

The verdict is on the response object:

```ts
res.ok        // true only for 2xx
res.status    // 400, 404, 500...
```

**Checking `res.ok` after every `fetch` is the default, not extra diligence.
Skipping it is a bug every time.**

### Where I hit it, first time: the browser ignoring my own server

After adding server-side validation, typing `Hello` made the link silently
vanish. No error, no message, nothing.

The server was returning `400` with a useful message in the body. The browser
code called `loadLinks()` unconditionally, refetched an unchanged list, and
never looked at the answer. **The server told the truth and nobody was
listening.**

### Where I hit it, second time: assuming a shape I did not author

After adding `if (!res.ok)` handling, an unreachable site produced a second
crash, this time in the browser:

```
SyntaxError: Failed to execute 'json' on 'Response': Unexpected end of JSON input
```

The server had returned `500`, the browser correctly saw `res.ok` was false, and
then called `res.json()`. A framework-generated `500` has an **empty body**.
There is no JSON in it, so the parse threw and the handler died mid-function.

**The principle: I wrote the `400` responses, so I know their shape. I did not
write the `500`, so I do not.** Deliberate failures come from my code in my
format. Accidental ones come from the framework, a proxy, a load balancer, or a
crash, in whatever format those produce. Assuming JSON is assuming the failure
is one I authored.

The fix is to treat parsing a response I did not write as itself fallible:

```ts
const data = await res.json().catch(() => null)
setError(data?.error ?? 'Something went wrong. Please try again.')
```

`?.` reads `error` only when `data` is not null. `??` supplies a fallback when
the left side is null or undefined. The user always sees something.

### The same lesson, one layer in

Out on the internet my server is a client of strangers. Inside the app, my
browser is a client of my server. **A server that crashes is, briefly, a
stranger.** The discipline is identical in both places.

---

## 8. Synchronous versus asynchronous

**The cost I chose to pay, deliberately.**

### The two designs

**Synchronous:** the save request does the work and waits for it. The user
clicks Save, the server validates, fetches the page, extracts the title, writes
the row, and only then answers. One request, one answer, the result complete
when it arrives.

**Asynchronous:** the save request writes the row immediately and hands the slow
work to something else that runs separately. The user gets an answer in
milliseconds, the row exists but is incomplete, and the title appears later.

### What asynchronous costs

Three new moving parts, none of which Cairn has:

1. A **worker**: something that runs the fetch outside the request.
2. A **state on the row**: `pending`, `done`, `failed`, so the system knows where
   each link is in the process.
3. A way for the **browser to learn the answer changed** without the user
   refreshing.

### The decision and the evidence

I built it synchronously. The measured cost, in the dev server logs:

| Request | Total | Application code |
|---------|-------|------------------|
| Rejected as invalid, no fetch | 34ms | 14ms |
| Saved `https://neon.com/`, fast day | 373ms | 360ms |
| Saved `https://neon.com/`, slow day | 1028ms | 1015ms |
| Saved a slower site | 2.4s | 2.3s |

A save got roughly seventy times slower than it was in Milestone 1, and the
variance between identical requests is larger than the whole Milestone 1
response time. That variance is the network, and it is not mine to control.

**Why synchronous anyway:** the async version solves a problem I had not yet
experienced. Building it first would mean three new components justified by a
prediction. Building the simple version and living with it turns the slowness
into something I have felt, and the fix then has evidence behind it.

The honest counterpoint: some of this code will be rewritten. That is cheap. The
understanding is not.

### What the synchronous choice forced into the UI

Because the wait is now visible, the interface has to represent it. A click with
no acknowledgement invites a second click, and a second click means a duplicate
row, so the visual feedback and the duplicate prevention are the same fix:

```ts
const [saving, setSaving] = useState(false)
```

Milestone 1 had two states and the gap between them was invisible. Now there is
a third, **in flight**, and it is long enough to see. **Any state a user can
observe has to be represented in the interface, or the interface is lying about
what the system is doing.**

### `finally`, and why the flag lives there

```ts
try {
  // ...
  if (!res.ok) { /* ... */ return }
  // ...
} catch {
  // ...
} finally {
  setSaving(false)
}
```

A `finally` block runs however the `try` is left: normal completion, a caught
error, or an early `return`. All three paths pass through it.

That is exactly what is needed, because `setSaving(false)` must run on every
exit. Placing it at the bottom of the `try` instead would let the early `return`
in the error branch skip it, leaving the button disabled forever after one bad
URL.

**Anything that must be undone regardless of outcome belongs in `finally`:**
loading flags, open files, held locks.

---

## 9. The complete save path

Every branch, including the four separate routes to a null title:

```mermaid
%% Every branch of the save path, and the four different routes to a null title
flowchart TD
    A["POST arrives with a url string"] --> B{"Parses as a URL?"}
    B -- No --> R1["Return 400 Bad Request"]
    B -- Yes --> C{"Protocol is http or https?"}
    C -- No --> R1
    C -- Yes --> D["Fetch the page, 5 second timeout"]
    D --> E{"Did fetch throw?"}
    E -- "Yes: unreachable, refused, timed out" --> N["title = null"]
    E -- No --> F{"Response ok, a 2xx status?"}
    F -- "No: 404, 403, 500" --> N
    F -- Yes --> G["Scan the HTML for a title tag"]
    G --> H{"Tag found?"}
    H -- No --> N
    H -- Yes --> T["title = the extracted text"]
    N --> S["Insert the row"]
    T --> S
    S --> R2["Return 201 Created"]
```

Two things this drawing makes obvious that prose hides.

**A bad URL never reaches the database. A bad *page* always does.** Those are
deliberately different outcomes, and they come from the validation-versus-
reachability split. A malformed string is the user's mistake and is refused. An
unreachable page is the internet's problem and is not the user's fault, so the
link is saved anyway.

**Four different situations converge on `title = null`.** Unreachable, non-2xx,
no title tag, and a timeout. The system cannot tell them apart afterwards,
which is a direct consequence of choosing a single nullable column over a status
field. That constraint is what decided the wording in the interface: see section
11.

### The failure categories, and which ones look the same to the code

| What happened | Example | `fetch` throws? | Outcome |
|---|---|---|---|
| Domain does not exist | `getaddrinfo ENOTFOUND` | Yes | title null, row saved |
| Connection refused | server down | Yes | title null, row saved |
| Server accepts then goes silent | hung request | Yes, after the timeout | title null, row saved |
| Server answers with an error | `404`, `403`, `500` | **No** | title null, row saved |
| Page has no title tag | rare but real | No | title null, row saved |

Row four is the one that catches people. It needs `res.ok`, not `try/catch`, and
without that guard Cairn would have scanned a 404 error page and stored
something like "Page not found" as the title of the user's article. A confident
lie, which is worse than nothing.

### The timeout

A server that accepts a connection and then never answers has no natural end. So
the limit is mine to impose:

```ts
AbortSignal.timeout(5000)
```

This produces a signal that fires after five seconds and makes the fetch throw,
joining the other failure paths. Five seconds is a judgement, not a standard:
long enough for a slow site on a bad day, short enough that a user will tolerate
the wait. Without it, the default is to wait indefinitely, holding the request,
the connection, and the user's frozen button.

---

## 10. The final code

### `app/api/links/route.ts`

```ts
export async function POST(request: Request) {
  const body = await request.json();

  // 1. Syntactic validation, at the trust boundary, before anything expensive
  let parsed: URL
  try {
    parsed = new URL(body.url)
  } catch {
    return NextResponse.json(
      { error: 'That does not look like a valid URL.' },
      { status: 400 }
    )
  }

  if (parsed.protocol !== 'http:' && parsed.protocol !== 'https:') {
    return NextResponse.json(
      { error: 'Only http and https links can be saved.' },
      { status: 400 }
    )
  }

  // 2. Reachability and title extraction. Every failure lands on null.
  let title: string | null = null

  try {
    const pageResponse = await fetch(parsed.href, {
      signal: AbortSignal.timeout(5000),
    })

    if (pageResponse.ok) {
      const html = await pageResponse.text()
      const match = html.match(/<title[^>]*>([\s\S]*?)<\/title>/i)
      title = match ? match[1].trim() : null
    }
  } catch {
    // unreachable, refused, or timed out: title stays null, the link is still saved
  }

  // 3. Store the normalised URL, not the raw input
  const link = await prisma.link.create({
    data: {
      url: parsed.href,
      title: title,
    },
  });

  return NextResponse.json(link, { status: 201 });
}
```

Three details in that file worth not losing.

**`title` is declared before the `try`.** Declaring it inside would put it out of
scope by the time Prisma needs it. The initial value `null` is what survives
every failure path.

**The empty `catch` is a decision, not an oversight**, which is why it carries a
comment saying so. An empty catch block is normally a bad smell because it
silently swallows problems. Here it encodes the product decision that an
unreachable page is not a reason to refuse the save.

**`url: parsed.href`, not `body.url`.** `new URL` normalises: it lowercases the
scheme and host and adds a trailing slash to a bare domain, so `https://neon.com`
becomes `https://neon.com/`. Storing the raw input meant Cairn fetched one string
and saved a different one, and could hold the same page three ways.
**Validate and store the same value, or you have validated something you did not
keep.**

### The title regex, and why a regex is correct here

```ts
html.match(/<title[^>]*>([\s\S]*?)<\/title>/i)
```

| Piece | Meaning |
|---|---|
| `<title` | those literal characters |
| `[^>]*` | any run of characters that are not `>`, so attributes are absorbed |
| `>` | closes the opening tag |
| `([\s\S]*?)` | the capture group: any character including newlines, as few as possible |
| `<\/title>` | the closing tag, with the slash escaped |
| `i` | case-insensitive, so `<TITLE>` matches too |

`match` returns `null` if nothing matched, or an array where `[0]` is the whole
match and `[1]` is the captured group.

**On the famous rule "do not parse HTML with regular expressions".** It is
correct, and knowing why tells you when it does not apply. HTML is a **tree**:
elements nested inside elements to arbitrary depth. A regex reads left to right
and matches shapes; it cannot count depth or remember which opening tag pairs
with which closing one. That is a mathematical limitation, not a matter of
writing a cleverer pattern.

But `<title>` contains plain text only by specification. No nesting is possible
inside it, and it appears once, in the head. So this is not parsing, it is
**scanning**: find two known markers and take what is between them. Regex is the
right tool for scanning.

**Reach for a parser when you need structure. Reach for a scan when you need one
delimited value.**

The alternative was an HTML parser library such as cheerio, which builds a real
tree in memory. I rejected it for now: a permanent dependency paid for one line
of value, and a full tree built from 400KB on every save.

**The known limitation I accepted:** a parser decodes HTML entities and the
regex does not. A title written as `Tips &amp; Tricks` will be stored with the
literal `&amp;` in it. Not yet observed on any page I have saved. If it shows up,
that is the evidence that justifies the parser.

### `app/page.tsx`, the save handler

```ts
async function handleSave() {
  if (saving) return
  setError(null)
  setSaving(true)

  try {
    const res = await fetch('/api/links', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url }),
    })

    if (!res.ok) {
      const data = await res.json().catch(() => null)
      setError(data?.error ?? 'Something went wrong. Please try again.')
      return
    }

    setUrl('')
    await fetchLinks()
  } catch {
    setError('Could not reach Cairn. Check your connection.')
  } finally {
    setSaving(false)
  }
}
```

`if (saving) return` is the real duplicate guard. The `disabled` attribute on the
button is the visible defence, but UI state can lag, so **never rely on a
disabled attribute alone to enforce a rule.**

The outer `try/catch` covers the case where `fetch` itself throws because my own
server is unreachable. Without it, that failure is an unhandled rejection and the
button silently does nothing.

### `app/page.tsx`, the type and the render

```ts
type Link = {
  id: number;
  url: string;
  createdAt: string;
  title: string | null;
};
```

Worth being precise about what this line does. TypeScript never runs; it inspects
the code before it ships and then disappears. This is not a check against the
database, it is **a claim made to the compiler** that rows of this shape come
back from the API. The compiler believes the claim and then holds me to it
everywhere a `Link` is used.

Which is why `string | null` matters. Having declared the title might be absent,
TypeScript refuses to let me use `link.title` anywhere that assumes a string. The
null check becomes tooling-enforced rather than something to remember.

And if the claim is a lie, nothing catches it. Writing `title: string` would let
a null be treated as a string right up until the user sees a blank row. **A type
is a promise about reality, not a verification of it.**

```tsx
<span>
  {link.title ?? <span className="text-gray-400 italic">Unavailable</span>}
  <span className="block text-xs text-gray-500">{link.url}</span>
</span>
```

---

## 11. Decisions made, and decisions deferred

### Decided

**Store the title once, at save time, rather than fetching it on every view.**
The title is **derived data**: a value not original to Cairn but copied from
somewhere else. Every piece of derived data forces the same question.

| | Store it once | Recompute every time |
|---|---|---|
| Read speed | Fast, it is a column | Slow, wait for the source |
| Freshness | Can go stale | Always current |
| Cost | Storage, cheap | Time and requests, not cheap |
| If the source dies | Still have the copy | Show nothing |

Storing wins here because the alternative is one outbound request per link on
every single page load, repeating work already done, any one of which can hang
the page. The vocabulary around this shifts (caching, denormalisation,
materialised views) but the trade-off never changes.

**No summary, no LLM.** A title is a fact sitting in a known, labelled place in
the document. Getting it out is a lookup, not a judgement. An LLM cannot browse,
so it would either need me to fetch the page first anyway, or it would invent a
plausible title from the words in the URL, which is guessing.

**The general test: an LLM is for tasks where the answer requires judgement and
does not already exist in a known location.** "What is this page's title" fails
both. "Summarise this article in one line" passes both, which is why the summary
is a Level 2 milestone.

**The label reads "Unavailable".** Four different situations produce a null
title, and the system cannot distinguish them. "Failed to reach" would be false
for a page that answered perfectly and simply has no title tag. "Unavailable" is
true in every case and claims nothing about the cause.

**The UI must not assert more than the data supports.** This is the same
discipline as choosing null over a fake title, applied one layer up.

**The URL stays visible beneath the title.** The URL is the only thing the user
can act on: read it, recognise the domain, open it. The title is a convenience
layered on top. Where the title is unavailable, the URL is the entire content of
the row, so it cannot disappear.

### Deferred, on purpose

**Periodic refresh of titles.** Considered and rejected for now, in two forms.

A scheduled version, running every couple of days whether or not anyone opens
Cairn, needs something that runs when the app is not being used. That is a new
kind of component, not a feature of the one that exists.

A lazy version, refreshing a link's title when someone opens Cairn and the
stored copy is older than some age, is genuinely better. It has names worth
knowing: **lazy revalidation**, and the age threshold is a **TTL**, time to live.
Nothing wakes up for nothing, and links nobody looks at cost nothing.

Its flaw is that it puts the expensive work back on the read path. Ten stale
links means opening Cairn fires ten outbound requests before the page settles,
which is the design rejected above, made rarer but not different in kind.

Both are parked because the problem is hypothetical. The content Cairn saves is
articles, blogs, and product pages, which have the most stable titles on the
internet. **The trigger to revisit is not the calendar. It is opening Cairn and
finding a title that lies.**

**Async title fetching.** See section 8. Deferred until the slowness is annoying
rather than merely measurable.

**An HTML parser for entity decoding.** See section 10. Deferred until a real
saved page shows a mangled title.

**A separate Neon development branch.** Not done. Every migration and every test
save in this milestone went against the production database, including
deliberately saving broken URLs. It worked, and it was the wrong way to work.
Two things were lost: the safety of not experimenting on live data, and the
lesson, since "migrate production, then deploy" was a no-op instead of a real
step with real care attached. To be fixed before Milestone 3.

---

## 12. Problems met

The record of what the build actually surfaced, as problem, principle, fix.

### Arbitrary text was saved as a link

**Problem.** Typing `Hello` saved a row whose url was `Hello`. Found by using the
app, not by reading the code.

**Principle.** Input arriving at a route handler is unverified, regardless of how
well-behaved the form in front of it is. See section 5.

**Fix.** `new URL()` inside a `try/catch` plus a protocol check, at the top of the
POST handler, returning `400` before anything else runs.

### Rejected saves vanished silently

**Problem.** After validation was added, `Hello` produced no error, no message,
and no change on screen. The link simply disappeared.

**Principle.** A failed request and a failed operation are different things, and
`fetch` only treats the first as an error. See section 7.

**Fix.** Check `res.ok`, read the error message from the body, hold it in React
state, render it, and `return` before clearing the input or refetching.

### The browser crashed when the server returned 500

**Problem.** An unreachable site made the server return `500` with an empty body,
and the browser's error handler crashed calling `res.json()` on it.

**Principle.** I know the shape of the failures I authored. I do not know the
shape of the ones the framework produces.

**Fix.** `res.json().catch(() => null)` with a generic fallback message, plus an
outer `try/catch` for the case where my own server cannot be reached at all.

### An unreachable site took down the whole save

**Problem.** Saving `https://this-site-does-not-exist-9x7q.com` produced
`getaddrinfo ENOTFOUND`, the handler died, the response was `500`, and the link
was not saved at all. A perfectly valid link, lost because a stranger's server
did not answer.

**Principle.** Any call to a machine I do not own can fail in ways that are not
my fault and not fixable by me. The question is never "how do I prevent this" but
"what should the system do when it happens."

**Fix.** Wrap the fetch in `try/catch`, guard on `pageResponse.ok`, impose a
five-second timeout, and let every failure path fall through to `title = null`
with the row saved regardless.

### Validation does not clean up old data

**Problem.** Rows containing `HelloWorld` and `YassineEnnassiri` were still in the
database after validation was added.

**Principle.** **Validation guards the door; it does not clean the house.** A new
rule applies to new writes only. Every constraint ever added arrives after some
amount of data written without it, and that data does not conform and will not
fix itself.

**Fix.** Deleted by hand, four rows in a personal learning database. The grown-up
version of this task is a **data migration**: a one-off script that finds
non-conforming rows and corrects or removes them.

### The fetch was written in the wrong file

**Problem.** `TypeError: Failed to fetch` when the page fetch was placed in
`page.tsx`.

**Principle.** Same-origin policy and CORS. See section 4.

**Fix.** Moved the identical code into `route.ts`.

### A real page's head is not laid out how I assumed

**Problem.** Printing the first 500 characters of `https://neon.com/` showed a
doctype, meta tags, and a pile of font preload links, and no title. The title
turned out to be at character 7,001, in a document 411,378 characters long.

**Principle.** A web page is a document written by a stranger and its internal
layout cannot be assumed. Find things by searching for them, never by position.

**Fix.** Used `indexOf` to locate the tag while debugging, then a regex scan in
the final code.

---

## 13. Interrogation still owed

The interrogation checklist is where Rule 2 lives, and four of its questions bite
on this code. They were not answered before merging. They are recorded here so
the debt is visible rather than forgotten.

1. **What happens when the external API fails?** Name every failure path in the
   POST handler and say what the user ends up with in each. Section 9 has the
   material; the point is to be able to say it without reading it.
2. **Should this operation be asynchronous?** 2.4 seconds was measured. Is that
   acceptable, and what specifically would make it unacceptable?
3. **What should be logged?** The `catch` block is empty. When a fetch fails in
   production tomorrow, nothing is recorded anywhere. Is that the right call?
4. **Is there a race condition?** What happens when two browser tabs save the
   same URL at the same moment?

---

## 14. What I can do now that I could not before

- Make an outbound HTTP request from a backend and treat the response as
  untrusted.
- Tell the difference between a request that failed and an operation that
  failed, in both directions, and handle each correctly.
- Recognise a trust boundary and put enforcement on the right side of it.
- Separate a question about a string from a question about the world, and order
  the checks by cost.
- Decide what a system should do when something outside it goes wrong, rather
  than assuming it will not.
- Read the timing line in a server log and know what it is telling me about where
  the time went.
