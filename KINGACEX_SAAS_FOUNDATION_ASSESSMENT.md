# KINGACEX Open SaaS — Foundation Assessment

**Status:** assessment and implementation plan  
**Target:** `KINGACEX/open-saas`  
**Base branch:** `main`  
**Scope:** repository-level evaluation only; no production app, paid service, deployment, payment account, or secret is configured by this document.

## Executive decision

Use this repository as the preferred starting point for a new SaaS product, ahead of the separate legacy `KINGACEX/saas-r` codebase, but treat it as a **template source**, not as an already-running product.

The root README instructs developers to install the Wasp CLI and run `wasp new -t saas`. The actual starter application lives under `template/`; the repository also contains the Open SaaS website/docs and maintenance tooling. Do not assume that cloning this repository alone produces a ready-to-run customer application.

## Verified repository facts

- Default branch is `main`; repository is public and MIT-licensed.
- Root `package.json` exposes repository-level lint and Prettier checks. It is not the generated app's complete dependency manifest.
- The starter app is under `template/app`; the template README describes the Wasp app, Playwright end-to-end tests, and Astro/Starlight blog/docs.
- The starter Prisma schema uses PostgreSQL.
- The starter `User` model includes payment/subscription fields and a `credits` integer defaulting to 3. These are template conventions, not a validated pricing or credit policy for a future product.
- The template includes a `ProcessedWebhookEvent` model with a unique payment event ID, which is a useful basis for webhook idempotency.
- The e2e test README describes a Stripe CLI-based test flow and requires payment integration to be configured first.
- The contributing guide explains that the template is released through Wasp-version-specific tags. Changes to template internals therefore need compatibility checks against the Wasp version used to generate an app.

## Key risks and constraints

1. **Template versus product:** build a generated app in a separate product repository. Keep this repository focused on reusable template changes.
2. **Wasp version coupling:** pin and record the Wasp CLI/runtime version used by each generated app. Do not upgrade it casually.
3. **Payment coupling:** payment providers are optional integrations. Keep the core product usable in local development without live payment credentials. Never commit API keys, webhook secrets, private tokens, or real customer data.
4. **Data ownership:** the current starter schema is primarily user-centric. A multi-tenant product needs explicit Organization/Workspace membership, roles, and ownership checks; do not simply add a tenant ID without enforcing authorization in every operation.
5. **Credits semantics:** the default `credits = 3` is not a business model. Before use, define what consumes credits, when refunds occur, concurrency rules, audit history, and abuse limits.
6. **External-service costs:** open-source code does not make hosting, managed PostgreSQL, email, storage, analytics, domains, or payment processing free. Local-first development is the correct zero-cost starting point.
7. **Testing:** repository documentation describes lint, formatting, and Playwright paths, but no install, build, migration, or e2e test was run as part of this assessment.

## Recommended product architecture

Start with a **single-tenant-by-default MVP** unless the chosen product's customer workflow genuinely requires teams. This reduces schema and authorization complexity.

- **Frontend:** React components provided by the Wasp starter, with a small and consistent design system.
- **Backend:** Wasp operations for all data mutations and access-controlled reads.
- **Database:** PostgreSQL through Prisma; migrations committed and reviewed.
- **Authentication:** use the template's supported auth flow; verify email and session behavior before launch.
- **Billing:** leave disabled during local MVP development. Add one provider only after the product has validated demand and adult-supervised account/payout eligibility is established.
- **File storage:** avoid S3 dependency unless the product needs uploads. If required, define size/type limits and private access.
- **Email:** use a development-safe local/dummy provider until a legitimate production provider is selected.
- **Observability:** structured server logs, safe error messages, and no secrets or personal data in logs.
- **Quality:** unit tests for business rules, authorization tests for every protected operation, migration checks, lint/format, and Playwright smoke coverage for core user journeys.

## Delivery sequence

### Phase 0 — Foundation verification
- Generate a clean app using a Wasp version compatible with the template tag.
- Record exact CLI, Node.js, package-manager, and database versions.
- Confirm the app starts locally with development-safe environment values.
- Run repository lint/format checks and generated-app checks separately.
- Confirm a clean database migration and basic auth journey.

### Phase 1 — Product definition
- Select one narrow customer problem and one primary user type.
- Define the core workflow and measurable outcome.
- Write acceptance criteria before adding features.
- Avoid premature multi-tenancy, AI APIs, payment integration, and file uploads.

### Phase 2 — MVP implementation
- Implement the core workflow end to end.
- Add ownership/authorization tests before adding admin or team features.
- Add empty, loading, error, and success states.
- Add data export/deletion considerations and a basic privacy notice before real users.

### Phase 3 — Hardening
- Validate input on the server; never trust client-supplied ownership or price values.
- Add rate limits and abuse controls to expensive or public endpoints.
- Verify webhook signatures and idempotency if billing is introduced.
- Review dependency advisories and remove unused services.
- Run end-to-end tests against a disposable test database.

### Phase 4 — Release readiness
- Confirm adult-supervised account ownership and eligibility for any paid provider.
- Review privacy, terms, support, backups, incident response, and data-retention requirements.
- Estimate recurring service costs before any deployment.
- Require explicit approval before enabling paid resources, publishing, or deploying.

## Definition of done for a first MVP

- A new user can complete the primary workflow without manual database edits.
- A second user cannot access the first user's private records by changing IDs or URLs.
- Core business rules have automated tests.
- Errors are understandable and do not expose secrets or internal stack traces.
- The app can run locally with documented environment variables and no live payment credentials.
- The README explains setup, migration, test commands, and known limitations.
- No production deployment or paid service is required to demonstrate the MVP locally.

## What has not been done

- No generated product app has been created.
- No source-code behavior has been changed in `template/app`.
- No dependencies were installed and no lint, type-check, build, migration, or Playwright test was run.
- No payment provider, database host, email service, analytics, AI API, or hosting account was connected.
- No secrets were added or changed.
- No deployment or publication was performed.

## Next implementation boundary

Once a specific SaaS product is selected, create its generated application in a separate repository. Make product-specific changes there. Only bring general, reusable fixes back into this template after verifying they are not tied to one product and after checking Wasp-version compatibility.
