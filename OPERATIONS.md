# Speaker Tracker — Operations

Deploying, checking a deploy, and what to do when an alarm fires. Placeholders stand in for every
account-specific value: `<profile>`, `<env>` (`sandbox` or `prod`), `<app>` (`speaker-tracker`).
The real values — accounts, mailbox, profile, domain — are in `infra/cdk/lib/config.ts` and in the
untracked `docs/OPERATIONS.local.md`.

How the system is built is in [ARCHITECTURE.md](ARCHITECTURE.md).

**Contents** — [1. Deploying](#1-deploying) · [2. Checking a deploy](#2-checking-a-deploy) ·
[3. Alarms](#3-alarms) · [4. Common tasks](#4-common-tasks) · [5. New environment](#5-a-new-environment)
· [6. Known hazards](#6-known-hazards)

---

## 1. Deploying

Deploys are manual; CI never deploys.

1. **Run the checks locally** — backend `ruff check`, `ruff format --check` and `pytest`; frontend
   typecheck, vitest and build; infra typecheck and jest.
2. **Commit first.** The Frontend stack builds the SPA during synth and stamps the footer with the
   commit (`v<version> · <sha> · <env>`), adding `-dirty` if the working tree has *any* uncommitted
   change. A dirty stamp points at no reviewable commit. The commit is part of the frontend
   asset's hash, so that a build cached from an earlier commit is never deployed under the wrong
   stamp. As a result every new commit rebuilds and redeploys the SPA, even when only the backend
   changed: `cdk diff` always shows the Frontend stack's asset changing, and that is expected.
3. **Sandbox, then production:**

   ```bash
   cd infra/cdk
   npx cdk deploy '<app>-sandbox-*' --profile <profile> --region us-west-2 --require-approval never
   npx cdk deploy '<app>-prod-*'    --profile <profile> --region us-west-2 --require-approval never
   ```

   Quote the wildcard, and **never use `--all`**. `Api` and `Frontend` must deploy together (the
   Frontend's `/api/*` origin is the Api stack's HTTP API). Stack ids are `<app>-<env>-<Role>`.
   `scripts/sandbox.sh deploy` runs the sandbox command for you, and refuses an uncommitted tree.

4. **Migrations run during the deploy.** The `migrate` function applies every pending migration
   through a CDK `Trigger`; a failed migration fails the deploy. When reasoning about what a
   production deploy will apply, compare what **production** is running with what is shipping — not
   just the last commit, which may not be the only undeployed one.

**Releases.** The version shown in the app's Help menu comes only from `frontend/package.json`,
and every version has an entry in `frontend/CHANGELOG.md`, which the app shows as its version
history. Changes are added under `## [Unreleased]` as they are made. To release them:

```bash
cd frontend
npm run release                  # shows the next version and why; changes nothing
npm run release -- --apply       # sets it in package.json and the lockfile, dates the changelog
```

The bump follows the `[Unreleased]` sections — `Breaking` or `Removed` is major, `Added` minor,
anything else patch — unless `--apply --bump major|minor|patch`, or a `<!-- release: … -->` line
under `[Unreleased]`, chooses otherwise. An empty `[Unreleased]` is refused. So is one that adds, changes
or removes something while `frontend/USER-GUIDE.md` is as it was in the last release, unless a
`<!-- guide: … -->` line under `[Unreleased]` says why the guide is still right. Commit `package.json`,
`package-lock.json` and `CHANGELOG.md` together, then deploy. Never edit the lockfile's version by
hand. A frontend test fails when the newest changelog release is not the package version, so a bump
without its history, or history without its bump, cannot pass CI.

---

## 2. Checking a deploy

All of these are read-only.

- **Footer** shows `v<version> · <sha> · <env>` with the expected commit and no `-dirty`.
  Selecting it opens the version history with that version marked *(current)*.
- **Migrations** — the `migrate` log for the deploy, or `SELECT version, status FROM
  schema_migrations ORDER BY version DESC LIMIT 3;`.
- **Strict mode** — each function logs `Opened RDS connection sql_mode=ONLY_FULL_GROUP_BY,…` on a new
  connection; a WARNING containing "not the strict mode requested" means the server ignored it.
  CloudWatch search lags new events by a minute or two.

  ```bash
  aws logs filter-log-events --profile <profile> --region us-west-2 \
    --log-group-name /aws/lambda/<app>-<env>-api --start-time <epoch-ms> \
    --filter-pattern '"Opened RDS connection"'
  ```

- **Mail polling** — in the `mail-dispatch` log, `Dispatch end … status=ok` every minute. Its `counts` say
  how many mailboxes were queued, are being refused or are behind; all 0 is normal when none is connected.
  In the `imap-poll` log, `Poll end … status=ok` about once a minute per connected mailbox, no
  `poll_stuck`, no ERROR.
- **Alarms** — all `OK`: nine in sandbox, eleven in production. `mail-dispatch-stopped` may fire just after
  its first deploy, before it has any history; ignore it if it clears.

  ```bash
  aws cloudwatch describe-alarms --profile <profile> --region us-west-2 \
    --alarm-name-prefix <app>-<env>- --query 'MetricAlarms[].[AlarmName,StateValue]' --output text
  ```

- **Browser** — load a few pages; a failed load shows an error card with *Try again* and a request
  reference rather than an empty page.

To test the alarm email path end to end, force an alarm (it returns to its real state at the next
evaluation):

```bash
aws cloudwatch set-alarm-state --profile <profile> --region us-west-2 \
  --alarm-name <app>-sandbox-imap-poll-stuck --state-value ALARM \
  --state-reason "Manual test of the notification path"
```

---

## 3. Alarms

Every alarm emails the `<app>-<env>-ops-alerts` topic. The email arrives once, when the alarm
fires; there is no "resolved" email. **Do not click the unsubscribe link** in an alert: it is one
click, with no confirmation, and mutes every alarm for that environment.

**No mail is lost while any mail alarm is on.** It stays in the users' mailboxes and is picked up once
polling works again. One user's refused password raises no alarm, because only they can fix it: they are
told in the app and by email (§4, *A user's mailbox needs reconnecting*).

| Alarm | In short | How urgent |
|---|---|---|
| `mailboxes-refused` | Several mailboxes refused at once | **Minutes:** each stops being polled after 10 refusals in a row |
| `mail-dispatch-stopped` | No mailbox is being checked | Soon: everyone's new mail waits |
| `mail-dispatch-failures` | Some or all mailboxes are not checked | Soon |
| `imap-poll-failures` | A polling run failed on our side | Soon |
| `lambda-throttles`, `lambda-concurrency` | The account is running out of Lambda runs | Soon: users may see errors |
| `imap-poll-stuck` | A message, folder or mail server keeps failing | Today |
| `mail-poll-waiting` | New mail shows up late | Today |
| `mail-dispatch-slow` | The dispatcher is close to its time limit | Today |
| `mailboxes-behind` | One mailbox is not catching up | Today |
| `followup-failures` | A reminder email gave up | Before the next morning's reminders |

The logs are `/aws/lambda/<app>-<env>-imap-poll` and `/aws/lambda/<app>-<env>-mail-dispatch`. Lines name
user and mailbox ids, never addresses.

### `imap-poll-failures` — a polling run failed on our side

At least one mailbox was not checked. This is **not** a refused password.

1. In the `imap-poll` log, find `status=error` and its stack trace. A run with no `Poll end` or
   `Poll failed` line hit its 120-second limit.
2. Likely causes are the database, or the KMS key that decrypts mailbox credentials (disabled, or its
   policy no longer names the poller's role).
3. Fix the cause and do nothing else. Every mailbox is tried again each minute.

### `imap-poll-stuck` — a message, folder or mail server keeps failing

It fires after about 15 minutes of steady failure. Search the `imap-poll` log for `poll_stuck`; its value
says which kind:

- **`"mailbox"`** — the mail server cannot be reached. If several users are affected, check the provider's
  status page. It clears by itself when the server is back.
- **`"message"`** or **`"folder"`** — the poller stops at a message it cannot ingest, so that message is
  not skipped, which means **no later mail in that folder is processed** until it is fixed. The line
  names the folder, and the UID for a message, with the stack trace.

For a message or folder:

1. **Fix the cause** and do nothing else: the next poll retries the message and carries on.
2. **To give up on one message deliberately** (it can never be ingested), move the folder's cursor to
   its UID, so the next poll starts above it. Take the user id from the same run's `Poll start` line:

   ```sql
   UPDATE imap_folder_cursors SET last_seen_uid = <uid>
    WHERE user_id = <user-id> AND folder_name = '<folder>';
   ```

   The skipped message stays in the mailbox; it just never enters the app. If it was in
   `Speaker Tracker/Import`, move it out by hand.

### `mailboxes-refused` — several mailboxes refused at once

Two or more mailboxes have each had their sign-in refused three times or more in a row, so the cause is
probably not their owners. **After 10 refusals in a row, about ten minutes, each one stops being polled
and its owner is asked to reconnect.**

1. In the `imap-poll` log, search for `Sign-in refused`. It names the user and how many in a row.
2. If the mailboxes are at one provider, check its status page and whether it blocks sign-ins from AWS.
3. For mailboxes in one Google Workspace, check that IMAP is still on in the Admin console (Gmail > End User
   Access) with any mail client allowed. Restricting it to OAuth clients locks the app out.
4. If a release just went out, suspect it.
5. To stop more mailboxes being given up on while you look, pause polling (§4).

A mailbox that has already stopped needs its owner to reconnect it, even after the cause is fixed.

### `mail-dispatch-stopped` — nothing is being polled

The dispatcher has not started for about 15 minutes. It should start every minute.

1. Check that the rule is enabled: `aws events describe-rule --name <app>-<env>-mail-dispatch`. Pausing
   polling on purpose sets this alarm off too.
2. Check whether Lambda is refusing to start it (`lambda-throttles` in production).
3. Just after its first deploy, ignore it if it clears.

### `mail-dispatch-failures` — the dispatcher keeps failing

Search the `mail-dispatch` log for `Dispatch step failed`. It names the step and carries the stack trace.
The other steps still run:

| Step | While it fails |
|---|---|
| `queued` | Some or all mailboxes are not checked |
| `refused`, `behind` | The `mailboxes-refused` or `mailboxes-behind` alarm cannot fire |
| `notified` | Owners are not told to reconnect. `Reconnect notice failed` gives SES's error code. It is tried again each minute |

`Dispatch failed` with no failed step before it usually means the database could not be reached. A run
with neither `Dispatch end` nor `Dispatch failed` hit its 55-second limit.

### `mail-dispatch-slow` — the dispatcher is close to its limit

It has taken over 45 seconds three times running, and is stopped at 55. Past that, some mailboxes are not
queued. In the `mail-dispatch` log, compare the `duration_ms` of the `SQS send` lines with the whole run's.
Either SQS or the database is slow, or there are more mailboxes than one run can queue in a minute.

### `mail-poll-waiting` — new mail shows up late

Mailboxes are waiting about 3 minutes to be polled. After 5 minutes a waiting message expires and the
mailbox is queued again.

1. If `imap-poll-failures` is on too, start there.
2. Compare `duration_ms` in the `Poll end` lines with normal. If runs are slow, a mail provider is slow or a
   few mailboxes have large backlogs.
3. If runs are normal, there are simply more mailboxes than five runs can handle. Raise
   `MAX_POLLS_AT_ONCE` in `infra/cdk/lib/mail-polling.ts`, **after** checking that the database can take the
   extra connections.

### `mailboxes-behind` — one mailbox is not catching up

A mailbox has had mail left over after every poll for 30 minutes or more.

1. If `imap-poll-stuck` is on too, start there.
2. In the `mail-dispatch` log, search for `not catching up`. It names the mailbox and user ids and for how
   long.
3. Follow that user in the `imap-poll` log. If `remaining` keeps falling, a large backlog is draining and
   will finish by itself. If it does not fall, mail arrives faster than one run can read it. Raising
   `MAX_POLLS_AT_ONCE` does not help, because a mailbox gets one run at a time.

### `lambda-concurrency` and `lambda-throttles` — the account's Lambda limit

Production only, but they cover **every** app in the account and region, sandbox included.

- **`lambda-concurrency`** — over 70% of the account's simultaneous runs are in use. Find the function under
  *ConcurrentExecutions* by function name in CloudWatch. If it is real growth, ask AWS for a higher limit in
  Service Quotas now, because it can take time, then update `accountConcurrency` in `config.ts`.
- **`lambda-throttles`** — AWS refused to start a run. Find the function under *Throttles*. If
  `lambda-concurrency` is on too, the account's limit is used up. If not, the function reached its own
  reserved limit, such as the API's 15 in production. The app retries a failed page load once, but not a
  save or a send, so a user may have seen an error. If it keeps happening, raise `reservedConcurrency` in
  `infra/cdk/lib/config.ts`, **after** checking that the database can take the extra connections.

### `followup-failures` — a reminder email gave up

A reminder exhausted its retries (5 attempts over 2 hours) and was dead-lettered.

1. **Nothing is lost.** The follow-up is still pending and on the Dashboard, now marked *reminder
   didn't send*. The user simply did not get the email.
2. Read `/aws/lambda/<app>-<env>-followup-notify` for the cause; the `followup-failed` log names the
   follow-up id.
3. **Fix the cause** — the alarm means the reminder path is broken, so tomorrow's reminders will fail
   too.
4. **Prefer editing the follow-up** (which clears the failure and schedules afresh) over resending
   the stale reminder — a morning nudge delivered at lunchtime is worse than none. To resend anyway:

   ```bash
   aws lambda invoke --profile <profile> --region us-west-2 \
     --function-name <app>-<env>-followup-notify --payload fileb://payload.json /dev/stdout
   # payload.json: {"follow_up_id": …, "to_address": …, "note": …, "due_date": "YYYY-MM-DD",
   #                "contact_name": …, "opportunity_title": …}
   ```

   The dead-letter message shape has not yet been observed from a real failure;
   `handlers/followup_failed.extract_follow_up_id` logs the raw body at ERROR if it finds no id —
   check that line before trusting the parser.

---

## 4. Common tasks

- **Connect a mailbox.** Each user does this in the app, under Settings, with the mailbox's address and a
  Google app password, which needs 2-Step Verification on the Google account. In a Google Workspace, an
  administrator must first allow IMAP with any mail client (Admin console, Gmail > End User Access). Nobody
  else can do it for them, and nobody should be sent an app password. Mail that arrived before the first
  connection is not imported. Until they connect, they cannot send.
- **A user's mailbox needs reconnecting.** Its owner creates a new app password and connects again under
  Settings. Google revokes an app password when the account password changes or 2-Step Verification is
  turned off. Mail that arrived meanwhile is then picked up. If it keeps being refused, check that IMAP is
  still allowed.
- **Pause mail polling** for everyone in an environment. `mail-dispatch-stopped` fires after about 15
  minutes, which is expected. Runs already started or queued finish within a few minutes. Sending still
  works. A deploy does not turn the rule back on unless the rule itself changed, so do it by hand:

  ```bash
  aws events disable-rule --profile <profile> --region us-west-2 --name <app>-<env>-mail-dispatch
  aws events enable-rule  --profile <profile> --region us-west-2 --name <app>-<env>-mail-dispatch
  ```

- **A user keeps their address but moves to another mail host.** The app keeps folder positions when the
  same address reconnects, and detects a changed mailbox only by its `UIDVALIDITY`, which two hosts can
  report alike. If they do, it resumes from the old host's position and silently skips new mail, with no
  alarm. So have the user disconnect in Settings, **delete that user's rows from `imap_folder_cursors`**,
  and only then have them connect to the new host. Any mail still being copied to the new host after that
  looks new, so wait until the copy has finished.
- **Before retiring the KMS key or replacing a function's role,** remember that the key's policy names the
  API's and the poller's roles by internal id. A replaced role needs the key redeployed with it, and
  without the key every user has to reconnect.
- **A migration failed.** The deploy fails and `schema_migrations` holds a `failed` row with the
  error and how many statements succeeded. Fix the SQL, check by hand that re-running the file is
  safe from where it stopped, delete that version's row, and redeploy. **Never edit a migration that
  has been applied** — the runner refuses a checksum mismatch.
- **Invite a user.** Cognito is invite-only. Create the user with the console or
  `admin-create-user`; the app's `users` row is created on their first signed-in request. A user who
  has never set a password cannot use *Forgot password* (Cognito sends nothing), so setting a
  temporary password directly is the reliable route. They then connect their own mailbox (above).
- **Delete a user.** Two steps, at least 65 minutes apart, because someone already signed in stays signed
  in for up to an hour after their login is disabled. Run them from `backend/` with an administrator's AWS
  login. Each shows what the user has and changes nothing until their email address is typed again; add
  `--dry-run` to stop after showing it.

  ```bash
  PYTHONPATH=src uv run python scripts/delete_user.py close <email> --profile <profile>
  PYTHONPATH=src uv run python scripts/delete_user.py erase <email> --profile <profile>
  ```

  `close` disables the login and disconnects the mailbox, which erases its password. To undo it, run
  `aws cognito-idp admin-enable-user --user-pool-id <pool> --username <email>`; the user then connects
  their mailbox again. `erase` permanently deletes their reminders, stored files, database rows and login,
  in that order, and refuses until the account has been closed for long enough. If a run stops partway, run
  the same command again.

  It cannot reach the automatic database backups, which expire after 7 days; **manual snapshots, which
  never expire** and have to be deleted by hand; the logs, kept for 3 months in production; or email
  already sent to other people, another user included.
- **Give a user a copy of their data.** Run this from `backend/` with an administrator's AWS login. It only
  reads, on a database session that refuses writes, and makes one ZIP outside the repository.

  ```bash
  PYTHONPATH=src uv run python scripts/export_user.py <email> ~/Downloads/<name>.zip --profile <profile>
  ```

  The ZIP has a CSV for each kind of record, their stored emails as `.eml` files, their uploaded files, and a
  README for them. Records they deleted in the app are included, with the date. The mailbox password is not.
  It holds private data, other people's included: send it over something they alone can open, then delete it.
  To export someone who is leaving, run it before `erase`.
- **Read a production value.** Production data is reached only through the shared instance's own
  access path (see `OPERATIONS.local.md`). Nothing in this repository connects to it except the scripts
  that delete and export a user (above).
- **Switch user in the sandbox.** Use the *Sandbox user* selector at the bottom of the sidebar, or open
  `/?user=2`. Each browser tab keeps its own user, so two tabs can be two people. Mail between them is
  delivered inside the app; add `+import` to the mailbox name to try the Import folder.
- **Give the sandbox demo data.** `scripts/sandbox.sh reset` replaces everything both sandbox users
  own with fixed sample sets. The second user's is small and unmistakably different, so one user's
  data on the other's screen is easy to spot. The first user's has everything: fictional venues in
  every research state, contacts, gigs in every pipeline stage and in History, outreach, follow-ups,
  appointments, email threads and materials, all dated relative to the day it runs.
  `scripts/sandbox.sh all` deploys first, and `reset --dry-run` loads the sets and rolls them back,
  changing nothing. Set `AWS_PROFILE=<profile>`.

  The reset reads where the sandbox lives from the deployed sandbox function's own settings, and
  stops unless they say sandbox with simulated mail; the database user can also reach production, so
  nothing else stands in the way. It writes rows directly, so nothing is sent and nothing is
  scheduled. Seeded follow-ups have email reminders off, and every sample address is an SES
  mailbox-simulator address, which accepts mail and delivers none, apart from each user's contact
  for the other. The data lives in `backend/scripts/sample_data/`. The reset clears the tables listed in
  `repositories/user_data.py`, except the user and their mailbox, and `tests/test_user_deletion.py`
  fails if a migration adds a table that is not listed there.

---

## 5. A new environment

CDK cannot do everything. For a new environment, in order:

1. Deploy every stack; migrations run from `0001` on an empty schema. The Messaging stack's secret stays
   empty, because nothing reads it.
2. **Confirm the SNS email subscription** — until the link is clicked, every alarm is silent.
3. Invite the users (§4). Each connects their own mailbox. Until someone does, the dispatcher logs
   `Dispatch end` with every count at 0; that is expected.

---

## 6. Known hazards

- **Sandbox is open to anyone who has its address.** It has no login, so keep only disposable data in
  it. Its reminders can reach only the ops address, and a mailbox connected there can email only the
  addresses in `sandboxRecipients` in `config.ts` ([ARCHITECTURE.md §4.7](ARCHITECTURE.md)). Anyone who
  finds sandbox can read the mail it has taken in, so connect only a test mailbox and disconnect it
  afterwards.
- **Never connect one mailbox in both sandbox and production.** Both poll it and race over its Import
  folder, so a dragged message lands in one of them at random. Nothing prevents it.
- **The database instance is shared** with other applications. Never change its parameter group or
  size from this project; the app sets what it needs per session.
- **A CDK warning logged as ERROR** — CDK's own custom-resource handler (Node.js) emits a
  `url.parse()` deprecation warning (`DEP0169`) on every deploy. It is harmless and not this
  project's code.