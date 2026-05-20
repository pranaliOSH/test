# OS Hub Product Delivery Roadmap

Live roadmap for the OS Hub product, synced automatically from Jira.

**Live site:** https://pranaliosh.github.io/test/

## What's here

| File | Purpose |
|---|---|
| `doc/roadmap/delivery-roadmap.html` | The roadmap — self-contained HTML, no build step |
| `scripts/sync-roadmap.py` | Pulls fresh data from Jira and updates the HTML |
| `.github/workflows/sync-roadmap.yml` | Runs the sync script Mon–Fri at 7 AM UTC |
| `.github/workflows/deploy-roadmap.yml` | Deploys to GitHub Pages on every push to `main` |
| `doc/roadmap/README.md` | Full handoff docs: data model, refresh steps, design decisions |
| `doc/dynamic-tool-creation-guide.md` | Guide for building similar automated sync tools |

## Enabling GitHub Pages

1. Go to **Settings → Pages** in this repo
2. Set **Source** to **GitHub Actions**
3. Push any change to `main` (or trigger the deploy workflow manually) to publish

## Secrets required for auto-sync

Add these in **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `JIRA_EMAIL` | Your Atlassian account email |
| `JIRA_API_TOKEN` | API token from https://id.atlassian.com/manage-profile/security/api-tokens |
