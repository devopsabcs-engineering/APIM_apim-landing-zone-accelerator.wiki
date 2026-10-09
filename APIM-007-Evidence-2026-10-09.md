---
title: APIM 007 fresh-run evidence
description: Dated execution record after a verified clean-slate reset.
---

## Evidence from a fresh deployment

This run began on 2026-10-08 local time (2026-10-09 UTC). The previous demo was fully
torn down before new lab infrastructure was created. Older screenshots are not reused
as proof of this run.

> [!IMPORTANT]
> Labs 0 through 10 are complete. AI-b promotion, showback, final teardown, and the
> exact-scope Owner cleanup have been verified. The Azure demo is no longer deployed.

Return to [the complete lab entry](APIM-007-Labs) for prerequisites and execution order.

### Capture methods

| Source | Method |
| --- | --- |
| Console | Actual output saved, redacted, and rendered as a terminal image |
| GitHub | Actual run and PR pages linked to their execution IDs |
| Azure Portal | Loaded signed-in blades, filtered to this demo |
| APIs and applications | Real browser views and HTTP calls against rebuilt endpoints |
| Telemetry | Queries against this deployment's Log Analytics workspace |

Identifiers, tenant names, usernames, emails, and keys are masked before publication.
Resource names, run IDs, public endpoints, and candidate hashes tie the evidence together.
Subscription keys and access tokens are never printed.

### Timeline

| Milestone | Execution | Result |
| --- | --- | --- |
| Initial teardown, both environments | [37869427430](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37869427430) | Removal and verification passed |
| Owner cleanup | Exact purges, permanent workspace deletion, five group deletions | Clean slate verified before setup |
| Fresh Initial setup | Owner PowerShell script, preview followed by apply | Groups, identities, and environments recreated |
| Shared registry | [37872946154](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37872946154) | Succeeded |
| Dev infrastructure | [37873339705](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37873339705) | Succeeded |
| Prod infrastructure | [37873343059](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37873343059) | Succeeded |
| Bilingual instruction fixes | [PR 42](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/42) | Checks passed; merged without starting an early release |
| Lab 2 practice PR | [PR 43](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/43) | Checks passed; closed without merging |
| Fresh baseline release | [37875890370](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37875890370) | All jobs passed; both environments clean on candidate 22 |
| REST/SOAP promotion review | [PR 44](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/44) | Checks passed; merged |
| Candidate-b release | [37879594209](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37879594209) | Passed; both clean on candidate 23 |
| Dev policy extraction | [37882072286](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37882072286) | Passed; one policy projected |
| Extraction review | [PR 45](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/45) | Checks passed; closed without merging |
| Trusted baseline rollback | [37883118854](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37883118854) | Passed; both clean on baseline candidate 22 |
| Extraction refusal during rollback | [37883732599](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37883732599) | Expected refusal before extraction |
| Normal main roll-forward | [37884090429](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37884090429) | Passed; both clean on candidate 25 |
| Nonexistent rollback tag | [37884093166](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37884093166) | Expected refusal at Download candidate |
| Old release absent from fresh history | [37884095880](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37884095880) | Expected trusted-hash refusal |
| Deliberate failing dev gate | [37885513229](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37885513229) | Expected gateway failure; dev dirty, prod unchanged |
| Normal reconciliation after failure | [37886179491](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37886179491) | Passed; both clean on candidate 29 |
| Idempotent dev AI infra rerun | [37888013250](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37888013250) | Passed; released images and state preserved |
| Idempotent prod AI infra rerun | [37888015741](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37888015741) | Passed; released images and state preserved |
| AI-b promotion review | [PR 48](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/48) | Checks passed; merged |
| Final AI-b release | [37888733842](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37888733842) | Passed; both clean on candidate 30 |
| Final all-environment teardown | [37890192263](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/actions/runs/37890192263) | Both Remove and Verify steps passed |
| Final Owner cleanup | Read-only absence checks after cleanup | Five groups absent; matching tombstones, budget, environments, and enablement variables all zero |
| Next-run starting-state reset | [PR 49](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/49) | Checks passed; merged with release suppressed |

### Reset before Lab 0

