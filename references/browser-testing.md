# Browser execution and evidence

Read §§1–2 at stage 1, §§3–12 at stage 4, and §9 for restoration at stage 6. Revisit relevant sections during diagnosis or recovery. These procedures grant no additional access.

## 1. Select and verify a browser tool

- Check the requested browser, project setup, and session permissions. If unspecified, reuse one suitable authorized tool such as the built-in browser, extension, browser MCP, or existing Playwright installation.
- Verify tab ownership. Avoid interrupting user activity. Prefer isolated automation contexts. Verify identity separately without copying personal profiles or authentication state.
- Read the target title or a visible control. Perform a harmless operation such as opening and closing help. Record the tool, browser, and result. Installation alone cannot establish connectivity.
- Diagnose session, extension permissions, service connectivity, and runtime before suggesting minimal setup. Respect required browsers. Before switching authorized tools, recheck environment, role, and pending jobs to prevent duplicate writes or charges.
- Continue analysis and design without a usable browser. Mark untouched browser-dependent cases Blocked and partly executed ones Partial.

## 2. Environment and session

1. Compare URL, API target, identity, role, and data environment with the agreement.
2. Match running services to source using build information, page version markers, or API evidence. Mark unresolved build mappings Unverified.
3. Read current tool instructions. Check observation, clicking, typing, screenshots, console, network, resizing, file selection, and downloads individually. Record missing evidence without inventing logs or installing tools.
   - For authorized live tests, inspect relevant existing console errors and request summaries in the target tab when permitted. Save sanitized errors, paths, status, and essential fields. Replaying requests, incurring costs, reading service logs, or querying databases have separate permissions.
   - Distinguish no events, unavailable tools, permission prompts, and user restrictions. Respect denial. Continue with visible feedback and same-object rereads. Request the smallest redacted excerpt only when essential. Avoid repeated requests for panels, full HAR files, or global access.
4. Use authorized test identities. Users handle login, codes, QR scans, and extra factors on the page. Verify role afterward. Login grants neither admin nor spending permission.
5. Record browser, groups, tab identifiers, original viewport, and ownership in progress. Update on creation. Never export cookies, tokens, or session files. Save evidence before closing test-owned tabs and restoring the viewport. Close whole groups only when every tab belongs to this run and can close. Protect existing pages, other sessions, and the browser itself. Keep requested pages, outstanding downloads, or pending tasks when needed. Record reason and handoff. Reread to verify closure. Report unsupported or failed closures. Collapsing a group leaves tabs open.
6. Treat production as read-only unless each write or cost has explicit approval.

## 3. Depth and scheduling

Smoke checks specified entry points, critical navigation, authorized happy paths, and severe errors. Limit conclusions to basic usability. Full acceptance covers agreed workflows, roles, states, boundaries, and cross-component data. Regression repeats original conditions and directly affected paths.

Prioritize P0, P1, P2, starting with critical workflows and changed behavior. Respect agreed deadlines and report omissions. Avoid arbitrary time limits. Within approved actions and available allowance, cover failure and repeat paths where appropriate. Batch large projects by subsystem and save handoffs.

Prove dependencies before propagating a blocker. Record the step, shared prerequisite, failure evidence, affected IDs, independent alternatives, and recovery condition. Continue authorized work despite lengthy execution or a nonzero cost within budget. Pause when cost or permission becomes uncertain.

## 4. One case

1. Record object IDs, fields, states, starting balances, intended changes, invariants, and evidence sources.
2. Inspect the current page and target's position, label, availability, and context.
3. Navigate, type, select, and submit through normal controls. Never synthesize success by altering page state, invoking internal functions, or writing to storage. Confirm actual input. Refresh observations and element references after navigation, login, filtering, or overlays. Register new controls under [UI review](ui-review.md) with stable IDs and mappings.
4. Wait for a verifiable page, status, completion signal, new row, or terminal result. A click or quiet network alone is insufficient.
5. When available capture timestamp and zone, method, sanitized path, key parameters, HTTP and business codes, response fields, object ID, and console errors. Compare selection, request, response, and display.
6. Reload, reopen, or inspect a related view or admin page. Use authorized API or database reads at agreed depth. Match the original object.
7. Verify changes, invariants, side effects, downstream availability, and actual use of outputs. Record separate UI, business, and data judgments.
8. Follow §10. Link control and point IDs. Extend cases for new states, entries, rule differences, contradictions, or weak assertions using [Test design](test-design.md) §§3.1 and 7. Capture first evidence and minimal steps immediately.

Direct APIs can support approved setup, diagnosis, and rereads. Keep required browser initiation intact.

### If scrolling or targeting fails

Reread the tab and identify the document, dialog, or inner scrolling panel. Scroll there and compare visible headings, rows, or scrollbar positions. If unchanged, focus a noneditable area and use Page Down or Tab and Shift+Tab. Try visible anchors or scrollbars for static text. Verify focus, label, and overlays before acting. Evaluate wheel, keyboard, and original viewport separately when required. Continue downstream checks once reachable. Tool timeout alone cannot establish a product defect.

## 5. Waiting, asynchronous work, and uncertainty

- Use expected business windows and observed progress. After a reasonable window preserve the latest state. Distinguish processing, confirmed failure, unavailable query, and unknown result.
- Track acceptance and ID, query transport and business status, actual job state and output, and user-visible feedback and billing separately.
- Save the original ID immediately. If missing, record the gap and use authorized history or records to correlate. Never submit again to discover the outcome.
- Preserve query errors even after job success. A failed query establishes neither job failure nor a missing refund. Verify recovery controls and duplicate prevention.
- Inspect children, callbacks, and final outputs individually. Record review or manual dependencies. Recheck original IDs at the next condition and work independently while waiting.
- A polling interval bounds a change between observations. Report precise durations only from reliable timestamps or measurements.

