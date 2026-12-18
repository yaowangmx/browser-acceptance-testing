---
name: browser-acceptance-testing
description: Plan and run real-browser acceptance tests for web applications. Use for end-to-end project validation, module testing, change-based testing, or defect regression across customer pages, admin consoles, APIs, and data stores. Track evidence, progress, and results per case.
metadata:
  author: Yaowang
  version: "1.2.2"
---

# Browser acceptance testing

Agree on scope, perform real actions, and record evidence that another tester can verify. Use English by default. Honor the user's language and report format.

- **Requirements**. Live testing needs authorized browser control, such as a built-in browser, extension, or existing Playwright setup. Planning needs no browser. This skill supplies no drivers, framework, accounts, or credits.
- **Scope**. Default to full-stack, end-to-end coverage for a project request. Respect explicit limits to a module, workflow, change, or defect.
- **Depth**. Choose smoke, full acceptance (project default), or regression.
- **Mode**. A test request includes design and execution. Deliver only a plan if requested. Wait for review when specified. Resume or recheck from saved evidence.
- **Artifacts**. Maintain the agreement, progress log, and report throughout the run. Include results, defect evidence, diagnostic reasoning, suggested fixes, gaps, spending, and restoration.

## Choose the current stage

Start new work at stage 0. For existing work, follow the recovery instructions below before entering the unfinished stage. Open the relevant guide and follow its required reading, steps, and checks. Enter stage 5 whenever an anomaly appears, then return to the interrupted step.

| Stage | Task | Required record |
| --- | --- | --- |
| [0 Agreement](references/stage-0-agreement.md) | Set scope, environment, identity, spending, and recheck permissions | Agreement and open questions, including cross-system dependencies of selected modules |
| [1 Environment](references/stage-1-environment.md) | Verify source version, services, browser, and supporting tools | Connection evidence or specific gaps and setup needs for each component |
| [2 Analysis](references/stage-2-analysis.md) | Trace behavior, pages, controls, configuration, and calls | Capability and control inventories, states, permissions, data needs, outcomes, and unknowns |
| [3 Cases](references/stage-3-cases.md) | Derive normal, boundary, exception, and permission cases | Feature → control → test point → case, independent expectations, data, evidence locations, and dimensions |
| [4 Execution](references/stage-4-execution.md) | Act in the browser, reread the same record, verify effects and the next step | UI, business, and data results. Save and reread each update. Check gaps after each batch. |
| [5 Findings](references/stage-5-findings.md) | Classify, rate, diagnose, and recheck as agreed | First evidence, confirmed and pending findings, possible fixes, gaps, case links, and totals |
| [6 Delivery](references/stage-6-delivery.md) | Restore data and reconcile the run | Consistent totals, report, evidence, actual coverage, gaps, support requests, and restoration status |

## Working rules

- Load this entry, the current stage, and required sections on demand. Resolve paths from the skill root and Markdown links relative to the containing file. Read required and applicable sections including subsections. Continue truncated output or read the whole file if section selection is unavailable. Record inaccessible rules as gaps.
- Save the stage, sections read, missing requirements, and next action at each checkpoint. Reread rules lost from context or changed since the last run. Reuse confirmed information.
- During execution, after saving, reporting progress, or answering a status question, select the next authorized executable case and act immediately. Check gates yourself. Continue independent work around blockers. If only pending jobs remain, wait and read their original IDs. Ask only for missing information, necessary user action, or new authorization. Never require a routine “continue”.
- Discover behavior from goals, rules, and real entry points. Use checklists to find omissions. Trace the contract, meaningful differences, cases, actual consequences, and remaining gaps. Expand beyond listed checks when project evidence warrants it, within existing permissions.
- Judge depth by covered rules, complete workflows, and evidence. New states, entry points, rule differences, contradictions, or weak passes require follow-up. Time, case counts, screenshots, and completed checklists cannot establish completeness.
- Keep case definitions and statuses exclusively in this run's report. Keep discoveries, logs, ledgers, and checkpoints in progress. Save significant events immediately and verify by reading back. If saving fails, pause new spending and mutations and request support.
- Stop only when scope is complete, the user stops the run, an agreed run-wide condition or deadline is reached, or remaining prerequisites are still unavailable after asking. A local cap stops only related spending. A quiet batch, one successful path, or a nearly full context is no reason to stop. Report partial results and required support when blocked.

## Operating boundaries

Explicit permission can change operational scope. Evidence must always be authentic and conclusions must stay within it.

1. **Spending**. Never trigger cash, balance, points, quota, paid generation, metered APIs, payments, or paid messages by default. Record authorized action, environment, target, unit, and total cap. Quote any explicit waiver of a numeric cap. Still consider necessity, unit cost, and stop conditions. Never retry indefinitely. Track units separately without conversion. Clarify vague allowances such as “a little”.
2. **Uncertain outcomes**. After a timeout or lost receipt for a write or charge, query the original object ID. Retry only after confirming failure and sufficient remaining allowance.
3. **Environment**. Without permission, do not start or restart development, build, preview, watch, or container services, switch branches, reset workspaces, commit, push, edit application code, write directly to databases, or deploy.
4. **Secrets**. Never request or record passwords, tokens, verification codes, or complete connection strings. Users handle login, QR scans, and verification on the page.
5. **Production**. Stay read-only unless the user authorizes each specific mutation or charge.
6. **Evidence**. Screenshots alone, code, API calls, and testimony cannot establish live browser execution. Never invent data, durations, logs, or paths. Cite observations, measurements, inspected code, or verified contracts. Mark unknowns “Unverified” with the evidence needed or next check. Reproduction establishes a symptom. Causes, ownership, impact, and outcomes require separate proof.
7. **Restoration**. Compare original, test-written, and current values. Stop and record conflicts. Never wipe databases or delete audit history.
8. **Tools**. Prefer user-specified or existing tools. Recheck permissions, environment, and identity before switching. Never bypass restrictions or install dependencies without permission. Continue independent analysis if browser work is blocked.
9. **Security**. Limit checks to non-destructive observations with authorized test accounts and run-specific data. No vulnerability scanning, brute force, load testing, or exploitation.

## Canonical case statuses

| Status | Use when | Exclusions |
| --- | --- | --- |
| Passed | Every applicable check has sufficient evidence and no related confirmed defect | Happy path alone, page inspection alone, or missing evidence |
| Failed | A confirmed defect violates acceptance criteria | Unconfirmed observations |
| Partial | Some scenarios or layers ran, or evidence is incomplete | — |
| Blocked | A required account, permission, data set, tool, or authorization is missing | — |
| Not run | Execution has yet to start | — |
| N/A | The layer has no role, e.g. UI for an API-only case | Missing access, tools, or data |

Evaluate applicable layers in order. Any failure means Failed. All passing means Passed. Some execution without complete success means Partial. Missing prerequisites preventing execution mean Blocked. Otherwise use Not run. Record explicit exclusions separately from cases.

## Recovery and version changes

Read the agreement, progress checkpoint, report status and summary, active and pending cases, associated findings, and evidence. Recheck environment, running build, identity, uncertain operations, allowance, and outstanding restoration. Reopen the current guide and required sections. Never replay actions from a chat summary.

Read large reports by ID and section. Expand when links are missing, records conflict, or impact is unclear. Reconcile all cases and totals at closeout. Recovery never waives specialist checks.

For build changes, reassess earlier results under [Browser execution](references/browser-testing.md) §11 before carrying passes forward or closing defects. Collaboration is optional and follows [Stage 4](references/stage-4-execution.md). For provenance or release reviews, see [Third-party notices](references/third-party-notices.md). References confer no tools or permissions.
