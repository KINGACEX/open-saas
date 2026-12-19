# Follow-up Inbox — browser prototype

A dependency-free, mobile-first interaction prototype for the product specification in the repository root.

## Run

From the repository root:

```bash
python3 -m http.server 4321
```

Open port 4321 in the browser, or open `index.html` directly in a desktop browser.

## Limitations

This is a UX prototype, not a production application. It uses localStorage and has no authentication, backend, authorization, encryption, backups, audit-grade payment ledger, or multi-user support. Use sample data only.

The production application should be generated separately from a compatible Open SaaS/Wasp template release and implement server-side authorization and transactional rules.
