# Web acceptance test report

Create at the start with status In progress. Update after each case and reconcile at closeout. Map required fields into the user's preferred format. Record actual results only. Explain N/A sections. Remove examples before delivery.

## 0. Report status

- Run ID
- Status — In progress or Closed. Closing does not imply acceptance
- Mode — plan only, design and execute, resume or recheck
- Design — draft, partial, or complete for agreed scope. Identify missing workflows, branches, dimensions, and grounds separately from execution
- Current stage and interim conclusion
- Created, updated, time zone
- Agreement and progress locations
- End time and stop reason if closed

## 1. Summary

- One-sentence conclusion and limits for project, module, smoke, or regression
- Components, page families, and features tested
- Key findings by severity with IDs and brief descriptions
- Recommended priorities and reasons
- Verified fixes
- Gaps by module with case IDs, tested behavior, missing points, and retest prerequisites
- Required decisions or support

## 2. Scope, environment, and methods

- Project and related systems
- Scope, depth, inclusions, exclusions, user wording
- Source, UI, APIs, demos, documents, and analysis locations
- URLs and environment types
- Branch, commit, local changes, running build and evidence
- Actual start and end dates, times, and zone
- Browser tool and version, connection check, browser, viewport
- Live browser, API, read-only database, isolated checks, or code review
- Roles and aliases without credentials
- Skill version

## 3. Component coverage

| Component, service, store | Responsibility | Cases | Actual verification and method | Result | Gaps and support |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

Limit frontend-only conclusions accordingly. Inaccessible data may still be applicable.

## 4. Cases and three-layer results

This is the sole record of case definitions and statuses. For every assertion record proof or an explicit gap. Update original rows after follow-ups and recalculate totals. Include expected changes, invariants, source of truth, observation point, and completion signal. Reference progress for methods, samples, and priority rationale. Show monetary and quota balances before and after or reference the ledger.

| ID | Component and module | Priority | Role, data, state | Action | Acceptance criteria | UI | Business | Data | Overall | Evidence, object ID, build | Finding | Gaps and notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Example TC-ORD-003 | Customer orders | P0 | User A signed in, test order 123 belongs to B | Open /orders/123 | Deny access or return 404 without disclosing B's details | Passed | Failed | N/A | Failed | UI denied access, but GET /api/orders/123 returned 200 with B's phone field. Redacted capture TC-ORD-003-1403.png | BUG-20261109-002 | — |

Any applicable failure means Failed. All applicable layers passing means Passed. Incomplete execution or evidence after some execution means Partial. Missing prerequisites preventing execution mean Blocked. Otherwise use Not run. Reserve N/A for irrelevant layers. State explicitly when no direct database check occurred.

### 4.1 Required depth and evidence

Use [Test design](../references/test-design.md) to cover reachability, operability, rules, completion, resilience, and target environment. Reference primary cases without rescoring or duplicating them.

| Capability or risk | Target aspects and basis | Cases | Actual proof, method, evidence | Shortfall, next test or support |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### 4.2 Feature → control → test point → case

Reuse capability and control IDs from progress. Define points and many-to-many mappings here. Keep distinct rules separate. Reference primary cases for status. Explain N/A for noninteractive work. Missing permission or verification remains a gap.

| Capability | Control, page, role, state | Point ID | Behavior, expectation, basis | Case IDs | Exclusion basis, missing links, prerequisites or evidence |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

- In-scope controls missing points and why
- Points without cases and help needed
- Unreached states, roles, and limits of enumeration

## 5. Dimension coverage

Decide every row under [Test dimensions](../references/test-dimensions.md). Applicable dimensions without cases mean incomplete design. Unexecuted or blocked cases are execution gaps. Tool limitations do not waive design.

| Dimension | Applicability and basis | Cases | Result | Gaps |
| --- | --- | --- | --- | --- |
| A Forms and inputs |  |  |  |  |
| B Lists, search, filters, sorting, pagination |  |  |  |  |
| C Details and display |  |  |  |  |
| D Login, registration, sessions |  |  |  |  |
| E Permissions and ownership |  |  |  |  |
| F Uploads, downloads, exports |  |  |  |  |
| G Payments, billing, credits, quotas |  |  |  |  |
| H Async jobs, generation, queues |  |  |  |  |
| I Admin CRUD |  |  |  |  |
| J Review, publishing, transitions |  |  |  |  |
| K Notifications and outbound messages |  |  |  |  |
| L Settings and feature flags |  |  |  |  |
| M Navigation, routing, page state |  |  |  |  |
| N Languages, regions, formatting |  |  |  |  |
| O Editors, preview, rich text |  |  |  |  |
| X1 Visuals, interaction, usability |  |  |  |  |
| X2 Compatibility and responsiveness |  |  |  |  |
| X3 Basic accessibility |  |  |  |  |
| X4 Console and network |  |  |  |  |
| X5 Non-destructive security checks |  |  |  |  |
| X6 Pages and cross-stack content |  |  |  |  |
| X7 SEO |  |  |  |  |
| X8 Web performance |  |  |  |  |
| X9 Effective environment configuration |  |  |  |  |
| Project-specific risks |  |  |  |  |

