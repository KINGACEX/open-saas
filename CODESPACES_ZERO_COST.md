# Zero-cost GitHub Codespaces guide

This repository uses GitHub's default Codespaces image. No custom container image, prebuild, automatic dependency installation, database service, or paid API is configured.

## Budget rules

1. Use a **2-core** machine only.
2. GitHub personal Free accounts currently include **120 Codespaces core-hours and 15 GB-month storage** per billing month. A 2-core machine consumes two core-hours per active hour.
3. Keep Codespaces spending at **$0**. Do not add a payment method or raise a spending limit for this project.
4. Stop the codespace when finished. Closing a browser tab does not necessarily stop it.
5. Set the personal idle timeout to **5 minutes** in GitHub Settings → Codespaces.
6. Do not create prebuilds.
7. Delete unused codespaces. Deletion stops further storage accumulation but does not reverse storage already used in the current billing cycle.
8. Check GitHub Settings → Billing and licensing → Usage regularly. If included usage is exhausted, stop and wait for the next reset; do not enable paid overage.

Official policy can change. Confirm the current included allowance on GitHub's Codespaces billing documentation before creating a codespace.

## Start a Codespace safely

1. Open this repository on GitHub and select the intended branch.
2. Choose **Code → Codespaces → Create codespace on ...**.
3. Select the 2-core machine if prompted.
4. Verify the billing account is the personal account with included quota.
5. Stop the codespace when you finish.

## Zero-compute alternative

Use GitHub's free browser editor at https://github.dev to browse, edit, and commit files. It has no integrated terminal or build runtime, but it does not consume Codespaces compute.

## Run the standalone prototype

The Follow-up Inbox prototype is dependency-free and uses browser storage only.

From the repository root:

```bash
python3 -m http.server 4321
```

Open forwarded port **4321** in the Codespaces Ports panel. Stop the server with Ctrl+C. No npm install is required.

## Run the Open SaaS template

The Wasp app under `template/app` is separate from the standalone prototype. Its setup requires a compatible Wasp CLI and environment values documented in `template/app/README.md`. Do not configure payment processors, hosted databases, paid email, storage, analytics, or AI APIs for the zero-cost prototype.

## Data safety

The prototype stores demo records in the current browser's local storage. It has no authentication, server, encryption layer, backups, or multi-device sync. Use sample data only. Never enter real client contact details, private notes, invoices, or payment records.
