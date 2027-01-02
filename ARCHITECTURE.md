# Speaker Tracker — Architecture

How the pieces fit: the React SPA, one CloudFront distribution serving both the SPA and the API, the
Python Lambda functions, the layered backend, the email subsystem (SES, IMAP, a mail server the app
shares with the user's own mail client), and the CDK stacks that deploy it all.

Related documents: [DATABASE.md](DATABASE.md) (schema) · [OPERATIONS.md](OPERATIONS.md)
(deploying, alarms, runbooks) · [DECISIONS.md](DECISIONS.md) (why things are the way they are) ·
[CODING-GUIDELINES.md](CODING-GUIDELINES.md) · [diagrams/](diagrams/README.md).

**Contents** — [1. Request path](#1-request-path) · [2. Backend](#2-backend) ·
[3. API routes](#3-api-routes) · [4. Email](#4-email) · [5. Background work](#5-background-work) ·
[6. Infrastructure](#6-infrastructure) · [7. Frontend](#7-frontend) ·
[8. Testing and CI](#8-testing-and-ci)

---

## 1. Request path

The SPA and the API are **same-origin**: one CloudFront distribution serves both, so there is no
CORS and no environment-specific API URL baked into the frontend build.

```mermaid
flowchart TB
    subgraph Browser["Browser — React 18 SPA (Vite, Mantine)"]
        UI["Pages: Dashboard, Pipeline, Venues, Contacts, Emails,<br/>History, Follow-ups, Appointments, Templates, Targets, Talks, Settings"]
        RQ["TanStack Query<br/>cache + optimistic kanban mutations"]
        APICLIENT["api/client.ts — useApi()<br/>fetch('/api' + path)<br/>Bearer ID token + X-User-Timezone<br/>401 → sign-in redirect"]
        UI --> RQ --> APICLIENT
    end

    subgraph Auth["Cognito — production only"]
        COG["User pool + SPA client + Managed Login<br/>invite-only, 90-day refresh token"]
    end

    subgraph CFDIST["CloudFront — one distribution"]
        S3SPA["default behavior → S3 (OAC)<br/>SPA static assets"]
        APIB["/api/* behavior<br/>CloudFront Function strips /api"]
    end

    APIGW["API Gateway HTTP API<br/>86 explicit routes<br/>Cognito JWT authorizer in production"]

    subgraph Lambdas["ONE API function — Python 3.12, arm64, outside any VPC"]
        LH["app.py — APIGatewayHttpResolver<br/>handlers/*.py are Router modules"]
    end

    subgraph Backend["Layered backend — section 2"]
        CORE["core/ — pure domain logic"]
        REPO["repositories/ — raw SQL"]
        COMMON["common/ — db, auth, http, mail,<br/>imap, storage, scheduler, …"]
    end

    RDS[("MySQL 8.4 on RDS<br/>shared instance, own schema")]
    S3C[("S3 content bucket<br/>raw MIME, attachments, materials")]

    UI -->|"HTTPS static"| S3SPA
    Browser -->|"OIDC code flow"| COG
    APICLIENT -->|"/api/* · same origin · Bearer"| APIB
    APIB --> APIGW
    APIGW -->|"validates JWT (production)"| COG
    APIGW --> LH
    LH --> CORE
    LH --> REPO
    REPO --> COMMON
    COMMON -->|"IAM auth token · TLS"| RDS
    LH -->|"presigned PUT/GET, MIME"| S3C
```

Five more functions run outside the request path — the mail dispatcher and the poller it feeds, the
migration runner, and the two halves of follow-up reminders (§5).

**Key facts**

- **Same-origin.** The browser calls `/api/...`; a CloudFront Function strips the `/api` prefix
  before API Gateway sees it.
- **Functions run outside any VPC** and reach RDS over TLS with a short-lived **RDS IAM auth token**
  minted per connection: no password in transit and no ENI cold-start penalty, at the accepted cost of
  a 2–6 s TLS handshake on a cold start.
- **One function serves every API route**, through Powertools' `APIGatewayHttpResolver` with a
  `Router` per route group. Twenty separate functions would each cold-start, and each pay that
  handshake, independently; a single occasional user would hit it on nearly every action.
- **The database connection is reused at module scope**, which the single function makes possible.
  The per-request `SET time_zone` doubles as the liveness probe; on a lost connection the code
  reconnects **once** with a fresh token. `ping(reconnect=True)` is banned — it reconnects with the
  *expired* token stored on the connection.
- **Every session runs in strict `sql_mode`** (`common/db._SQL_MODE`), set by pymysql on every
  connect. The shared instance's parameter group is not strict and is not ours to change, so without
  this a value too long for its column would be silently cut in production while CI rejected it. Each
  new connection reads the mode back and logs `Opened RDS connection sql_mode=…`, or a WARNING if
  the server did not apply it.
- **Every data request sets the session time zone** from the `X-User-Timezone` header, so `NOW()` and
  every date bucket evaluate in the user's local time. `db.db_now_local` is the app's single source
  of "now", read from the same clock that writes every stored timestamp.
- **Authentication is at the gateway** in production (§1.1). Sandbox has no Cognito: its routes are
  open and a fixed development user is injected.

### 1.1 Where authentication happens

**The authorizer is on the gateway. `common/auth.py` is not an authorizer**, despite the name.

`api-stack.ts` builds an `HttpJwtAuthorizer` (Cognito issuer + app-client audience) and attaches it
**per route** from the `ROUTES` table's `authRequired` flag. API Gateway validates the JWT *before*
invoking anything: an unauthenticated request to a protected route is rejected with 401 by the
gateway and **never reaches the function**.

`common/auth.principal_from_event` reads claims the gateway has *already verified*
(`event["requestContext"]["authorizer"]["jwt"]["claims"]`). That is identity extraction, not
authentication: its `Unauthorized` on a missing `sub` is a misconfiguration guard. If it fires in
production, a route is missing its authorizer.

**Sandbox is open, deliberately.** It deploys no Cognito, so every route falls back to
`HttpNoneAuthorizer` and the function injects one of two built-in users, chosen by the `X-Dev-User`
header (the first when it is absent; an unknown value is a 400, never a fallback). The sidebar
selector or `?user=2` sets it per browser tab, so multi-user behaviour can be tried without accounts.
Production never reads the header. An open sandbox is acceptable only while it holds disposable data
and cannot send mail (§4.7). The guard against dev auth reaching production is at **import
time**:

```python
if _AUTH_MODE == "dev" and _ENV_TYPE != "sandbox":
    raise RuntimeError("AUTH_MODE=dev is only allowed when ENV_TYPE=sandbox")
```

A production function deployed with dev auth **fails its cold start** rather than serving anonymous
traffic, and both variables default to their production-safe values, so a *missing* `ENV_TYPE`
trips it too. `infra/cdk/test/authorizer.test.ts` asserts the route-level wiring.

**Send the ID token, not the access token.** `HttpJwtAuthorizer` validates `aud`; Cognito ID tokens
carry `aud = clientId`, access tokens do not. The failure mode is a blanket 401 with nothing in the
function's logs.

### 1.2 Errors and sessions

- **One error shape.** Handled and unhandled errors alike return `{"error": "<message>"}`. A
  catch-all maps unhandled exceptions to 500 after `logger.exception`, so API Gateway's own
  `{"message": "Internal Server Error"}` never reaches the SPA. Domain exceptions map explicitly
  (`NotFound` → 404, `Conflict` → 409, `InvalidInput` and any pydantic `ValidationError` → 400).
- **The SPA treats 401 as an auth event** and starts sign-in, preserving the intended path, instead
  of handing a raw `Response` to a page.
- **Every failed save and every failed load is visible.** Mutation errors show what failed, why, and
  a copyable request reference, and stay until dismissed; query errors render in place with *Try
  again* rather than as an empty state.
- **Session.** No full-screen login splash: the app lands on its normal shell with a *Sign in* link,
  and a deep link followed while signed out is restored after the redirect. The refresh token lasts
  90 days; `automaticSilentRenew` rolls the access token over with the refresh-token grant, and
  tokens live in `localStorage` so a browser restart stays signed in. Any script injected into the page
  could read them there; revisit that trade for mobile or a wider release.
- **Signing out ends Cognito's session too,** so the next person on a shared computer cannot get in
  without a password. The SPA takes its pages down, clears the loaded data and the saved sign-in, and
  goes to Cognito's `/logout`, which returns to the app. Its address comes from `/config.json`
  (`cognitoUrl`). Other open tabs start over when the saved sign-in is removed or becomes someone
  else's (`auth/OidcSession.tsx`).
- **Cognito is invite-only** (`selfSignUpEnabled: false`, administrator-created users,
  `removalPolicy: RETAIN`).

---

## 2. Backend

Three layers with dependencies pointing **inward**, plus a shared edge layer.

```mermaid
flowchart LR
    subgraph P["Presentation — handlers/"]
        H["parse · validate · authorize ownership<br/>call repositories and core<br/>map result/exception → response<br/>entry + exit logging"]
    end
    subgraph C["Core — core/ (pure, no I/O)"]
        C1["opportunities · outreach · follow_ups"]
        C2["email_headers · email_threading ·<br/>email_scope · imap_cursor"]
        C3["funnel · periods · research"]
    end
    subgraph D["Data"]
        R["repositories/ — raw SQL"]
        M["models/ — pydantic v2"]
    end
    subgraph CM["common/ — the edge"]
        DB["db · storage · secrets · aws"]
        IO["mail · mail_parse · imap · imap_poll · scheduler"]
        HTTP["http · auth · errors · tz · logger"]
    end

    H --> C1 & C2 & C3
    H --> R
    H --> M
    C1 & C2 & C3 --> M
    R --> M
    R --> DB
    H --> IO
    H --> HTTP
```

**The handler is the composition root.** It fetches what core needs from repositories, passes it to
core as **plain data**, and writes core's decision back through repositories. Core never sees a
repository, a connection or a client: `core/email_threading` receives parsed headers and candidate
rows and *returns a decision*; `common/imap` does the talking. That is what keeps `core/` testable
with no database and no mocks.

**Layer purity is enforced by ruff**, not review (§8): `core/` cannot import `boto3`, `pymysql`, the
HTTP framework or `os.environ`, and `common/` cannot import `core`, `repositories`, `handlers`,
`models` or `migrations`.

```
backend/src/
  app.py          resolver + include_router + the exception handler (HTTP composition root)
  api_handler.py  lambda_handler for the API function: entry/exit logging, metrics
  handlers/       one Router module per route group, the five other functions' entry points,
                  and edge helpers:
                    context.py    authenticate(): principal → connection → user upsert
                    params.py     path/query parsing: path_int (bad id → 404), query_choice,
                                  query_bool (only "true"/"false"; anything else → 400)
                    responses.py  detail-response composition, so no route imports a sibling
                    poll_queue.py  the polling messages: sending them, and marking who has one
                    mail_ingest.py  decides on one received message and saves it
                    mail_transport.py  how a user's email leaves: their mailbox, or simulated
                    app_email.py  the app's own email, through SES
                    user_deletion.py  closes, then erases, a user; run by scripts/delete_user.py
                    user_export.py  a ZIP of everything a user has; run by scripts/export_user.py
  core/           pure business logic
                    opportunities  status transitions, the closed_at predicate
                    outreach       outreach-kind inference
                    follow_ups     reminder schedule expressions
                    funnel · periods · research   ratios, period windows, research-readiness
                    email_headers  address parsing (address_list, address_domain, sender_domain,
                                   sender_address), subject and Message-ID normalization
                    email_threading  which thread a message joins
                    email_scope    whether a polled message enters the app at all
                    imap_cursor    where a poll starts reading; PollSummary
  repositories/   raw SQL, one module per aggregate
                    _ownership     owns_row + _OWNED_TABLES: "does this id belong to the caller?"
                    email_sends    outbound: the three-phase intent-first send
                    email_threads  thread reads, read/close/reopen, auto-close on gig close
                    email_matching inbound reads that feed the pure matcher
                    email_inbound  inbound write — idempotent ingest, reopen on reply
                    email_imports  the pending-import queue and its link actions
                    imap_cursors   per-folder poll watermarks
                    mailboxes      each user's connection, and who polls it when
                    user_data      every table, and whether deleting a user clears it
  models/         pydantic request/response models; limits.py holds the shared size caps
  migrations/     runner.py + forward-only .sql (DATABASE.md §6)
  common/         the edge
                    db         connection reuse, reconnect, strict sql_mode, transactions
                    storage    S3: presigned PUT/GET, upload_key, object reads and writes
                    mail       outbound MIME assembly + the SES call for the app's own email
                    mail_parse inbound parsing — headers for the poller, bodies for the thread view
                    imap       connection, auth, folder topology, Sent-folder APPEND
                    imap_poll  message-level operations: select, UID search, fetch, move
                    scheduler  EventBridge Scheduler put/delete
                    smtp       sending through a user's own mailbox
                    mail_providers  each supported provider's servers and limits
                    mailbox_login  tries both sign-ins before a mailbox is saved
                    mailbox_credentials  KMS encryption of each mailbox's password
                    logins     Cognito accounts: find, disable, delete (administration only)
                    http · auth · errors · tz · logger · aws
```

The email modules split reads from writes on both sides (`email_sends`/`email_threads` outbound,
`email_matching`/`email_inbound` inbound), and `common/mail` vs `mail_parse` and `common/imap` vs
`imap_poll` follow the same seam.

### 2.1 Cross-cutting rules

- **Ownership.** A foreign key checks that a referenced row exists, not that it belongs to the
  caller. Every write that references another row checks it with `_ownership.owns_row` (or a
  `validate_*` wrapper that raises 400), over an allow-list of the 11 owned, soft-deleted tables.
  `tests/test_ownership.py` compares that list with the schema, so a new owned table cannot be
  forgotten. A foreign id therefore behaves exactly like a missing one.
- **Request limits.** Every request-model string has a `max_length` equal to its column width, and
  every field writing a `TEXT` column is capped at `models/limits.MAX_TEXT_CHARS` (16,000).
  `tests/test_model_widths.py` checks the caps against the migrated schema. An email may have at most
  `MAX_RECIPIENTS` (50) To + Cc recipients, enforced on the model, so a reply-all derived from a large
  thread is covered too.
- **Uploads never pass through the API.** The server issues a presigned PUT for a key **it**
  chooses — `common/storage.upload_key(prefix, user_id, filename)` is the one place the
  `<prefix><user_id>/<uuid>/<filename>` layout is written — the browser PUTs straight to S3
  (`frontend/src/api/uploads.ts`), and the follow-up request carries only the key. The server
  re-reads size and type from S3 rather than trusting the client. The presigned PUT signs the
  `Content-Type`, so the browser must send exactly the type it was issued.
- **Mirrored rules.** Where the frontend repeats a backend rule (fee precision, the outreach-kind
  default, material size, …) both sides carry a "mirrored in" comment naming the other.
  [CODING-GUIDELINES.md](CODING-GUIDELINES.md) lists them.

**Response envelope**: bare JSON on success (each route names its own top-level keys, no `data`
wrapper), `{"error": "<message>"}` on failure.

**Exception handling is registered on `app`, never on a `Router`** — router-level propagation has
been version-dependent. A single catch-all delegates to `common/http.response_for_exception`, an
ordered `isinstance` map that also honours Powertools' own `ServiceError.status_code`, so an
unmatched route returns 404 rather than a false 500.

**Entry/exit logging wraps `app.resolve`** in `api_handler.lambda_handler`, not a middleware:
Powertools runs exception handlers outside the middleware chain, so a middleware never sees the
mapped status. The exit line logs the true status at a level that mirrors it (5xx ERROR, 4xx
WARNING, else INFO). `log_event` is never enabled — the raw event carries the JWT.

---

## 3. API routes

Every route is a **`Router` module inside the one API function**, registered in `app.py`. The
`ROUTES` table in `infra/cdk/lib/api-stack.ts` declares all **86** path/method pairs on the HTTP API.
In production every one of them carries the JWT authorizer.

**Routes are explicit, not `ANY /{proxy+}`:** the gateway itself rejects an unknown path, a wrong
method or, in production, a missing or invalid login, without running the Lambda.

| Router module | Routes |
|---|---|
| `catalogs.py` | GET `/catalogs` |
| `organizations.py` | GET/POST `/organizations`, GET/PUT/DELETE `/organizations/{id}` |
| `contacts.py` | GET/POST `/contacts`, GET/PUT/DELETE `/contacts/{id}` |
| `contact_organizations.py` | POST `/contacts/{id}/organizations`, PUT/DELETE `/contacts/{id}/organizations/{orgId}` |
| `opportunities.py` | GET/POST `/opportunities`, GET/PUT/DELETE `/opportunities/{id}`, PATCH `/opportunities/{id}/status`, PATCH `/opportunities/{id}/payment`, POST `/opportunities/{id}/close`, GET `/funnel` |
| `opportunity_contacts.py` | POST `/opportunities/{id}/contacts`, PUT/DELETE `/opportunities/{id}/contacts/{contactId}` |
| `opportunity_notes.py` | POST `/opportunities/{id}/notes`, DELETE `/opportunities/{id}/notes/{noteId}` — notes are read with the opportunity detail |
| `opportunity_responses.py` | PUT `/opportunities/{id}/responses/{responseType}` — sets a counter to a value, so a repeated click is idempotent; zero is the removal |
| `outreaches.py` | POST `/outreaches`, PATCH/DELETE `/outreaches/{id}`, GET `/contacts/{id}/outreaches`, GET `/contacts/{id}/timeline` — the patch takes no `contact_id`, since moving a touch between contacts would reopen its kind inference |
| `message_templates.py` | GET/POST `/templates`, GET/PUT/DELETE `/templates/{id}`, POST `/templates/{id}/duplicate` |
| `follow_ups.py` | GET/POST `/follow-ups`, PATCH/DELETE `/follow-ups/{id}` — marking done is `{"completed": true}` on the patch, so one code path reconciles the reminder schedule for every kind of change |
| `appointments.py` | GET/POST `/appointments`, PATCH/DELETE `/appointments/{id}` — `?scope=upcoming\|past\|all`, `?contact_id=` |
| `targets.py` | GET/PUT `/targets`, DELETE `/targets/{targetType}/{cadence}` |
| `dashboard.py` | GET `/dashboard` — `?week_of=YYYY-MM-DD` moves the **target tiles only**; every other section reports on now |
| `emails.py` | GET `/emails/threads` (`?include_closed=`), GET `/emails/threads/{id}`, POST `/emails/send`, POST `/emails/attachments` (presigned upload), POST `/emails/threads/{id}/replies`, POST `/emails/threads/{id}/read` \| `/close` \| `/reopen` — verbs, not a PATCH, because each is a distinct transition (closing a closed thread is a 404) |
| `email_imports.py` | GET `/emails/imports`, PUT `/emails/threads/{id}/contact`, PUT `/emails/threads/{id}/opportunity` — PUT because they set a property, so re-sending the same value succeeds |
| `image_senders.py` | GET/PUT/DELETE `/image-senders` — senders whose remote images load automatically |
| `mailbox.py` | GET/DELETE `/mailbox`, POST `/mailbox/app-password` — the caller's own mailbox, at most one, so no id. Connecting signs in to the provider first and saves nothing unless both receiving and sending work |
| `talks.py` | GET/POST `/talks`, GET/PUT/DELETE `/talks/{id}` |
| `materials.py` | GET/POST `/materials`, POST `/materials/upload-url`, PUT `/materials/{id}` (name, description and talk — a full replace), DELETE `/materials/{id}`, PUT `/materials/{id}/file` (replace the bytes, keeping id, name and talk), GET `/materials/{id}/url` (presigned GET; `?disposition=attachment` to download) |
| `signatures.py` | GET/POST `/signatures`, PUT/DELETE `/signatures/{id}`, GET `/signatures/default` |

**History has no handler.** It is closed opportunities — `GET /opportunities?closed=true`, and the
same detail route as any gig.

**The board payload is one flat list** that the SPA buckets by `current_status`, which keeps
optimistic-drag cache updates simple. Column order and labels come from `GET /funnel`, so no stage
name is hardcoded in the SPA.

**Boolean query parameters accept exactly `true` or `false`** (`params.query_bool`); anything else is
a 400 rather than silently read as false. The Pipeline *page* has a `closed=all` URL value of its
own, which it translates before calling the API.

**Duplicate detection is a query, not an endpoint**: the "this person may already exist" step is
`GET /contacts?q=`.

---

## 4. Email

The most involved part of the app. The user reads and writes their business mail in an ordinary mail
client over IMAP; the app works on **the same mailbox**, server-side, so the two stay in sync. The
mail client is a peer, not something the app reads through.

### 4.1 Topology

Each user connects **their own mailbox** in Settings, and no setting or permission names one for the
whole deployment. The provider is outside AWS; Google is the one supported so far. The app needs no
Google API or OAuth client, because both directions sign in with the address and a Google **app
password**. Google revokes an app password when the account password changes. The poller then finds its
sign-in refused, and the owner is asked to reconnect (§4.4).

- **Users' email** goes out over the provider's SMTP server, signed in as the user
  (`common/smtp.py`), and comes in over IMAP.
- **The app's own email**, meaning reminders and the notice that a mailbox needs reconnecting, goes
  through SES from a `no-reply@` address (`handlers/app_email.py`). Only the two functions that send it
  have permission to, and only as that address. The API has none, so a user's email can never fall back
  to a shared sender.

SES uses a **domain identity** verified with DKIM in the app's account in **us-east-1**, while the
functions run in us-west-2; the region is a client argument. CDK **references** the identity and never
creates it, because other senders on the domain depend on it. Its name and the `no-reply@` address live
in `infra/cdk/lib/config.ts`.

```mermaid
flowchart TB
    subgraph Out["Outbound — composer"]
        COMP["Composer / reply box (Tiptap)"]
        SEND["POST /emails/send · /replies"]
        MIME["common/mail.py<br/>raw MIME, minted Message-ID,<br/>In-Reply-To + References on reply"]
        SMTP["common/smtp.py<br/>the provider's SMTP server,<br/>signed in as the user"]
        APPEND["common/imap.py<br/>APPEND to the \\Sent folder,<br/>unless the provider files its own copy"]
    end

    subgraph Poll["Inbound — one run per mailbox, in parallel"]
        DISPATCH["mail-dispatch, every minute<br/>one message per connected mailbox"]
        QUEUE[["SQS mail-poll queue<br/>starts imap-poll, 5 runs at most"]]
        CUR["imap_folder_cursors<br/>check UIDVALIDITY"]
        FETCH["common/imap_poll.py<br/>UID search above the cursor<br/>headers first, then our messages in full<br/>Import · \\Sent · INBOX"]
        MATCH["core/email_threading (pure)<br/>header chain via email_matching<br/>(message_id OR external_message_id),<br/>fallback: sender + subject + window"]
        SCOPE{"in scope?"}
        DROP["ignored — never stored"]
        STORE["repositories/email_inbound<br/>raw MIME → S3, then the row<br/>idempotent on Message-ID · no outreach row"]
        MOVE["Import → Processed"]
    end

    BADGE["email_imports<br/>'N emails awaiting import'"]
    MBOX[("Mailbox<br/>mail client = peer IMAP client")]

    COMP --> SEND --> MIME --> SMTP --> MBOX
    MIME --> APPEND --> MBOX
    DISPATCH --> QUEUE --> CUR --> FETCH --> MATCH --> SCOPE
    MBOX -->|"IMAP"| FETCH
    SCOPE -->|"continues a thread · tracked contact · imported"| STORE
    SCOPE -->|"none of those"| DROP
    STORE -->|"Import only — after the row commits"| MOVE
    STORE --> BADGE
```

### 4.2 Outbound

A send first checks that the user has a mailbox that can send, and refuses with **409** if not, before
writing anything. It then writes a **pending** row, sends, and confirms (§5.2 explains why). The minted
`Message-ID` is derived from a client **idempotency key** held constant for the life of a draft, so a
retry after an ambiguous failure hits `UNIQUE(user_id, message_id)` and returns **409** instead of
sending twice. Google keeps that header. A provider that replaces it, as SES did for messages sent before
users had their own mailboxes, needs both ids stored ([DATABASE.md](DATABASE.md#email_messages)), and
replies are matched against either.

The Message-ID's domain and the inline-image Content-IDs both use the sender's domain
(`core.email_headers.sender_domain`); a sender address with no domain fails before anything is
written. The envelope uses bare, de-duplicated addresses while the headers keep display names, so
someone in both To and Cc gets one copy. If the provider refuses some addresses, everyone else is still
sent the message and the composer names the ones refused.

Google files its own copy of a sent message. For a provider that does not, the message is appended to
the mailbox's Sent folder — discovered by its
`\Sent` SPECIAL-USE flag, never assumed by name — so it shows in the user's mail client.

An email attachment is **a copy of the bytes, never a link**: a library material attached to a
message is copied into the MIME, so replacing the material later never changes mail already sent.

### 4.3 Inbound — the poller

**Each mailbox is polled by its own run, in parallel,** so one that is slow or failing holds up nobody
else. Every minute `mail-dispatch` (`handlers/poll_dispatch.py`) puts one message in an SQS queue for
each connected mailbox, and each message starts one `imap-poll` run. The message carries ids and a time,
never an address or a credential. With no mailbox connected, nothing is queued.

- **At most five runs at once** (`MAX_POLLS_AT_ONCE` in `infra/cdk/lib/mail-polling.ts`), to protect the
  shared database from too many connections.
- **One message waits per mailbox.** The dispatcher marks a mailbox before it sends the message, and skips
  it while the mark lasts. Without that, a queue that fell behind would fill with repeats.
- **One run polls a mailbox at a time.** SQS can deliver a message twice, so a run first claims the
  mailbox with one conditional update, and stops if it cannot. The claim outlasts the function's time
  limit, so a run that crashed blocks its mailbox for under three minutes.
- **Nothing is redelivered.** A message expires after 5 minutes, and the next minute's message is the
  retry, so there is no dead-letter queue.
- **A backlog drains in short turns.** A run starts no new message after 20 seconds. If mail is left and it
  got somewhere, the mailbox goes to the back of the queue at once. If it got nowhere it waits for the next
  minute, so a stuck message cannot loop. Import, Sent and INBOX share the time, and each gets at least one
  message.
- **A user can reconnect or disconnect during a run.** Each of those raises the mailbox's `generation`, and
  every save first checks that it has not changed, so an old run cannot write over a new connection.

**Scope: two consented surfaces, never the whole mailbox.** (a) correspondence with a tracked
contact, matched on the `(user_id, email)` index, or continuing a thread the app already has; (b)
messages the user explicitly moved into the mailbox folder `Speaker Tracker/Import`. Everything
else is ignored at the poller, not filtered later. The thread match runs *before* the scope check,
because continuing a known conversation is itself grounds to ingest — that is how a reply from
someone who is not yet a contact still lands.

**Importing an unknown sender.** In the mail client, the user drags a message into
`Speaker Tracker/Import`. The poller stores it with no contact or gig, moves it to
`Speaker Tracker/Processed` (never polled), and the app shows *"N emails awaiting import"*, which
opens *Add contact* prefilled from the sender. A folder **move** rather than a forward keeps the
original message byte-for-byte, so its `Message-ID` survives and the reply threads correctly at the
other end.

**Folders are created by the app, never typed.** On every poll the poller lists, and if missing
creates **and subscribes**, `Speaker Tracker/Import` and `Speaker Tracker/Processed` — an
unsubscribed folder may not appear in the mail client, which looks exactly like a folder that was
never created. It does the same for `Speaker Tracker` itself, because Gmail allows the two without a
parent and Thunderbird then hides them; if a server refuses the parent, that is logged and polling
goes on.

**Ordering that is not interchangeable.** An imported message is ingested and committed *before* it
is moved out of Import; moving first would file it into Processed, which nothing reads, with no row
behind it.

**Non-negotiables for a one-minute interval:**

- A **per-folder cursor** (`imap_folder_cursors`), with `UIDVALIDITY` checked and the cursor reset if
  it changed — stale UIDs either re-import everything or skip mail forever. **A folder's first poll only
  records where new mail begins,** so nothing older is imported. Positions are kept when the same address
  reconnects, so mail that arrived meanwhile is picked up, and dropped when the address changes. Neither
  check can detect the same address moving to a mail host that reports the same `UIDVALIDITY`; that needs
  a manual reset ([OPERATIONS.md §4](OPERATIONS.md#4-common-tasks)).
- **Idempotent ingest**: `UNIQUE(user_id, message_id)` makes a re-delivered or re-imported message a
  duplicate, not a second row, and raw MIME is written to S3 *before* the row, so a row never points
  at a missing object. This, not the claim, is what makes a repeated poll harmless.
- **Headers first.** Headers are read 50 messages at a time, and the rest of a message is downloaded only
  if it belongs in the app, one message at a time. Most mail in an ordinary inbox does not.
- The credential is read and decrypted by each run and never kept, and every path **logs out** in a
  `finally` — the mail server caps simultaneous connections per mailbox and the user's own client
  already holds some.
- A poll looks at no more than 200 messages per folder (`MAX_UIDS_PER_POLL`) and leaves the rest to later
  polls.

### 4.4 Poller failure modes

The project's worst failure is a poller that keeps running, finds nothing, and stops threading mail
with no error anywhere. Failures are separated **by type**, not by log text, and each goes to whoever can
fix it:

| Failure | Handling | Who is told |
|---|---|---|
| **Sign-in refused** (`ImapAuthError`) | The run ends normally and the refusal is counted. After 10 in a row, about ten minutes, the mailbox is marked `needs_reconnect` and polling it stops | Its owner, in the app and by one email |
| **Two or more mailboxes being refused at once** | The same for each | The administrator too: `mailboxes-refused` alarm, since the cause is probably not the owners |
| **Mail server unreachable** — no connection, a timeout, or a login rejected as temporary (`[UNAVAILABLE]` and the other `TRANSIENT_LOGIN_CODES`) | Logged at WARNING with a `poll_stuck` key; the mailbox waits for the next minute. Never counted as a refusal | The administrator, after ~15 minutes of steady failure: `imap-poll-stuck` |
| **One message or folder keeps failing** — a message that will not ingest or move, a folder that will not open | Logged at ERROR with the same key; that folder's cursor holds so the message is retried, while the other folders carry on | The same alarm |
| **Our own side fails** — the database, KMS, or a run out of time | The invocation fails. Never counted as a refusal | The administrator, within minutes: `imap-poll-failures` |

**An unrecognised login rejection counts as a refusal.** Some clear up by themselves, which is why one is
not enough to stop a mailbox. Treating them as harmless could leave a mailbox silently unread.

**The dispatcher is watched too,** because if it stops, nothing else reports anything: it has alarms for
failing, running slowly and not starting at all. Two more cover mail that waits too long to be polled and a
mailbox that never catches up (§6.2).

**A stuck message jams its folder deliberately.** Skipping it would lose mail silently; holding it
means no later mail in that folder is processed until someone looks, which is why it alarms. The
same rule covers the IMAP `MOVE` fallback: on a server without `MOVE`, the poller copies, flags
`\Deleted` and expunges, and a copy or flag that fails raises, so the cursor holds and the move is
retried rather than leaving the original behind in Import. What to do when an alarm fires is in
[OPERATIONS.md](OPERATIONS.md).

### 4.5 Threads

- **Threading uses RFC 5322 headers only** — `Message-ID`, `In-Reply-To`, `References` — with a
  guarded fallback on sender + normalized subject + time window when a client breaks the chain.
  Microsoft's proprietary `Thread-Index` is not used.
- **Thread state** is *sent* or *received* (who wrote last) plus *unread* (received after it was last
  opened). There is no *replied* state: nothing in the data distinguishes a reply that answers from
  one that does not.
- **Closing.** The user can close a thread ("no reply needed"), and a thread closes automatically
  when its gig moves from open to closed — only on that transition, so a thread the user reopened is
  not re-closed by a later edit to the gig. **An inbound reply reopens a closed thread** when it is
  the thread's newest message, so a reply is never buried.
- **The inbox lists open threads**; *Show closed* (`?closed=all`) includes closed ones, and searching
  or filtering by contact always includes them, so history is never more than a search away.
- **Received mail is sanitized and contained.** Bodies are rebuilt from the stored MIME and rendered
  through DOMPurify inside their own card; links open in a new tab without a referrer; inline images
  are kept except SVG. **Remote images are held back** — loading one tells the sender the message
  was opened, when, and from where — until the user allows them for one message or always for that
  sender (`image_trusted_senders`, keyed by full address).

### 4.6 Mailbox credentials

A user connects a mailbox in Settings with its address and an app password. The app signs in to both of
the provider's servers first, and saves nothing unless receiving and sending both work. An address can be
connected to one account at a time.

Each mailbox's app password is stored on its row in `mailboxes`, encrypted with a KMS key that only the
API and the poller may use (`common/mailbox_credentials.py`). The user's id is bound into the
encryption, so one user's value cannot be decrypted as another's, and a copy of the database alone
reveals nothing. Disconnecting erases it and keeps the threads. If the key were lost, every user would have
to reconnect, so production keeps it even if the stack is deleted.

The Messaging stack still holds the secret of the single shared mailbox that earlier releases used.
Nothing reads it; it is kept so that a release can be rolled back.

---

### 4.7 Simulated mail in sandbox

`handlers/emails._deliver` owns the order of a send and calls a transport
(`handlers/mail_transport.py`) for the steps that touch the outside world. Production's sends through
the user's mailbox. Sandbox's (`MAIL_MODE=simulated`) normally sends nothing: a message to the other
sandbox user is handed to `handlers/mail_ingest.ingest_one`, the same function that files real inbound
mail, so matching, threading and storage are exercised for real.

- The two mailboxes use the reserved `.test` domain. Adding `+import` to the mailbox name delivers as
  if the message had been dragged into the Import folder. Any other address is recorded as sent and
  goes nowhere.
- As with real mail, a message from someone who is not a contact and matches no thread is skipped.
- **A sandbox user who connects a mailbox really sends through it,** so that path can be tried before
  production. Every recipient must be on the list in `infra/cdk/lib/config.ts` (`sandboxRecipients`), or
  the whole email is refused before anything is saved; an empty list allows nobody. The code enforces
  this, because IAM has no say over another company's mail server. A mailbox that needs reconnecting is
  refused, not simulated, and disconnecting it goes back to simulated mail.
- **Permissions limit what still goes out through SES.** Reminders and reconnect notices are really sent,
  so that path can be tried, but IAM allows only the ops address as recipient
  (`infra/cdk/test/simulated-mail.test.ts`).
- `MAIL_MODE=simulated` outside sandbox fails the cold start, and the stack refuses it for production.

## 5. Background work

| Trigger | Function | Purpose |
|---|---|---|
| EventBridge rule, `rate(1 minute)` | `mail-dispatch` | Queue each connected mailbox for polling; email owners who must reconnect; flag mailboxes refused or falling behind (§4.3) |
| SQS (the `mail-poll` queue) | `imap-poll` | Poll one mailbox: reply threading and imports (§4.3) |
| EventBridge Scheduler, one-shot `at()` per follow-up | `followup-notify` | The due-date reminder email |
| SQS (the reminders' dead-letter queue) | `followup-failed` | Record and alarm on a reminder that gave up |
| CDK `Trigger`, during each deploy | `migrate` | Apply pending migrations; a failure fails the deploy |

**Both environments poll, but only the mailboxes connected there.** Never connect one mailbox in both. The
two would race over its Import folder, and a dragged message would land in one database at random. Nothing
prevents it, because each environment sees only its own database.

### 5.1 Follow-up reminders

```
EventBridge Scheduler ──invoke──> followup-notify ──> SES          (no database)
        │                               │
        │                   5 attempts over 2 hours
        │                               ↓
        └──────────────> <app>-<env>-followup-failures (SQS)
                                        ↓
                         followup-failed ──> follow_ups.reminder_failed_at
                                        ↓
                    alarm on this function's invocations ──> SNS ──> email
```

- **One schedule per follow-up**, named deterministically `followup-<id>` (`common/scheduler.py`), so
  create, update and delete need no state read-back; a missing schedule on cancel is ignored,
  because a one-shot schedule may already have fired and self-deleted.
- **Local time, no UTC arithmetic.** The schedule expression is the user's wall-clock time with
  their IANA zone in `ScheduleExpressionTimezone`.
- **`followup-notify` never touches the database.** Everything the email needs travels in the
  schedule payload, so editing a follow-up cancels and recreates its schedule. The reminder is
  **one email**; it does not complete the follow-up, which stays pending until the user marks it
  done.
- **The retry budget is 5 attempts over 2 hours**, not EventBridge's default of 185 over a day: a
  morning nudge delivered after lunch has missed its purpose, and 185 attempts against a bad address
  hurt the sending reputation.
- **The queue is a dead-letter destination only** — nothing feeds it on the happy path, hence the
  name `-followup-failures`. `followup-failed` sets `reminder_failed_at`, so the app shows *reminder
  didn't send* on the follow-up; it is the only part of the reminder path with database access.
- **The alarm watches the consumer's invocations, not queue depth.** A message consumed within
  seconds may never be visible at an alarm evaluation; an invocation *means* a reminder failed.
- `common/scheduler.py` **no-ops with a WARNING** when its environment variables are missing, so the
  API keeps working if the scheduler resources are absent.

### 5.2 Dual writes we accept

Three operations commit to the database **and** to something outside it. None is atomic:

| # | The pair | If the second half fails | Mitigation |
|---|---|---|---|
| 1 | `follow_ups` row → EventBridge schedule | Row exists, no reminder will fire | Logged at WARNING |
| 2 | `email_messages` row → sending the message | Depends on how it fails (below) | Intent-then-confirm, compensation only when nothing can have gone out, a client idempotency key |
| 3 | Sending the message → the rider's `follow_ups` row | Email sent, no reminder set | Logged; the send still succeeds |

**#2 in full** (`handlers/emails._deliver`):

| Outcome | Result |
|---|---|
| Refused, or no contact made before the message itself | Pending row discarded, error returned — nothing sent, nothing recorded |
| Sent, then the confirm write fails | Row stays pending, logged loudly — recorded but unconfirmed |
| **Ambiguous** — contact lost while handing over the message | Pending row **kept**, logged at ERROR — delivery unknown |

`common/smtp.py` tells them apart: `SmtpOutcomeUnknownError` is deliberately not an `SmtpError`, so
code that handles a clean failure cannot catch it by accident. Discarding the row then would erase the
only record of a message that may already be in someone's inbox.

**The rule everywhere else: the database commits first, the outside effect second.** A missing side
effect is quiet and fixable by hand; a side effect with no row behind it is actively wrong — a
reminder about a follow-up that does not exist, or a schedule nobody can cancel.

**A general fix is not worth it here.** A transactional outbox would make all three reliable at the
cost of a dispatcher, at-least-once delivery and idempotent consumers. For a few users, whose worst
case is one reminder not set on a day they can see the email in the thread anyway, that is more
machinery than the failure justifies. More users, or reminders that chase money, would change that.

---

## 6. Infrastructure

One TypeScript CDK app (`infra/cdk`), parameterized per environment in `lib/config.ts`. Stacks
reference each other's constructs directly — no SSM plumbing between our own stacks. The shared RDS
instance is **referenced** from SSM parameters its owning project publishes, never constructed here.

```mermaid
flowchart TB
    SHARED["Shared database coordinates<br/>(SSM parameters, read at synth)"]
    AUTH["&lt;env&gt;-Auth<br/>Cognito pool, client, Managed Login"]
    CERT["&lt;env&gt;-Cert (us-east-1)<br/>ACM certificate"]
    MSG["&lt;env&gt;-Messaging<br/>unused secret, kept for rollback"]
    API["&lt;env&gt;-Api<br/>HTTP API · 6 functions · content bucket<br/>mail polling queue + rule · mailbox KMS key<br/>Scheduler group + role · reminder DLQ<br/>ops topic + alarms · migrate Trigger"]
    FE["&lt;env&gt;-Frontend<br/>S3 · CloudFront + 2 functions · DNS alias"]

    SHARED -->|"SSM lookup"| API
    AUTH -->|"user pool + client"| API
    AUTH -->|"pool + client for /config.json"| FE
    CERT -->|"certificate, cross-region"| FE
    API -->|"HTTP API as the /api/* origin"| FE
```

`Messaging` imports and exports nothing, and nothing reads its secret any more (§4.6).

**Stack ids are `<app>-<env>-<Role>`** (for example `speaker-tracker-prod-Api`). Sandbox deploys
three stacks; production adds `Auth` and `Cert`.

| Stack | Region | Contents | Environments |
|---|---|---|---|
| `Auth` | us-west-2 | Cognito user pool (Essentials plan, invite-only), SPA client, Managed Login branding | production |
| `Cert` | **us-east-1** | ACM certificate for the app's domain (CloudFront requires us-east-1), DNS-validated | production |
| `Messaging` | us-west-2 | The secret of an earlier release's shared mailbox, unused (§4.6) | both |
| `Api` | us-west-2 | HTTP API + JWT authorizer (production), the six functions, the content bucket, the 1-minute dispatch rule and the polling queue, the KMS key for mailbox credentials, the Scheduler group and its invoke role, the reminder dead-letter queue, the ops SNS topic and its alarms, the migrate `Trigger` | both |
| `Frontend` | us-west-2 | Private SPA bucket (OAC), CloudFront with the S3 and `/api/*` origins and two CloudFront Functions, `/config.json`, the DNS alias (production) | both |

**Sandbox** deploys no Cognito, certificate or DNS record: it serves from the default
`*.cloudfront.net` domain with an open gateway (`ENV_TYPE=sandbox`, `AUTH_MODE=dev`) and simulated mail
(`MAIL_MODE=simulated`, §4.7). It polls like production, but usually has no mailbox connected.

Deploy commands, ordering and post-deploy checks are in [OPERATIONS.md](OPERATIONS.md). **`Api` and
`Frontend` deploy together** — §6.3 explains why.

### 6.1 Functions

| Function | Memory | Timeout | Reserved concurrency | Trigger |
|---|---|---|---|---|
| `api` | 1024 MB | 15 s | 15 in production, none in sandbox | API Gateway |
| `migrate` | 512 MB | 300 s | 1 in production, none in sandbox | CDK `Trigger` on deploy |
| `mail-dispatch` | 512 MB | 55 s | none | EventBridge rule, every minute |
| `imap-poll` | 512 MB | 120 s | none; its queue starts at most 5 at once | SQS, batch size 1 |
| `followup-notify` | 256 MB | 30 s | none | EventBridge Scheduler |
| `followup-failed` | 512 MB | 30 s | none | SQS, batch size 1 |

All are Python 3.12 on arm64, built from one backend bundle, each with its own log group.
1024 MB for the API is deliberate: CPU scales with memory, so imports and pydantic run roughly twice as
fast as at 512 MB for about the same cost. Its reserved concurrency bounds connections to the shared
micro instance. It was 5 until two people using the app at once reached it: a page sends several
requests together, and AWS refuses any over the limit. An infrastructure test keeps production's total
within its share of the database's connections. The 15 s timeout stays under API Gateway's 30 s
integration limit, so the function's own timeout is the one that reports. No provisioned concurrency — it is not worth paying to
save a few users a cold start.

### 6.2 Alarms

All of them publish to **one** SNS topic, `<app>-<env>-ops-alerts`, with an email subscription. One
topic on purpose: a confirmed subscription is the only thing between an alarm and a person, and each
extra topic is another confirmation link that someone must remember to click. They go to the site's
administrator, because none is about something a user can fix.

| Alarm | Watches | Fires on |
|---|---|---|
| `imap-poll-failures` | Lambda `Errors` on the poller | any error in 5 minutes: our side, never a refused password |
| `imap-poll-stuck` | log lines with a `poll_stuck` key | ≥ 3 in each of 3 consecutive 5-minute periods |
| `mail-poll-waiting` | age of the oldest message in the polling queue, while any is waiting | ≥ 3 minutes, for 2 minutes running |
| `mail-dispatch-failures` | Lambda `Errors` on the dispatcher | 2 in 5 minutes |
| `mail-dispatch-stopped` | invocations of the dispatcher | none for 15 minutes |
| `mail-dispatch-slow` | the dispatcher's duration | ≥ 45 s, 3 minutes running (it is stopped at 55 s) |
| `mailboxes-refused` | the dispatcher's `mailboxes_refused` log key | 2 or more mailboxes, each refused 3 times or more in a row |
| `mailboxes-behind` | the dispatcher's `mailboxes_behind` log key | a mailbox with mail left over after every poll for 30 minutes |
| `followup-failures` | invocations of `followup-failed` | any invocation in 5 minutes |
| `lambda-concurrency` *(production only)* | simultaneous Lambda runs in the whole account and region | ≥ 70% of the account's limit |
| `lambda-throttles` *(production only)* | Lambda runs refused in the whole account and region | any in a minute |

- **Missing data is not a failure,** except for `mail-dispatch-stopped`, where silence is the failure.
- **The last two cover every app in the account,** so one environment creates them (`accountConcurrency` in
  `config.ts`); two copies would report everything twice.
- **Log-based alarms match a key, not the wording,** so rewording a line cannot disarm one. Their metric
  names (`SpeakerTracker/ImapPoll`, `<name>-<env>`) carry the environment because both share an account
  and region.
- Each description says what to check, and [OPERATIONS.md §3](OPERATIONS.md#3-alarms) has the full steps.

### 6.3 CDK details that are easy to get wrong

- **Do not use `Distribution.errorResponses` for the SPA fallback.** It is distribution-wide, so a
  `403 → /index.html` mapping would also turn the API's real 401s and 404s into an HTML page with
  status 200, and the SPA's 401 handling would never fire. A CloudFront Function on the **default
  behavior only** rewrites extension-less paths to `/index.html`; a second one strips `/api` on the
  API behavior. Both are plain `.js` files with their own tests.
- **Host header.** `/api/*` uses `OriginRequestPolicy.ALL_VIEWER_EXCEPT_HOST_HEADER`, forwarding
  `Authorization` and `X-User-Timezone` while letting API Gateway see its own hostname, paired with
  `CACHING_DISABLED`.
- **`Api` and `Frontend` deploy together.** The Frontend's `/api/*` origin is the Api stack's HTTP
  API. `cdk.json` deliberately sets `defaultCrossStackReferences` to **strong** (`Fn::ImportValue`):
  with the recommended weak references the consumer's template never changes when the producer's
  output does, and a recreated API left CloudFront pointing at a deleted gateway while every deploy
  reported success. `test/cross-stack-refs.test.ts` guards it.
- **Hosted zone by attributes, not `fromLookup`.** With no context lookups, `cdk synth` needs no AWS
  credentials, which is what lets the CI infra job run.
- **Lambda resource-policy size.** Integrations use `scopePermissionToRoute: false` — one
  API-scoped permission instead of one per route, which overflowed the 20 KB resource-policy limit at
  58 routes. A test guards the size.
- **Managed Login, not the classic Hosted UI.** It needs the Essentials plan and an explicit
  `CfnManagedLoginBranding` resource; without branding the sign-in page can render unstyled.

### 6.4 Observability and configuration

- **Logs.** Structured JSON (Powertools Logger) everywhere, with a correlation id on every request and
  paired entry/exit lines carrying `duration_ms`. Secrets and raw events are never logged.
- **Metrics.** Powertools Metrics (CloudWatch EMF, namespace `SpeakerTracker`) on the API handler,
  including a cold-start metric. EMF writes metrics as log lines — no added latency, no
  `PutMetricData`.
- **Tracing** is wired but disabled (`POWERTOOLS_TRACE_DISABLED=true`); turn it on per environment
  when investigating.
- **Configuration vs secrets.** All configuration is environment variables resolved at deploy time. The
  only secrets are users' mailbox passwords, encrypted in the database (§4.6). The app's own email needs
  no credential — SES is IAM-authorized.

---

## 7. Frontend

```
frontend/src/
  pages/        one per route
  components/   AppShell, the *FormModal family, EmailComposer, AttachmentPicker,
                FollowUpRiderFields, QueryError and MutationErrorMessage (FormError), SafeHtml,
                the detail cards
  api/          client.ts (useApi) + one hook module per resource; uploads.ts (presigned upload)
  auth/         session seam + its two implementations (development, OIDC), runtime config
                (/config.json), deep-link restore
  urlFilters.ts useFilterParams — every list page keeps its filters in the query string
  dates.ts      date parsing/formatting; format.ts money
  emailHtml.ts  sanitizing (received mail, Markdown previews); markdown.ts parse only
  fileNames.ts  name split for the materials form; the file-kind badge
  changelog.ts  reads, checks and stamps CHANGELOG.md — for the version-history modal, the
                release script (frontend/scripts/release.ts) and the guard test
```

| Path | Page |
|---|---|
| `/` | Dashboard — target tiles, funnel, money, Needs attention, Coming up, Follow-ups due |
| `/pipeline` | Kanban board (dnd-kit) |
| `/pipeline/{id}` | Opportunity detail — fields, contacts, notes, lifecycle, response counters |
| `/venues`, `/venues/{id}` | Organizations, with the research panel |
| `/contacts`, `/contacts/{id}` | Contacts, with affiliations, activity timeline, follow-ups and appointments |
| `/emails`, `/emails/{threadId}` | Inbox and thread view with inline reply; signature settings |
| `/history` | Closed gigs — a closed gig opens at `/pipeline/{id}` like any other |
| `/follow-ups` | Reminders, including completed ones |
| `/appointments` | Logged meetings; upcoming and past |
| `/templates`, `/targets`, `/talks` | Message templates, targets, talks and materials |
| `/settings` | The user's own mailbox: connect, reconnect or disconnect it |
| `/privacy` | What the app stores, reads, keeps and shares. A change to how user data is handled must update it |
| `/help` | The user guide |

`/privacy` and `/help` are outside `AppShell` (they use `PublicPage`), so they open without signing in. The
sidebar's Help menu links to both, signed in or not, and holds the feedback email and the version history.

**TanStack Query owns server state.** The optimistic kanban drag (move card → `PATCH
/opportunities/{id}/status` → roll back on failure) is why it is not optional. Mutations invalidate
by each resource's key factory, never by string literal, so a renamed key cannot silently stop a
refresh. Window-focus refetching is off, so every write must invalidate what it changes.

**Server-owned ordering.** Stage order, labels and funnel composition come from `/catalogs` and
`/funnel`; the frontend never hardcodes a stage name.

**The user guide is built in, and checked against the app.** `frontend/USER-GUIDE.md` is imported the same
way as the version history below, so the guide always describes the build it is in. `src/guide.test.ts`
fails when a page in the route table has no section, or when a name in bold is not on any screen;
`npm run release` refuses a release that changes what people do while the guide is as it was
([CODING-GUIDELINES.md §9](CODING-GUIDELINES.md#9-documentation)).

**Version history is built in, not fetched.** *What's new* in the Help menu opens the
release history. `frontend/CHANGELOG.md` is imported into the main bundle at build time (`?raw`), so
a build always shows the history it was built with: it cannot 404, be served stale from a cache, or
describe another deploy. A lazy chunk would save a few kilobytes and add a failure — a tab left open
across a deploy asks for a chunk the deploy has removed. The modal shows released versions only,
rendered through `SafeHtml` like any other Markdown; `[Unreleased]` and the maintainers' notes stay
out. `changelog.ts` is the only parser of the file, and it has no imports, so the release script
can load it directly into Node.

**Look.** Light theme by default; sans-serif throughout; the brand is carried by colour — navy
`#1F3B4D` nav rail and headings, terracotta `#C2483A` primary actions, gold `#D9A02C` accents,
cream `#FBF8F2` background.

---

## 8. Testing and CI

**Backend** (`backend/tests/`, pytest):

- **The test schema is built by the real migration runner** against an empty database — every
  DB-backed test starts from dropped tables — so the test schema cannot drift from production.
  `run_migrations(connection, directory)` takes both as parameters for exactly this reason.
- DB-backed tests run against **`mysql:8.4`**, matching RDS: 8.0 differs on utf8mb4 collation
  defaults. They **skip** when `TEST_DATABASE_URL` is unset, so `pytest` still runs without Docker.
  Tests inherit the server's strict mode, and `tests/test_db.py` checks `common/db._SQL_MODE` equals
  it, so production and CI cannot drift apart.
- `core/` is pure, so its tests need no database and no mocks. Outside edges (IMAP, SES, S3) are
  faked at the seam — `tests/fake_imap.py` reproduces protocol quirks rather than a convenient
  version of them.
- Schema guards: `test_model_widths.py` (request caps vs column widths), `test_ownership.py` (the
  owned-table list vs the schema).

**Layer purity is enforced by ruff.** `backend/src/core/.ruff.toml` bans `boto3`, `pymysql`, the HTTP
framework and `os.environ` in core; `backend/src/common/.ruff.toml` bans `core`, `repositories`,
`handlers`, `models` and `migrations` in common.

**Frontend**: `tsc` and vitest (run in `TZ=Pacific/Honolulu`, so date bugs that only show far from
UTC show up). `changelog.test.ts` guards `CHANGELOG.md`: it must parse, its newest release must be
the package version, and versions and dates only go forward. **Playwright** end-to-end tests
(`frontend/e2e/`) drive fresh sandbox and production builds in Chromium with the API stubbed; they run locally,
not in CI yet. **Infra**: jest over the synthesized stacks — authorizer wiring, mail polling,
the alarms and their topic, cross-stack references, the policy-size guard, the CloudFront Functions.

**CI** (`.github/workflows/ci.yml`) runs on pull requests and on every branch push:

| Job | Steps |
|---|---|
| backend | `ruff check`, `ruff format --check`, a grep that bans `Connection.ping()`, `pytest` against a `mysql:8.4` service |
| frontend | the pinned npm, typecheck, vitest, production and sandbox builds |
| infra | the pinned npm, typecheck, `cdk synth` (every stack, credential-free, builds the real Lambda bundle), jest |

Both npm jobs run the exact Node that `.nvmrc` pins, then install the npm version that
`engines.npm` pins ([CODING-GUIDELINES.md §6](CODING-GUIDELINES.md#6-frontend)); Node 22's bundled
npm is older, and the projects' `.npmrc` refuses it.

**There is no deploy step.** Deploys are manual — see [OPERATIONS.md](OPERATIONS.md).