## 6. Critical workflows

Repeat per flow. Keep one business object throughout.

### Workflow name

- Cases and object ID
- Ultimate goal, actor, starting and terminal states
- Invariants such as ownership, count, amount, units, benefits, uniqueness
- Call path, key branches, execution evidence, and unknowns

| Step | Actor and prior state | Action and expectation | Observed state, reread, invariants | Evidence, wait window, blocker |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

- Output opened and inspected, contents and fields
- Spending and important transitions
- Failure, cancellation, and recovery outcomes and side effects
- Conclusion and outstanding handoffs. For pending work include original job or object, last observation time and state, next check condition

## 7. Defects and observations

### 7.1 Defect summary

| ID | Title | Severity | Category | Component and module | Cases | Recheck status | Resolution status |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

### 7.2 Defect details

Repeat for each confirmed defect. Apply the same standard to shared and application-specific components. Identify ownership and required maintainers where verified.

```markdown
### BUG-YYYYMMDD-### [Module] [Page] Action under condition produced actual result instead of expected result
- Severity, category, component, module
- Environment, build, role, viewport, object ID
- Numbered reproduction steps with prerequisites and evidence per step
- Expected result and basis in requirements, demo, contract, or standard
- Actual assertions → evidence → unknowns. Separate UI response, business outcome, and costs
- Occurrences out of attempts or reason for no repeat
- Verified impact
- Screenshots, redacted request and response summaries, data reread
- Console → request → response → data → environment → source
- Verified responsible layer and location with evidence, or Diagnosis pending
- Missing proof and next check
- Evidence-based fix direction or Diagnosis pending
- Post-fix verification and regression cases
- Developer questions
- Recheck and resolution status
```

### 7.3 Observations (OBS)

| ID | Location and symptom | What prevents confirmation | Question for user | Cases | Status |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 7.4 Suggestions (SUG)

| ID | Location | Suggestion | Benefit | Basis |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### 7.5 Environment or test data issues (ENV)

| ID | Symptom | Basis | Affected cases | Next step |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 8. UI review

Follow [UI review](../references/ui-review.md). Assess visuals separately from functional success. Mark incomplete states or regions Partial. Identify design basis, viewports, themes, representative pages, and uncovered variations.

| Page family and URL | Role, viewport, state | Layout | Feedback | Information quality | UI result, evidence, gaps |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

## 9. Specialist results where applicable

### 9.1 Console and network

| Page or action | Runtime error, rejected promise, resource, 4xx/5xx, CORS, timeout, HTML for JSON, duplicate request, or field mismatch | Details | Project issue? | Linked IDs |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### 9.2 Basic security

| Check | Method and boundaries | Result | Linked IDs |
| --- | --- | --- | --- |
|  |  |  |  |

### 9.3 Compatibility and responsiveness

| Viewport and browser | Page family | Result | Linked IDs |
| --- | --- | --- | --- |
|  |  |  |  |

### 9.4 Basic accessibility

| Keyboard, focus, name, label, alt, color | Page family | Result | Linked IDs |
| --- | --- | --- | --- |
|  |  |  |  |

### 9.5 SEO

- Domain, environment, basis for public and excluded URLs, full inventory or sample
- Indexing and search evidence source, time, access, or Unverified

| Case, URL or file | Check and expectation | Observation and difference | Dated evidence | Result and gaps |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Technical success cannot prove indexing or rankings. Expected development noindex is valid.

### 9.6 Web performance

Record version, build, device, network, CPU, cache, data volume, and tool.

| Case, URL, action | Direct observation, lab, or field source and time | Metric, raw value, unit, aggregation | Criterion and source | Outcome, bottleneck evidence, gaps |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Never report a single reading as field p75, TBT as INP, missing values as zero, or development data as production results.

### 9.7 Page and content completeness

Reconcile the expected inventory under [Site content](../references/site-content.md). Keep missing modules in scope. Reference cases without duplicating counts or statuses.

| Case | Expected module and basis | Actual location, URL, role, locale | Entries and sources checked | Response, body, recovery and evidence | Missing or unverified items |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 9.8 Cross-stack copy and meaning

| Case | Component, module, role, language, state | Actual wording and location | Expected meaning and basis | Comparison with configuration, API, data, notifications, exports | Impact and unknowns |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### 9.9 Effective environment configuration