The teardown workflow derived the exact inventory from fixed deployments, checked
ownership tags, removed only those IDs, and verified removal in both environments.

![Both teardown jobs passed](images/run-2026-10-08/00-initial-teardown.png)

![Initial teardown in GitHub Actions](images/run-2026-10-08/00-teardown-github.png)

Owner cleanup removed two APIM tombstones, four AI account tombstones, and two workspaces
before deleting their groups. It also removed the registry, identities, scoped roles,
budget, nine GitHub environments, and two enablement variables. Resource providers stay
registered and unrelated resources are preserved.

Before fresh setup, all five exact group checks returned false. There were zero matching
soft-deleted resources, demo budgets, and 007 GitHub environments.

![Verified clean demo scope](images/run-2026-10-08/00-clean-slate.png)

### Lab 0 setup and tooling

The terminal used official portable Node.js 22.23.3, verified against its published SHA256,
without replacing the machine-wide Node.js 26 installation. The pinned APIops CLI installed
with no engine warning.

![Actual tool versions and package installation](images/run-2026-10-08/01-tools.png)

Setup was previewed with WhatIf and applied with real inputs. Solo review was chosen for
this lab, retaining the required reviewer, main-only branches, and disabled admin bypass.
The initial terminal invocation stopped before enablement; an idempotent rerun completed
setup and verified its protections.

![Fresh setup checkpoint](images/run-2026-10-08/01-setup-checkpoint.png)

![All nine exact environments and protections](images/run-2026-10-08/01-all-environments.png)

### Lab 1 infrastructure

Shared registry deployment passed. PostRegistry was previewed and applied before dev/prod
dispatch, setting AcrPull-only assignment conditions and required registry variables.
Both fresh infrastructure runs succeeded. The exact inventories include Basic v2 APIM,
App Service backends, monitoring, and the AI accounts in each environment.

![Successful runs and deployed inventory](images/run-2026-10-08/02-infrastructure.png)

![Fresh target manifest hashes and gateways](images/run-2026-10-08/02-manifests.png)

![Actual backend URLs and Basic v2 status](images/run-2026-10-08/02-backend-endpoints.png)

Native Edge captured the loaded portal blades at 1600 by 1000. The embedded browser
initially returned an APIM extension error; blank or loading views were rejected.

![Dev APIM overview in Azure Portal](images/run-2026-10-08/02-portal-dev-apim.png)

![Dev resource-group inventory in Azure Portal](images/run-2026-10-08/02-portal-dev-resources.png)

### Lab 2 bundle and practice review

The current bundle has 28 expected files and includes the AI gateway. Candidate validation,
all 123 unit tests, and override generation for both manifests passed.

![Bundle validation and override hashes](images/run-2026-10-08/03-bundle-checks.png)

The unit-test result is captured separately to avoid PowerShell's mixed-object table
formatting hiding its counts.

![All 123 unit tests passed](images/run-2026-10-08/03-unit-tests.png)

Practice branch `feature/4826-lab2-weather-header` added exactly one response header.
PR 43 passed every actual check and was closed without merging, leaving main's baseline
unchanged for Lab 3.

![Actual practice policy diff](images/run-2026-10-08/03-practice-diff.png)

![Practice pull request checks](images/run-2026-10-08/03-practice-checks.png)

![Actual practice PR closed without merging](images/run-2026-10-08/03-practice-github.png)

### Lab 3 completed baseline release

Run 37875890370 passed all seven jobs. Both gateways returned 200 with baseline-a,
and both release states were clean on `apim007-candidate-22-d51a86a`.

![Actual completed baseline run](images/run-2026-10-08/04-baseline-github.png)

![Both baseline gateways and clean states](images/run-2026-10-08/04-baseline-complete.png)

The new candidate's immutable assets and reviewed plan are tied to source `d51a86a`.
Archive SHA256: `fb7ee7bcac53d0ad0b5a2e93ae13cc101cd8250508f00e95dd0c82cec19b769f`.

![New immutable candidate](images/run-2026-10-08/04-baseline-candidate.png)

![Frozen candidate release assets](images/run-2026-10-08/04-baseline-release-assets.png)

![Reviewed baseline prod plan](images/run-2026-10-08/04-baseline-plan.png)

