# Speaker Tracker — Backlog

What is not built, not finished, or knowingly imperfect. The single list of "what next"; nothing here
is promised. When an item ships, delete it here and describe it in the document it belongs to.

**Contents** — [Queued features](#queued-features) · [Hazards to fix](#hazards-to-fix) ·
[Deferred deliberately](#deferred-deliberately) · [Unverified](#unverified) · [Maintenance](#maintenance)

---

## Queued features

- **Attach an existing contact from the import card.** Today an imported message only offers *Add
  contact*, so a known person writing from a new address cannot be cleared without creating a
  duplicate. The API and hook exist (`PUT /emails/threads/{id}/contact`, `useLinkThreadContact`);
  the button and its picker do not.
- **Email threads on contact and gig pages.** Threads are reached only from the inbox (search and the
  contact filter include closed ones). A thread list on a contact's page and on a gig's page.
- **A general reminder ("tickler") system.** *Needs attention* has five hard-coded reasons with fixed
  windows (14 days quiet, 7 days awaiting reply). A general system would let each kind of reminder
  carry its own timing, likely with its own table.
- **Mockup gaps confirmed still open:** a *Last touch* column and an *Activity* panel on venues;
  LinkedIn and Instagram fields on contacts.

## Hazards to fix

- **App passwords have no second factor.** Signing in with the provider (OAuth) replaces them and is the
  planned next step.
- **One mailbox can be connected in both sandbox and production,** where the two would race over its Import
  folder. Each environment sees only its own database, so today only the runbook warns of it.
- **How many messages a polling run handles a second has not been measured.** Load-test it before growing
  beyond a few users.
- **An email with about 25 MB of attachments** has to be sent within the API's 15 seconds, which has not
  been measured. One that runs out of time is left as unconfirmed.

## Deferred deliberately

Each has a reason in [DECISIONS.md](DECISIONS.md); revisit when the reason stops holding.

- **Many users.** The app supports a few invited ones, each with their own data and mailbox. Opening it
  more widely is its own project, with its own requirements, and the point at which the cost-driven
  platform choices (shared instance, functions outside a VPC, single-AZ) are revisited. Known work: S3
  tenancy is enforced only by the application; one-off integrity checks across tenants; administrator
  and support access.
- **Mail providers other than Google.** The table and the code allow for them; none is set up or tested.
- **More than one email address per contact** (`contact_email_addresses`). Today a second address
  arrives as an unknown sender.
- **Windowed money and funnel figures.** Key money off the event date over a quarter, and surface
  booked gigs with no event date rather than dropping them.
- **A money target** — a new target type, once activity targets stop being the point.
- **SES configuration sets** for bounce and complaint tracking, and **a custom MAIL FROM subdomain** for
  tighter DMARC alignment. Both matter less now that SES carries only the app's own email.
- **Seeding a gig's angle from the venue's *how to approach*,** and a research panel in the composer.

## Unverified

Built and covered by tests, but never observed end to end:

- **The broken-`References` fallback** (sender + normalized subject + time window) threading a real
  message.
- **The Import and Processed folders appearing in a mail client that filters by subscription** (the
  app creates *and subscribes* them; verified only in webmail, which ignores subscriptions).
- **Inbound mail never creates an outreach row** — true of all traffic so far, but never asserted as
  its own live check.
- **The dead-letter message shape** for a failed reminder — no reminder has failed yet; see
  [OPERATIONS.md](OPERATIONS.md#followup-failures--a-reminder-email-gave-up).
- **No production smoke test.** Production is checked by hand after each deploy.
- **Mockup items to re-check against the app** (from the archived UX reconciliation, whose DEFER
  tags predate several slices): reopening a closed gig, an invoice date and number, the payment
  method, template usage counts, attaching a venue while creating a contact.

## Maintenance

- **Large files** — over the 500-line review trigger ([CODING-GUIDELINES.md §3](CODING-GUIDELINES.md#3-functions-and-modules)):
  `infra/cdk/lib/api-stack.ts`, `repositories/opportunities.py`, `pages/Dashboard.tsx`,
  `pages/Pipeline.tsx`, `core/email_headers.py`, `repositories/dashboard.py`,
  `pages/OpportunityDetail.tsx`. Split when next substantially changed.
- **CDK's `url.parse()` deprecation warning** comes from `aws-cdk-lib`'s custom-resource handler;
  check whether it is gone at the next `aws-cdk-lib` upgrade.