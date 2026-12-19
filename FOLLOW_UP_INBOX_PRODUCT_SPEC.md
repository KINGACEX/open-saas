# Follow-up Inbox — Product Specification

**Working product:** Follow-up Inbox (descriptive working title; final brand name not selected)  
**Audience:** independent freelancers and solo service providers  
**Market ambition:** international from day one  
**Stage:** MVP definition; no customer-facing launch or paid service configured

## 1. Product decision

Build a small daily operations tool around one promise:

> Never lose a client or a payment because you forgot to follow up.

This is not intended to become a general-purpose CRM, accounting suite, project-management platform, or messaging replacement. It should complement the user's existing WhatsApp, email, phone, and spreadsheet habits by making the next action visible.

### Primary user

A solo service provider who handles several enquiries and active clients at once, sends quotes or invoices, receives full or partial payments, and sometimes forgets to follow up.

Examples of suitable early discovery participants include independent designers, tutors, photographers, repair/service providers, consultants, and other one-person service businesses. These are discovery segments, not a claim that all have been validated.

### Core job

At any point in the day, the user should be able to answer:
- Who needs my attention?
- What am I waiting for?
- Who owes money, and how much remains?
- What is the next action and when should I take it?

## 2. Navigation and information architecture

Use four primary work areas, with a small settings area:

1. **My Day** — prioritized actions due today or overdue.
2. **Clients** — people, contact details, notes, and interaction history.
3. **Waiting** — quotes, replies, decisions, or other promised responses that need a follow-up.
4. **Money** — invoices, due dates, paid amounts, and outstanding balances.
5. **More** — settings, export, help, and account controls.

Avoid adding a large sidebar of low-frequency modules. On mobile, use a compact bottom navigation for the four primary areas and place settings under More.

## 3. MVP features

### A. My Day — the main product surface
- Show overdue and due-today follow-ups.
- Show unpaid and overdue invoices requiring attention.
- Group actions by urgency without alarmist language.
- Each item displays the client, context, due date, and one clear next action.
- Allow the user to mark an item complete, snooze it, or open its record.
- Provide an empty state that explains there is nothing requiring attention.

### B. Quick Add
A single entry point to capture:
- a new client;
- a new enquiry;
- a follow-up task;
- a quote or invoice.

Keep the first step short. Ask only for fields needed to save the record, then allow details to be added later. Avoid forcing users through a long setup wizard.

### C. Clients
- Create, view, edit, and archive a client.
- Store name, preferred contact method, contact details, and private notes.
- Show linked enquiries, follow-ups, quotes, invoices, and payment history.
- Record a short manual interaction note with date and outcome.
- Search and filter clients.

### D. Waiting
- Track an item the user is waiting on: quote decision, client reply, approval, document, or other promised response.
- Link it to a client.
- Record what is expected and the next follow-up date.
- Move it to resolved, cancelled, or follow-up due.
- Keep this distinct from a generic task list: it represents an outstanding response or decision.

### E. Money
- Create a simple invoice record with a unique human-readable number, client, description/line items, currency, issue date, due date, and total.
- Track payments against the invoice, including partial payments.
- Calculate outstanding balance as total minus recorded payments.
- Support statuses: draft, sent (manually marked), partially paid, paid, overdue, and cancelled.
- Show a clear payment timeline.
- Allow the user to record an offline payment manually.

**Important scope boundary:** MVP money tracking is not a payment processor, tax engine, bookkeeping system, or jurisdiction-certified invoicing product. It does not collect card details or move money. Tax fields, legal invoice requirements, and online payment links require separate country-by-country review before being marketed as compliant.

### F. Reminders
- In-app reminders and due-date indicators are required.
- Browser/device notifications may be considered only if they can be implemented without a paid provider and with clear user permission.
- No WhatsApp/SMS automation, bulk messaging, email sending, or contact scraping in the first MVP.

## 4. Explicit non-goals

Do not build these into the first MVP:
- full CRM pipelines, lead scoring, marketing automation;
- project management, time tracking, team collaboration, or payroll;
- bank connections, card processing, automatic reconciliation;
- tax calculation or claims of legal invoice compliance across countries;
- AI assistant features or paid AI APIs;
- WhatsApp, Gmail, or social-account integrations;
- multi-tenant organizations and complex role permissions;
- custom workflow builders, dashboards, or advanced reporting.

## 5. Core data model

Start single-user / single-workspace by default. Every business record must be scoped to its owner and all server operations must enforce ownership.

Suggested entities:
- **User** — authentication identity and preferences.
- **Client** — contact details, notes, status, ownerId.
- **Enquiry** — source, summary, status, receivedAt, clientId (optional), ownerId.
- **FollowUp** — title, dueAt, status, type, clientId, relatedRecordId, ownerId.
- **WaitingItem** — expected response/decision, dueAt, status, clientId, ownerId.
- **Invoice** — invoiceNumber, currency, issueDate, dueDate, status, totalMinorUnits, clientId, ownerId.
- **InvoiceLine** — description, quantity, unitAmountMinorUnits, invoiceId.
- **PaymentRecord** — amountMinorUnits, paidAt, method label, reference/note, invoiceId, ownerId.
- **ActivityEvent** — record type/id, event type, summary, occurredAt, ownerId.

