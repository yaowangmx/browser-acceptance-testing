# Defect confirmation, severity, diagnosis, and fixes

Read immediately when a possible issue appears.

## 1. Preserve first evidence

Capture page state, screenshot if available, URL, viewport, role, build, environment, time and zone, relevant object, console, and requests. Record the shortest path from prerequisite through action to symptom. Save to report and progress before diagnosis.

## 2. Four questions

1. **What defines expected behavior?** Check requirements, demo, designs, API contract, comparable behavior, and applicable basic standards such as isolation, correct amounts, and usable rendering. With no basis record OBS and a specific question.
2. **Were prerequisites correct?** Match role, data, environment, build, and steps. Correct faulty test setup.
3. **Was the intended action performed?** Reread controls, focus, target, input, actual request, and completion signals. Record tooling gaps.
4. **What is the impact?** Identify affected users, blocked decisions, monetary, data, and security consequences. Qualify unknowns.

Check used versus remaining amounts and units, valid role differences, intentional development noindex, stale or unfinished downloads, extension logs, and changed contracts before attributing problems.

### 2.1 Separate symptoms, business outcomes, and causes

Record each assertion, evidence, and unverified portion separately. Match object, environment, version, and observation time. Follow [Browser execution](browser-testing.md) §§5 and 7 for jobs and billing. Verify ownership through actual destinations and data sources, and expectations independently through the governing contract. Check the observation method itself, including command target, arguments, output, and timestamps.

## 3. Classification

| Class | Criteria | ID and case effect |
| --- | --- | --- |
| Confirmed defect | Verified contract violation, unusable path, incorrect result or decision, data loss, financial or security issue | `BUG-YYYYMMDD-###`, Failed |
| Observation | Symptom with unclear rule, impact, reproduction, or proof | `OBS-###`, ask a precise question. Partial if it prevents passing |
| Suggestion | Usable behavior with a preference or convenience improvement | `SUG-###`, no automatic effect |
| Environment | Stopped service, wrong environment, unavailable dependency | `ENV-###`, retain confirmed failures. Otherwise Partial after some execution or Blocked if unable to start |
| Test setup or method | Wrong preparation or action | Correct and rerun safely, no defect ID |

Reuse confirmed common causes across cases. Keep false-positive history and corrections. Choose one primary category from functionality, consistency, UI, interaction, content, performance, console or network, accessibility, compatibility, or security.

## 4. Severity

Apply project definitions first. Otherwise rate by demonstrated impact, independently of category or resolution.

| Severity | Impact |
| --- | --- |
| Critical | Core business unavailable without workaround, corruption, loss, serious financial exposure, unauthorized access, or secret disclosure |
| High | Major operation fails or returns wrong results, costly workaround, critical page error |
| Medium | Local malfunction with reasonable workaround, secondary page failure, or UI obstruction |
| Low | Verified minor presentation or wording defect without outcome impact |
| Informational | Confirmed minor improvement opportunity such as missing empty-state guidance |

A UI problem can block checkout. A minor violation can still be a defect. Keep preferences separate.

## 5. Layer-by-layer diagnosis

Find the earliest observable disagreement with the verified contract. Prove responsibility separately.

1. **Page and console**. Record action, state, exact sanitized error, file, and line. Separate application errors, framework warnings, third-party events, and unknown origins.
2. **Request**. Verify capture window, count, timestamps, parameters, and actual destination. For missing traffic check client validation and observability first. Record selected versus sent values. Compare repeated requests and their business effects against the contract.
3. **Response**. Use the following evidence checks.

| Observation | Inspect |
| --- | --- |
| 401 or 403 | Identity, session, ownership, and permissions |
| 404 | Final route, object existence, and visibility |
| 400, 422, or 409 | Error details, fields, validation, and conflicts |
| 429 | Limits, quota, and request history. Stop repeated requests |
| 5xx | Redacted response, trace ID, time, and authorized logs |
| 200 with business failure | Business code, object state, and page handling |
| UI differs from response | Same record and time, field mapping, and transformations |
| Response differs from expectation | Contract, parameters, and subsequent state |
| HTML for JSON | Content type, final URL, and redirects |
| CORS | Console text, origin, destination, and visible headers |
| Timeout or pending | Measured start and end, request state, and job ID |

