# Test progress

Use this file for recovery, handoff, and restoration. The report owns case definitions and statuses. Adapt fields and remove illustrative rows.

| Section | Update rule |
| --- | --- |
| 1 Checkpoint | Replace at every save |
| 2 Analysis | Start in stage 2 and extend as discoveries arise |
| 3 Execution log | Append after each case or significant event. Preserve history |
| 4 Spending and 5 Data changes | Record immediately |

## 1. Checkpoint

- Last save with time zone, last synchronized case, readback result
- Stage — analysis, design, execution, recheck, waiting, closeout, closed
- Current guide, sections and versions read, required reading outstanding. Index only
- Current case and next action
- Page, role, browser, group and tab IDs, ownership, original viewport. Update on creation
- Running build and evidence, changes since prior batch, affected cases
- Uncertain operations with object ID, time, and verification method
- Approved, used, and remaining allowance
- Pending restoration under §5
- Open questions and answers
- Unsaved entries and recovery plan or None

After interruption or context loss read this section, the agreement, report status and summary, active and pending cases, and linked evidence. Verify environment, build, identity, uncertain outcomes, and remaining permissions. Reopen the current stage through [SKILL.md](../SKILL.md) and reread missing rules. Read by ID in batches, expanding around ambiguous links or contradictions. Reconcile everything at closeout. Never repeat actions based on chat summaries.

## 2. Scope analysis

### 2.1 Components

| Component, service, store | Entry and environment | Responsibility | Method | Scope decision and basis | Missing conditions and requested help |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.2 Capabilities

Record goal, prerequisites, input, rules, outcomes, and sources. Cross-reference paths, states, permissions, and workflow definitions. Flag unknown rules. For static content specify audience, copy, and display conditions.

| Capability ID | Contract and basis | Component | Page or admin entry | API or job | Object and state | Type A–O | Scope and rationale | Cases |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Example CAP-01 | Create an order owned by the confirming customer. Check agreed pricing or flag unknowns. See §§2.4 and 2.6 | Customer and admin | Checkout and order management | POST /api/orders | Order pending payment → paid → complete | A, G, J | Included, core flow | TC-ORD-001–012 |

### 2.2.1 Pages and content

Follow [Site content](../references/site-content.md). Separate applicability from existence and retain missing required modules.

| Module or page family | Basis and open questions | Audience, role, locale | Actual location, URL, entry or search limits | Sources and evidence | Cases |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.2.2 Environment matrix

Follow [Environment configuration](../references/environment-config.md). Omit secrets and distinguish source evidence from runtime facts.

| Setting and consumer | Environment, unit, build | Expected use and ownership basis | Source, overrides, fallback, effective stage | Evidence level and redacted facts | Missing help or next check | Cases |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

### 2.3 Critical call paths

| Flow or changed behavior | Entry → request → route and method → authorization → service branch → data changes → terminal state, with file and line | Branch condition | Success and failure signals | Cost | Unknown steps |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.4 State table

| Object | Current state | Action | Role | Allowed? | Target state | Customer visibility | Case |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

### 2.5 Permissions

| Capability or action | Signed out | Regular user | Another user's object | Admin | Other roles |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.6 End-to-end outcomes

| Flow | Actor and conditions | Object and states | Final outcome | Invariants including amount, count, owner, uniqueness | Failure or cancellation expectation | Cases |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

### 2.7 Test data

| Scenario group | Count, state, owner, distinguishing values | Reuse or create | Naming | Protected records | Side effects |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.8 Analysis completeness

- Requirements, settings, implementations, and tests reviewed and why
- Entry variants, contract differences, and sampling basis
- Pending capabilities and reasons
- Omissions found during execution and triggering evidence
- Rules, states, controls, and data changes traced back to points, cases, and proof. Unmapped or weak evidence
- Next tests or support requests with rationale and independent paths

### 2.9 Rules, risks, and design

Follow [Test design](../references/test-design.md). Reference existing matrices. Keep case definitions and results in the report.

| Rule, risk, capability IDs | Verified basis and impact | Priority rationale | Method, partitions, boundaries, conditions, transitions or combination strength | Samples and limits | Cases or questions |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 2.9.1 Interactive controls

Follow [UI review](../references/ui-review.md) §§1.1–1.2. Record discovery and ownership here. Keep test points, mappings, and results in the report. An initial snapshot cannot establish full coverage.

| Capability | Stable control ID | Page, region, role, state, viewport | Type, name, location | Visibility conditions and actions | Observed or pending with evidence | Sample, deduplication and scope basis | Report point ID or gap |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

- Page, region, and state combinations checked
- Unreached roles, states, dynamic regions, and support needed
- New controls and pending links this batch

### 2.10 Exploration

| Goal and risk | Initial role, build, data | Actual path and evidence | New cases and findings | Unexplored areas and reasons |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 3. Execution log

Append one entry per event.

```markdown
### YYYY-MM-DD HH:mm:ss UTC | TC-xxx-000 | Passed / Failed / Partial / Blocked
- Running build
- Component, page, role, viewport
- Action, expected changes, invariants, case reference
- Page choice → request → response fields → display and reread
- Object ID and reread. For async work record acceptance, query HTTP and business codes, job state, output, timestamps, and evidence separately
- Console and network anomalies
- Evidence location
- Spending and data changes
- Finding IDs
- Gaps and reasons
- Report synchronized and reread, or reason pending
- Next step and linked points for new branches, contradictions, or outstanding assertions
```

## 4. Spending ledger

Use redacted business fields or N/A.

| Time | Case | Action and service | Object ID | Authorization and cap | Amount or credits before → after | Outcome, uncertainty, verification |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

Check the original operation before any retry. Record unknown IDs explicitly. Template names cannot replace job IDs. Separate UI, task, charge, and refund evidence. Append corrections with basis and report reference.

## 5. Data change ledger

| Object ID and type | Case | New or original value | Test value | Current before restoration | Method and result | Reread evidence | Conflict or retention reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

Restore when current equals test value. Leave original values alone. Otherwise pause that object and ask. Deleting a visible record proves nothing about refunds.

## 6. Batch handoff

- Case range and build
- Completed, unfinished, blocked, reasons
- Unknown outcomes, spending, data changes
- Permissions and available support
- Browser and other session state
- Next batch

## 7. Verification limits

List unexecuted checks, prerequisites, and affected scope. For blockers include dependencies, failure evidence, help requested, and release conditions. Explain independent untested flows separately.