Store monetary values as integer minor units with an explicit ISO currency code; do not use floating-point arithmetic for money. Validate currency precision and rounding rules. Ensure invoice totals and payment totals are calculated server-side. A payment record must not silently exceed the invoice balance; define and test the policy for overpayments before implementation.

## 6. Critical user journeys

### Journey 1 — Capture an enquiry
1. User selects Quick Add → Enquiry.
2. Enters a short summary and optional client/contact details.
3. Saves the enquiry.
4. App offers a clear next step: create a follow-up date or convert to a client.
5. The action appears in My Day when due.

### Journey 2 — Follow up with a client
1. User opens a due item in My Day.
2. Reviews the context and last interaction.
3. Contacts the client using their existing communication app outside this product.
4. Records the outcome.
5. Completes the item or schedules the next follow-up.

### Journey 3 — Record a partial payment
1. User opens an invoice in Money.
2. Selects Record Payment.
3. Enters amount, date, and optional method/reference.
4. Server validates the amount and updates the balance/status.
5. Activity history records the event; remaining balance remains visible.

### Journey 4 — Manage a waiting response
1. User records what they are waiting for and a follow-up date.
2. The item appears in Waiting and then My Day when due.
3. On receiving a response, user marks it resolved or schedules another action.

## 7. UX and design requirements

- Mobile-first, responsive, fast on modest devices and slower connections.
- Clear typography, high contrast, accessible labels, and keyboard support.
- Use plain language rather than CRM/accounting jargon where possible.
- Make the next action more prominent than analytics.
- Avoid clutter, decorative charts, and excessive notifications.
- Support empty, loading, validation, offline/error, and success states.
- Never make a destructive action the default; confirm archive/delete and explain consequences.
- Do not display a fake “sent” state when the user only records an invoice manually.

## 8. Security, privacy, and reliability requirements

- Enforce ownership checks in every backend read and mutation.
- Never trust client-supplied owner IDs, invoice totals, or calculated balances.
- Validate and normalize all input on the server.
- Keep client notes and financial records private by default.
- Use secure authentication and verified account recovery.
- Provide account data export and deletion paths before onboarding real customers.
- Do not put secrets, contact details, invoice content, or payment references in logs.
- Rate-limit authentication and public endpoints.
- Use database constraints and transactions for payment recording and invoice balance updates.
- Add automated tests for cross-user access denial, currency handling, partial payments, duplicate actions, and invoice status transitions.

## 9. Monetisation hypothesis — not implemented

A possible initial model to test after the product demonstrates repeat use:
- Free tier with a small client/invoice limit.
- Solo paid tier hypothesis: **US$4.99/month or US$39/year**.

These prices are hypotheses, not validated willingness-to-pay or final prices. Do not add a payment provider during the zero-cost MVP build. Any later account, payment, payout, or business setup must meet provider eligibility rules and be handled with appropriate adult supervision where required.

## 10. Validation plan

Before treating this as a proven business:
1. Interview 8–12 independent service providers across at least three service categories.
2. Ask them to describe the last enquiry they forgot to answer, the last late payment they had to chase, and their current tracking method.
3. Observe how they currently record follow-ups and partial payments.
4. Test a clickable or paper prototype of My Day, Quick Add, Waiting, and Money.
5. Measure whether users return to the daily action screen and complete follow-ups over a 1–2 week pilot.
6. Test willingness to pay only after repeated use and a clearly observed time-saving or revenue-protection outcome.

Do not interpret compliments, survey interest, or sign-ups alone as proof of demand.

## 11. MVP acceptance criteria

The MVP is ready for a controlled pilot when:
- a user can create and find a client;
- an enquiry can be captured and converted into a follow-up;
- due and overdue actions are reliably surfaced in My Day;
- a waiting item can be created, followed up, and resolved;
- an invoice can be created and manually marked as sent;
- multiple partial payments update the outstanding balance correctly;
- a paid invoice cannot be accidentally treated as outstanding;
- one user cannot read or mutate another user's records;
- core flows have automated tests;
- the app runs locally without live payment, email, storage, or AI credentials.

## 12. Implementation order

1. Generate a clean app from a compatible Open SaaS/Wasp template version in a separate product repository.
2. Verify local setup, auth, database migrations, and test tooling.
3. Build the data model and server-side authorization.
4. Implement Clients and Quick Add.
5. Implement FollowUps, Waiting, and My Day.
6. Implement invoices and manual partial-payment records.
7. Add tests, accessibility review, and responsive QA.
8. Run a private, controlled pilot only after privacy and data-handling basics are in place.

## 13. Decisions still open

- Final brand name and domain.
- Whether enquiries need a dedicated entity or can begin as a client + follow-up.
- Exact free-tier limits and paid feature boundary.
- Initial currency defaults and supported invoice formats.
- Whether browser notifications are worth the permission and implementation complexity.

These should be decided through prototype testing and technical verification, not guessed in advance.
