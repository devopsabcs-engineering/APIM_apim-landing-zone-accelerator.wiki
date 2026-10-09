---
title: APIM 007 labs from a clean slate
description: Run the APIOps promotion and AI gateway labs with verifiable execution evidence.
---

## Run the complete lab

Follow the [English labs](https://devopsabcs-engineering.github.io/APIM_apim-landing-zone-accelerator/en/labs/)
or the [French workshops](https://devopsabcs-engineering.github.io/APIM_apim-landing-zone-accelerator/fr/labs/).
The exercises cover setup, infrastructure, environment-neutral bundles, immutable
candidates, promotion, extraction, rollback, AI policy enforcement, showback, and teardown.

### Before starting

* Use PowerShell 7, Node.js 22, and the pinned APIops CLI 1.0.4.
* Sign in as the Azure Owner and a GitHub repository administrator.
* Supply a real budget email and a GitHub reviewer login, not an email address.
* For a solo lab, set `$PreventSelfReview = $false` before setup. This is reduced control.
* Keep the required reviewer, main-only deployment branches, and disabled admin bypass.
* Set session variables again in each new terminal; do not paste placeholders unchanged.
* Use real ADO work item IDs and stop immediately if branch creation fails.

### Reset first

```powershell
gh workflow run teardown-apim-007.yml --repo $Repo --ref main `
    -f environment=all -f confirm=delete-apim-007-all
```

Approve `prod-007-teardown`. Wait for both removal and verification jobs to pass.
Complete the Owner cleanup in [Lab 10](https://devopsabcs-engineering.github.io/APIM_apim-landing-zone-accelerator/en/labs/lab-10-teardown/)
before redeployment: purge the exact APIM/AI records, recover then force-delete the
workspaces, delete the five demo groups, budget, nine GitHub environments, and two variables.
Never delete unrelated resources because their names contain `007`.

Verify group absence and zero demo soft-delete records. Preserve Pages, candidate
releases, and historical evidence branches. Old assets are not trusted rollback targets
after the old APIM release-state history has been deleted.

### Execution order

| Lab | Action | Checkpoint |
| --- | --- | --- |
| 0 | Preview and apply Initial setup | Five groups, nine identities and environments |
| 1 | Deploy shared, apply PostRegistry, provision dev and prod | Fixed deployments and manifests |
| 2 | Validate bundle and overrides; open a practice PR | Green checks; close without merging |
| 3 | Dispatch baseline release from main | Both environments clean on one candidate |
| 4 | Promote baseline-a to candidate-b through a PR | Dev first, prod after approval |
| 5 | Edit dev policy in the portal and extract | Review branch changes policies only |
| 6 | Rollback, roll forward, refusal and failure tests | Prod protected; dev reconciled to clean |
| 7 | Verify AI resources, roles, model and blocklist | Keyless data access and pinned model |
| 8 | Run live AI gateway tests | Authentication, quotas, safety and metrics pass |
| 9 | Promote ai-b and lower the prod quota | Approval-separated versions and showback |
| 10 | Teardown both and complete Owner cleanup | Empty demo scope |

The current repository includes AI infrastructure and the AI bundle from the start.
Labs 7 and 8 verify resources already deployed by the current workflows. Older screenshots
can show the smaller pre-AI bundle.

### Evidence runs

* [Fresh run started 2026-10-08, timestamps in UTC](APIM-007-Evidence-2026-10-09)

Each dated record links the actual runs, candidate tags, command output, portal views,
live API responses, and final teardown results.