![Audited baseline prod approval](images/run-2026-10-08/04-baseline-approval.png)

The intermediate snapshot below predates prod publication: dev served baseline-a while
new prod returned 404. It is an observed transition, not the completed checkpoint.

![First-release intermediate state](images/run-2026-10-08/04-baseline-dev-before-prod.png)

The real Weather Swagger UI executed GET `/api/Version` and returned 200, version
`1.0.54554.0`. This is a live application screenshot, not a console rendering.

![Live Weather Swagger request and response](images/run-2026-10-08/04-weather-swagger.png)

### Lab 4 promotion review

Branch `feature/4827-candidate-b` changed only the Weather and SoftwareVersion release
headers from baseline-a to candidate-b. PR 44 passed all checks and was merged through
the normal PR route, automatically starting release 37879594209.

![Actual candidate-b pull request](images/run-2026-10-08/05-promotion-pr.png)

![Promotion PR checks](images/run-2026-10-08/05-promotion-pr-checks.png)

Before approval, both live calls returned 200 but their versions differed: dev served
candidate-b on candidate 23 while prod remained clean on baseline-a, candidate 22.

![Dev ahead of prod before approval](images/run-2026-10-08/05-dev-ahead-prod.png)

![The actual waiting prod deployment](images/run-2026-10-08/05-promotion-waiting-github.png)

The reviewed candidate-b archive hash was
`3e3e8330ac7ad39c73fb04c68d7b0019f310eb3d051a1bc40691ba518144f8a3`.
The archive and trusted hashes matched before approval.

![Reviewed candidate-b prod plan](images/run-2026-10-08/05-promotion-plan.png)

![Audited candidate-b approval](images/run-2026-10-08/05-promotion-approval.png)

![Both gateways clean on candidate-b after approval](images/run-2026-10-08/05-promotion-complete.png)

### Lab 5 deliberate drift and extraction review

The product list uses display name Team Retail, with ID team-retail. Automated portal
navigation to the product policy was unstable, so this run used an equivalent Owner ARM
update instead of pretending a portal save succeeded. The fallback checked exact dev
ownership, clean candidate 23, preserved the inbound quota policy, and used the current
ETag to avoid overwriting a concurrent edit. Only one outbound header was added.

![Guarded dev-only policy update and read-back](images/run-2026-10-08/06-dev-policy-drift.png)

A real retail model call returned 200 with x-demo-team retail and baseline-ai; its provider
reported 16 tokens. The subscription key was read internally and never printed.

![Live retail header from the model call](images/run-2026-10-08/06-retail-live-header.png)

Extraction passed every gate, secret scan, comparison, test, and branch push. Only the
Team Retail policy was projected. An XML semantic comparison confirmed that removing the
new header makes it equal to main; other diff lines are formatter changes.

![Successful fresh extraction steps](images/run-2026-10-08/06-extraction-run.png)

![The exact one-policy projected diff](images/run-2026-10-08/06-extraction-diff.png)

Generated branch apim007/extract-37882072286 remains unchanged as evidence. Its same diff
was reviewed on feature/4829-review-retail-policy, with a traceable work-item commit.
PR 45 passed all checks and was closed without merging. Only the deliberate dev header
was then removed, with the same ownership and ETag guards; prod was never changed.

![Extraction review checks](images/run-2026-10-08/06-review-checks.png)

![The deliberate dev drift restored](images/run-2026-10-08/06-dev-drift-restored.png)

### Lab 6 trusted rollback and protected refusals

Rollback used this fresh deployment's candidate 22, not an asset from the previous
deleted deployment. Build, push, and freeze were skipped. Dev returned baseline-a while
prod still returned candidate-b before the reviewed prod rollback was approved.

![Approval-separated rollback versions](images/run-2026-10-08/07-rollback-before-prod.png)

![Reviewed trusted rollback plan](images/run-2026-10-08/07-rollback-plan.png)

![Both gateways clean on baseline after rollback](images/run-2026-10-08/07-rollback-complete.png)

Extraction was then deliberately attempted while dev ran older baseline content. It failed
at Require dev to run main, and Extract was skipped, avoiding a review that would revert
newer bundle changes.