## 6. Files, external actions, and assistance

**Uploads and imports**

1. Confirm authorization, environment, and test file before selection because selection may upload immediately. Inspect the file control. Use supported attachment or chooser actions. Check filename, preview, progress, or errors.
2. For an inaccessible native Open dialog, use authorized desktop control only for file selection if it can identify the window. Otherwise supply its name and exact test path to the user. Never paste paths into unrelated fields or press Enter repeatedly.
3. Check for automatic upload and submission before confirming. Submit only if still required. Reread by filename, batch, or object ID. Reconcile successes, error rows, and generated records. Document manual help and continue independent checks when blocked.

**Downloads and saves**

Distinguish trigger, browser or OS handling, save or cancellation, file availability, and validated contents. Ask about an inaccessible native dialog. Missing download events alone cannot prove failure. Avoid duplicate downloads. Verify object, timestamp, version, filename, and contents to exclude stale copies. Record assisted saves, scans, and external steps.

## 7. Spending and uncertain outcomes

Before paid generation, quota use, payments, or metered messages, verify action, target, unit cost, allowance, permission for repeats, and stop conditions. Pause on uncertainty. After timeout, interruption, or missing receipt, consult the original object, history, ledger, and balance. Retry only after confirming no success and sufficient remaining allowance.

Before reporting charges on failure, establish the same object's terminal failure, applicable charging and refund rules, processing window, actual entries, and balances. Verify any claim that validation occurs before billing. Never assume invalid requests are free.

Without authorization mark live charge cases Blocked and continue free checks. Label approved controlled tests. Never convert or combine unlike units. Record case, time, operation, resource, ID, authorization, cap, before and after values, result, and next reconciliation. Keep uncertain debits visible.

## 8. Evidence and data conclusions

| Evidence | Establishes | Still needs separate proof |
| --- | --- | --- |
| Source or earlier report | Intended paths or historical results | Current runtime execution |
| Browser interaction | Visible current behavior | Persistence and backend correctness |
| Actual request and response | This transaction and business identifiers | Durable state |
| Reload, related page, or API reread | Observable business state | Physical database contents |
| Authorized database query | Selected fields for this object, time, and environment | Other records, services, and user experience |

Business reread may satisfy agreed scope without database access. Document the limit. Required database proof remains outstanding until verified. Label network simulations, mocked responses, and isolated tests separately.

## 9. Test data and restoration

Use identifiable project-approved names. Before writing record object ID, original and intended values, protected data, and side effects.

1. Inventory all created and modified objects.
2. Compare original, test-written, and current values. Restore when current equals the test write. If already original, record that. Otherwise pause that object, preserve the conflict, and ask.
3. Before deletion verify each created object still belongs to this run and remains approved for removal.
4. Use agreed business interfaces. Never clear databases or delete audits. Record missing permissions.
5. Reread via agreed page, API, or database. Leave restoration unverified if the required reread is missing.
6. Verify refunds, cancellation, withdrawal, and soft deletion independently. Disclose irreversible notifications, fees, and retained effects.

## 10. Continuous records

1. Once scope and paths are known, create or reuse the agreement, progress log, and report in the agreed format. Set In progress. Initialize only unexecuted new cases as Not run or Blocked. Preserve prior runs and actual early checks. Use [stage 5](stage-5-findings.md) for missing records.
2. Before the next case, update its original report row and append a progress event. The report owns statuses. Update the agreement as answers arrive.
3. Save defects, spending, mutations, submitted job IDs, and other significant events immediately. Update ledgers at occurrence.
4. Reread changes to verify persistence.
5. Update the checkpoint before waiting for help, finishing a batch, or changing context.
6. At each batch start reconcile the last case. Repair omissions from evidence.
7. On save failure identify unsaved entries, supply copyable changes, pause new mutations and charges, and request support.

Keep first evidence and propagate corrections under [Defect diagnosis](defect-diagnosis.md) §11. Before marking Closed reconcile IDs, statuses, builds, and links across files under [Scope analysis](scope-analysis.md) §9. Report pending review and prerequisites explicitly.

## 11. Interruptions, handoff, and builds

Follow [SKILL.md](../SKILL.md) recovery instructions. Verify scope, build, identity, unresolved actions, remaining allowance, and relevant original evidence. Expand around conflicts. Retain case IDs.

After deployment, hot reload, or code changes, preserve historical evidence and assess impact. For affected or uncertain prior passes use Not run on the new build until retested, Partial for incomplete execution, Blocked for missing prerequisites, or Failed for confirmed violations. Cite the old build. Carry forward demonstrably unaffected evidence with rationale and label it historical. Reassess old defects and verified fixes independently.

Collaborate only when requested and supported. Serialize shared sessions, identities, and objects. Verify contributions against evidence.

## 12. Evidence storage and redaction

Use an existing untracked test artifact directory or system temporary storage. Redact screenshots, HAR files, traces, and logs for cookies, authorization headers, credentials, personal and business data. Move necessary sanitized evidence to the agreed location and validate links. Record time and visible facts for chat-only screenshots. Label removed evidence “summary only”. Keep video only when supported and useful. Missing video does not invalidate other proof.