Use [Environment configuration](../references/environment-config.md). Distinguish source, deployment, and runtime verification. Omit secrets.

| Case | Environment, unit, build | Setting and expectation basis | Sources, overrides, fallback, effective stage | Redacted value or ownership, evidence level and reference | Impact, gaps, support |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

## 10. Rechecks and regression

- Recheck method, user instruction, scope, limits
- External feedback source, environment, build, object, time, original evidence, and independent verification boundary. Label secondhand claims

| Defect ID | Initial conclusion | Rechecked and why | Steps | Confirmed, not reproduced again, false positive, insufficient evidence, or unchecked | Correction and impact |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

Verified fixes — record each BUG ID, fix source and build, deployed build proof, retest outcome, evidence, and residual risk, or N/A.

| Baseline ID | Prior status and reproduction conditions | Verified fixed, persists, newly observed, untested, or pending | Fix and running builds | Evidence or reason untested |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Absence alone cannot establish a fix. First observation cannot establish when a defect was introduced.

## 11. Gaps and limits

| Cases | Uncovered branch or check | Cause, dependency, evidence | Missing prerequisite, help requested, recovery and verification |
| --- | --- | --- | --- |
|  |  |  |  |

Separate runtime, controlled responses, isolation tests, and source facts. Mark unknowns Unverified.

## 12. Spending and restoration

- Authorized and prohibited costs, basis and caps
- Actual amounts, credits, counts, unknowns or None. Link spending ledger
- Uncertain operations and verification method
- Irreversible effects including sent messages and charges
- Created or changed records, restoration outcome, reread depth, evidence, and change ledger
- Conflicts, retained data, and reasons

## 13. Source analysis when available

- Files and call paths
- Actual transitions and business rules
- Code findings separate from live results, plus authorized repairs and retests if applicable

## 14. Statistics

- Actual start, end, time zone, batches, elapsed time calculation, verified wait time
- Unique total = Passed + Failed + Partial + Blocked + Not run + N/A. Give each count
- UI controls observed, mapped, executed, and meeting criteria by stable ID. Separate pending and unreachable conditions. Mapping proves neither execution nor passing
- Rule, transition, permission, and combination coverage with separate denominators, sources, evidence, samples, and gaps
- Applicable = total minus N/A
- Execution coverage = applicable cases with actual execution records / applicable cases
- Complete execution = cases with every applicable assertion executed against criteria with evidence / applicable cases. Even a Failed case needs all assertions for this numerator
- Acceptance rate = Passed / applicable cases
- Cases by component, listing IDs. Deduplicate across components for totals
- Unique defects by Critical, High, Medium, Low, Informational and by unresolved, fixed awaiting verification, verified
- Separate OBS and SUG counts

Count parents or children at one level only. Exclude explicit exclusions. Count retests and added evidence once. Remove stale passes needing reruns from current passes. Use N/A for zero denominators and “Not calculated” with a reason for unknown denominators. Document any required user convention.

## 15. Closeout checklist

- [ ] Trace contracts, controls, states, and changes back to cases and evidence. Base totals on agreed scope including pending rules.
- [ ] Data distinguishes outcomes. Independent expectations support conclusions beyond toasts, successful retries, or ratios.
- [ ] Confirmed violations imply Failed. Otherwise distinguish Partial, Blocked, and Not run.
- [ ] Finding IDs and specialist failures match cases. Corrections update titles, severity, summary, flows, ledgers, and retest advice while preserving first evidence.
- [ ] Separate query errors from job and refund outcomes. State terminal, cost, dependency, and external evidence limits.
- [ ] Identify verification depth for each claim across page, API, database, and admin.
- [ ] Recalculate deduplicated statistics from details. Keep unverified assertions visible. Use actual timestamps.
- [ ] Decide every dimension and map all applicable dimensions to cases.
- [ ] Verify all four mapping levels. Explain missing controls, points, dynamic regions, and unreachable states. Clicks or mappings alone cannot establish success.
- [ ] List residual risks without claiming zero risk.
- [ ] Complete rechecks or list pending decisions.
- [ ] Verify restoration or document exceptions.
- [ ] Validate redacted evidence links. Explain any remaining temporary files.
- [ ] Confirm closure of run-owned groups and tabs, preserve others, and record retained IDs, reasons, and handoff or N/A.
- [ ] Reconcile expected pages, content, and copy against business meaning. Link gaps to cases or questions.
- [ ] Record configuration evidence levels and gaps per environment and deployment unit. Require production evidence for production claims.

## 16. Evidence and artifacts

- Report, agreement, and progress paths and save status
- Retained redacted evidence
- Temporary files removed or summarized
- Browser cleanup verification, retained tabs and reasons

Keep credentials and unredacted personal data out. Never publish automatically.