![Actual extraction refusal during rollback](images/run-2026-10-08/07-extraction-refusal.png)

Normal roll-forward created candidate 25 from main. Dev moved first, prod waited, the plan
was reviewed, and both ended clean with candidate-b after approval.

![Roll-forward version split before approval](images/run-2026-10-08/07-rollforward-before-prod.png)

![Reviewed roll-forward candidate and hash](images/run-2026-10-08/07-rollforward-plan.png)

![Both gateways clean after roll-forward](images/run-2026-10-08/07-rollforward-complete.png)

Two distinct refusal gates were observed, not inferred. The nonexistent tag passed syntax
resolution but failed at Download candidate. Existing old candidate 20 downloaded but was
refused at Resolve trusted candidate hash because its tag/hash was absent from the new
history. Both skipped Mark deploying and all prod work.

![Actual nonexistent and old-untrusted tag refusals](images/run-2026-10-08/07-untrusted-refusals.png)

![Actual trusted rollback run](images/run-2026-10-08/07-rollback-github.png)

![Actual nonexistent-tag failure run](images/run-2026-10-08/07-nonexistent-tag-github.png)

![Actual old-untrusted-tag failure run](images/run-2026-10-08/07-old-untrusted-tag-github.png)

The deliberate dev-gate run passed its AI checks, then failed at Gateway tests as intended.
Dev became dirty on candidate 28; Plan prod and Deploy prod were skipped. Prod stayed clean
on candidate 25. Normal reconciliation was then dispatched from main.

![Intentional failure isolated to dev](images/run-2026-10-08/07-simulated-gate-failure.png)

### Lab 7 AI infrastructure and controls

Both environments have ContentSafety and AIServices accounts in Canada East with local
auth disabled. Deployment chat uses gpt-4o version 2024-11-20, Standard capacity 10.
OpenAI User is scoped to the model account; Cognitive Services User is scoped to Content
Safety for APIM and the infra blocklist writer.

![Keyless accounts, pinned model, and scoped roles](images/run-2026-10-08/08-ai-infrastructure.png)

![Microsoft Foundry account in the portal](images/run-2026-10-08/07-portal-ai-account.png)

![Content Safety account in the portal](images/run-2026-10-08/07-portal-content-safety.png)

The original fresh infra jobs successfully deployed AI services and wrote the blocklist.
The Owner setup was previewed and rerun idempotently, retaining the original expiry and
solo-review controls. Its Bicep what-if did not deploy anything.

![Successful fresh blocklist creation steps](images/run-2026-10-08/08-blocklist-deployment.png)

![Actual idempotent AI setup rerun](images/run-2026-10-08/08-ai-setup-applied.png)

The extended-run quota check used a tiny finance request, with its key kept internal.
It returned 200 and 2988 remaining daily tokens; no quota limit or counter was reset.

![Observed remaining quota, without bypass](images/run-2026-10-08/08-finance-quota-check.png)

### Lab 8 live governance tests and metric baseline

The current AI bundle was already published by the earlier releases. A local test run
against dev resolved the workspace customer GUID and used RequireMetrics. It passed all
five checks: retail 200 with 20 tokens reported, missing key 401, finance burst 429 after
four calls, Content Safety 403 blocked, and six observed metric rows. Keys stayed internal.

![All five live AI gateway checks with required metrics](images/run-2026-10-08/09-ai-gateway-tests-dev.png)

The applied design deletes client keys before forwarding, uses managed identity for model
access, screens input with Content Safety, emits token metrics, and limits each team product.

![Actual API and finance product policies](images/run-2026-10-08/09-ai-policy.png)

Before AI-b promotion, real workspace queries already showed both products in both
environments: dev finance 2891 tokens and retail 154; prod finance 2194 and retail 78.
These are observed cumulative metrics for the query window, not a cost-reconciliation claim.

![Per-team token metric baseline in both environments](images/run-2026-10-08/09-token-metrics-baseline.png)

### Lab 9 AI-b promotion and token showback

PR 48 changed exactly the AI response release marker and the prod-only retail daily quota.
Semantic JSON comparison confirmed that dev, finance, TPM, model, and safety values stayed
unchanged. All PR checks passed before the automatic release started.

