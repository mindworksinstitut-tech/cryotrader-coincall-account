# Coincall Account Dashboard

Public mirror of the CryoTrader Coincall account dashboard.

**Live site:** https://mindworksinstitut-tech.github.io/cryotrader-coincall-account/

## Contents

| File | Purpose |
|------|---------|
| `index.html` | GitHub Pages entry (dashboard) |
| `coincall_account_dashboard.html` | Same dashboard (named copy) |
| `coincall_account_state.json` | Latest account snapshot (JSON) |
| `meta.json` | Source paths from the publish workflow |
| `.nojekyll` | Disable Jekyll processing on Pages |

## How updates work

Updated automatically from the private `PythonProjects` repo by the workflow
**CryoTrader Coincall Account Pages**.

That workflow should **preserve this `README.md`** (and `.nojekyll`) when
refreshing HTML/JSON artifacts. An earlier refresh removed the README; keep it
in the publish set or exclude it from wipe/replace.

## Local-only links

The dashboard HTML may still contain references meant for the desktop CryoTrader
setup (e.g. `127.0.0.1` Signal-Journal). Those links do not work on GitHub Pages.