4. **Data**. Compare the same object's fields across page, API, admin, and authorized database. Preserve unknown write, query, and transformation steps.
5. **Environment**. Compare authorized roles, data, builds, and settings. A refresh changing the symptom cannot identify the cache or state manager as its cause.
6. **Source**. Read confirmed call paths, functions, branches, and file locations. Match deployed version and runtime evidence before attribution. Another working entry is a control sample. Retest the failing entry separately.

## 6. Common symptoms and checks

Use these leads to collect proof. Recommend changes only to mechanisms shown to be wrong.

| Symptom | Evidence to compare before suggesting a correction |
| --- | --- |
| Filter or page lost on refresh | Retention contract, storage, restoration |
| Paging loses filters | Parameters before and after, query contract |
| Filter leaves an empty later page | Reset rule, requested page, total |
| Stale list after mutation | Operation outcome, reread, refresh timing |
| Duplicate record or debit | Request count, object IDs, charge ledger, idempotency |
| Time offset or amount precision | Raw values, zones, parsing, arithmetic, units, formatting |
| Undefined, null, NaN | Field availability, conversion, empty-state rules |
| Resource 404 | Resolved URL, asset existence, access rules |
| Restricted action or record visible | Authorized test role, object ownership, sharing rule, actual server decision |
| Login loop | Session transitions, responses, redirects |
| Entry or environment differences | Contracts, parameters, paths, builds, configuration, data |
| Flicker or movement | Frames, layout measurements, triggering step |
| Translation key or formatted text | Locale resources, loading, plain versus rich-text contract |
| Job remains pending | Original state, agreed window, related logs |
| Export mismatch | Same time, scope, query, and export contract |
| Stale saved indicator | Meaning, dirty state, and persisted values |

## 7. Facts and unknowns

Cite observed, measured, inspected, or contractual evidence. Give a specific next check for each unknown. Root causes require direct causal evidence or a discriminating comparison. Repetition establishes reproducibility. Avoid speculation, unmeasured latency or contrast values, and claims beyond verified samples. Record the source of user-confirmed environment limitations without passing incomplete flows.

## 8. Finding records

Use [Report](../templates/test-report.md) §7.2. Name the module, entry, condition, action, actual result, and expected outcome. For example, “Orders list shows no rows after filtering for paid orders on page 3 despite matching orders on page 1.” Cite the required reset behavior. Include actual response codes, traceable steps, and exact discrepancies. Avoid unsupported ownership claims.

## 9. Fix direction

Identify the verified layer and inspected file, line, or function. If unresolved write Diagnosis pending and list missing evidence and questions. Describe a concrete correction grounded in the facts, original verification steps, and related regression IDs. Modify business code only under separate authorization, within project conventions and the affected scope.

## 10. Intermittent issues

When agreed and safe, repeat under equivalent conditions and report occurrences per attempt. Never repeat paid, external, or irreversible effects solely to improve documentation. Preserve first evidence even if later attempts fail to reproduce. Classify against the total evidence.

## 11. Rechecks

Follow the agreement for immediate authorized recheck, decision after initial testing, or recording only. Even in record-only mode evaluate existing evidence under §2. Original permissions still govern costs, identity changes, repeated operations, and mutations.

If undecided and findings exist, list IDs, steps, likely cost, and side effects. Ask whether to recheck all, selected, or none. Reuse explicit approvals. Record confirmed, not reproduced again, false positive, insufficient evidence, or unchecked.

When evaluating outside feedback or correcting conclusions, follow these steps.

1. Record source, build, environment, object, time, and accessible evidence. Label secondhand information.
2. Compare evidence for the same assertion. Backend records cannot prove visuals. Source equality cannot prove identical runtime behavior.
3. Retain ID, first facts, correction time, grounds, and affected scope. Check whether reclassification leaves a missing test.
4. Synchronize case rows, titles, severity, workflows, specialist results, summary, statistics, ledgers, and regression recommendations.

## 12. Regression and fix verification

Record ID, fix source, proposed build, and actual running build. Repeat original steps and prerequisites, then directly affected workflows and major shared-component consumers. Check fresh console and network issues separately from unrelated logs. Classify as Verified fixed, Persists, Newly observed, Untested, or Pending. Never infer a fix from absence, a missing ID, or an unvisited page. Without a historical baseline continue current testing and limit historical comparisons.
