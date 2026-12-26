# LedgerGuard demo

A single-file reconciliation demo (CRM deals, billing invoices, sync events). No build step.

## Publish on GitHub Pages

1. Create a new repository, for example `ledgerguard-demo`. On GitHub Free it must be public.
2. Choose **Add file → Upload files**, add `index.html` and `README.md`, and commit to `main`.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. Wait a few minutes, then open `https://<your-username>.github.io/ledgerguard-demo/`.
5. To update, upload a new `index.html` to `main`.

## Before each client demo

- Click **Reset demo data**.
- Set real rates under **FX rates** (reset restores the placeholders).
- Leave **Save this data in this browser** off when loading a prospect's export.

## Security

This is a front-end demo with no authentication or server, so never commit secrets or client data to the repository, and remember that anything saved in the browser is readable by anyone using that browser profile and by other pages on the same `github.io` address.
