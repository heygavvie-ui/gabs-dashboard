# Gabs Dashboard

A static, single-file dashboard published with GitHub Pages.

## Files

- `index.html` is the GitHub Pages homepage, served at `/` from the `main` branch root.
- `Gabs_v10.html` is a separate standalone dashboard page at `/Gabs_v10.html`; editing it does not change the homepage.

## Publishing updates

GitHub Pages is configured to publish the root of `main`. Changes to the live homepage must be committed to `index.html` and pushed to `main`; Pages then builds and deploys automatically. If a deployment succeeds but the page looks unchanged, check that the commit actually changed the relevant file, then hard-refresh the browser.

## Dashboard data

Dashboard data is stored in the browser (including `localStorage` and `IndexedDB`), not in a server-side database. It stays in that browser profile and does not automatically sync to another device or browser. Editing dashboard data in the live app does not commit changes to this repository.

## Current update status

The latest Pages deployment completed successfully for commit `31566b139df409f60ff3c92ef9ec08ad0db1c04b`. The HTML file hashes at that commit are identical to its parent, so that deployment republished the existing pages without any HTML changes.