![Checked AI-b promotion review](images/run-2026-10-08/10-ai-promotion-pr-checks.png)

Before approval, real retail calls returned 200 in both environments: dev served ai-b
while prod still served baseline-ai. Dev retail daily quota remained 20000 and prod still
held its prior 50000 limit.

![Real model-call and quota split before approval](images/run-2026-10-08/10-ai-before-prod.png)

The signed-in run page displayed the prod plan's 5000 TPM and 40000-per-day retail limit.
Independently generated prod overrides had the same SHA256 as the plan and contained
40000; finance remained 500 TPM and 20000 per day.

![Actual waiting AI plan with the new prod limit](images/run-2026-10-08/10-ai-plan-waiting-github.png)

![Independently verified prod overrides and matching hash](images/run-2026-10-08/10-ai-prod-overrides.png)

Candidate 30 archive and trusted hashes matched:
`b4b2b852344eccf75cafcf84dda4e0dbbc5d1e051cbcebaf84db02c506f2f4af`.
The prod override SHA256 was
`6747d399c8ee1a3ea00fc61d68a999acd634192eb685b0f80c8698938088ad63`.

![Reviewed AI plan hashes](images/run-2026-10-08/10-ai-plan-hashes.png)

![Audited final AI approval](images/run-2026-10-08/10-ai-approval.png)

After approval, real model calls returned ai-b and both states were clean on candidate 30.
Prod retail daily quota was 40000 while dev remained 20000.

![Both live AI gateways and quotas after approval](images/run-2026-10-08/10-ai-promotion-complete.png)

![Completed final AI release in GitHub Actions](images/run-2026-10-08/10-ai-final-github.png)

![Immutable final AI candidate assets](images/run-2026-10-08/10-ai-immutable-release.png)

Final observed Total Tokens rows covered both products in both workspaces: dev finance
3302 tokens and retail 190; prod finance 3294 and retail 134. These are cumulative metric
totals in the query window, not reconciliation to an invoice or an assertion that the last
probe was already ingested.

![Actual final per-team token showback](images/run-2026-10-08/10-final-token-showback.png)

### Lab 10 final teardown

After the final model calls, clean states, prod quota, and token showback were captured,
run 37890192263 executed environment all. Prod teardown was explicitly approved. Both jobs
passed Remove resources by ID and Verify removal.

![Final dev and prod removal checks](images/run-2026-10-08/11-final-teardown-run.png)

The Owner cleanup was previewed for the exact soft-deleted APIM/AI records, two workspaces,
five tagged groups, budget, and GitHub setup objects. WhatIf host messages were not reliably
captured by the pipeline, so the record does not use an empty preview image as proof.
Read-only post-cleanup checks confirmed that all five exact groups were absent, with
zero matching APIM, AI, and workspace tombstones, demo budgets, GitHub environments,
and enablement variables. Both final teardown jobs were also confirmed successful.

![Verified final empty demo scope](images/run-2026-10-08/11-final-clean-slate.png)

The repository starting-state reset is isolated in
[PR 49](https://github.com/devopsabcs-engineering/APIM_apim-landing-zone-accelerator/pull/49).
After cleanup verification, it was merged as `f27cffeb` with `[skip ci]`, restoring
Weather/SOAP to baseline-a, AI to baseline-ai, and the prod retail daily quota to 50000
without starting another release. Immutable candidates and the generated extraction
branch remain evidence even after Azure is deleted.

### Instruction corrections

Matched English and French fixes in PR 42 address unsafe branch placeholders, historical
rollback tags after reset, run and gateway discovery, a leftover Lab 7 budget placeholder,
and setup reruns that could block solo approval again. Baseline bundle validation passed
for 28 inventory files, Pester passed 123 tests, updated snippets parsed, 17 language pairs
matched, and the strict MkDocs build passed before the PR was opened.

PR 46 corrected the Team Retail policy-edit fallback and workspace customer GUID lookup,
and made metric verification explicit. PR 47 corrected the documented failure steps for
nonexistent and untrusted rollback tags. Both corrections were applied in English and
French and passed review checks. The latest bilingual Pages deployment passed.
