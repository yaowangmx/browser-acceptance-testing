# Test dimensions and checkpoints

Use with [Test design](test-design.md) in stage 3. Start with actual capabilities. Add uncovered domain rules, unusual interactions, historical failures, and change risks. Project requirements override generic expectations. Cite the basis in each case. Mark absent types N/A once with reasons.

Smoke points also apply to smoke runs. Required points apply to full acceptance when that capability exists. Conditional points apply when the feature supports the stated condition. Every action remains subject to permission.

## 1. Feature checks

### A Forms and inputs

- **A1** (Smoke) Submit valid values. Verify feedback and identical values after refresh or reread.
- **A2** (Required) Empty each required field or meaningful group. Expect specific inline errors, no writes, and clear server rejection if submitted.
- **A3** (Required) Test invalid email, phone, URL, number, and date formats. Check that errors clear on correction.
- **A4** (Required) Test known length and count minima, maxima, and one over. Reject overflow without truncating valid data. Compare client and server limits.
- **A5** (Conditional) Check zero, negatives, precision, extreme values, and nonnumbers against business rules.
- **A6** (Required) Use emoji, full-width characters, quotes, whitespace, line breaks, and inert markup. Verify normalization, plain-text display, and permitted rich-text formatting or filtering. Exclude executable input and exploitation.
- **A7** (Required) Where authorized, double-click or press Enter during submission. Expect busy feedback and one record or charge.
- **A8** (Conditional) Check reversed date ranges, mismatched confirmations, and mutually exclusive choices.
- **A9** (Required) Trigger a business validation error such as duplicate name. Preserve input, explain failure, and allow correction.
- **A10** (Conditional) Cancel and reopen. Respect draft rules and isolate objects.
- **A11** (Conditional) Check defaults and clear optional fields. Reread empty values.
- **A12** (Conditional) Leave with unsaved edits. Check warnings or draft storage.
- **A13** (Conditional) Compare server validation in source. Without access mark Unverified and avoid bypass requests.

### B Lists, search, filters, sorting, pagination

- **B1** (Smoke) Compare initial count, fields, and default order with API or admin data.
- **B2** (Required) Check empty guidance and a usable next step without misleading counts.
- **B3** (Required) Test exact, partial, missing, special-character, padded, and case variants of search.
- **B4** (Required) Apply single and combined filters, then clear. Verify each result and total.
- **B5** (Required) Verify each key both ways with distinct values, ties, and nulls under the contract.
- **B6** (Required) Check first, middle, final pages and size changes for gaps, duplicates, totals, and last-page counts. Prepare enough records or mark Partial.
- **B7** (Required) Change filters, sort, or size on later pages. Verify resets, category returns, and stale responses during rapid switches.
- **B8** (Required) Refresh with filters and pagination or return from details. Confirm expected state retention.
- **B9** (Required) After create, delete, or state changes verify rows and counts update.
- **B10** (Conditional) Check invalid pages or parameters for graceful recovery.
- **B11** (Conditional) Observe loading, scrolling, and rendering with large existing datasets under [Performance](seo-performance.md).

### C Details and display

- **C1** (Smoke) Match detail fields to list, admin, and API.
- **C2** (Required) Check missing fields, nulls, long text, and unbroken strings for layout breakage or literal undefined, null, or NaN.
- **C3** (Required) Compare currency, precision, separators, dates, time zones, units, and percentages across surfaces.
- **C4** (Conditional) Verify media loading, aspect ratio, fallback, and lazy loading.
- **C5** (Required) Check missing and deleted IDs for clear responses without unrelated data.
- **C6** (Required) Verify detail links and action destinations.

### D Login, registration, sessions

- **D1** (Smoke) Verify identity, role, profile, avatar, and redirect after login.
- **D2** (Required) Use approved negative fixtures. Check safe failure messages and no redirect. Never brute force. Lockout checks require specific permission.
- **D3** (Required) Open a protected page signed out. Check login and supported return behavior.
- **D4** (Required) After logout check protected navigation, Back, and session invalidation where observable.
- **D5** (Conditional) Verify expiration handling without redirect loops or blank pages. Request help if needed.
- **D6** (Conditional) Check cross-tab logout or account changes for identity isolation.
- **D7** (Conditional) Check registration duplicates, password requirements, user-assisted verification, and agreement controls.
- **D8** (Conditional) Block recovery email or SMS without permission.
- **D9** (Conditional) Let the user complete third-party authorization.

### E Permissions and ownership

- **E1** (Required) Compare menus, actions, and fields against each role's permissions.
- **E2** (Required) Using only two approved test identities and their test records, verify that A cannot view B's protected record via its normal page URL.
- **E3** (Required) Verify a regular test user cannot open restricted admin pages.
- **E4** (Required) For hidden or disabled actions check authorized page access and inspect server authorization in source where available. Do not fabricate requests.
- **E5** (Conditional) Check effective access after an approved role change or account disablement.

### F Uploads, downloads, exports

- **F1** (Smoke) Upload a valid sample. Check progress, feedback, and preview.
- **F2** (Required) Verify rejection and guidance for unsupported types and benign extension mismatches.
- **F3** (Required) Test at and just above the size limit.
- **F4** (Conditional) Check multilingual, spaced, special, long, and duplicate names without overwriting others' files.
- **F5** (Conditional) Verify multiselect, drag and drop, cancellation, and authorized removal.
- **F6** (Conditional) Check actionable errors and safe retry after confirmed failure.
- **F7** (Required) Open downloads. Match object, fields, counts, amounts, branding, filename, freshness, and ownership.
- **F8** (Conditional) If the native save window is inaccessible, ask where the file was saved or whether canceled. Avoid blind retries.

### G Payments, billing, credits, quotas

Block unauthorized charge paths and state that live billing remains unverified. Continue free checks. Label approved simulations.

- **G1** (Required) Compare prices, credits, units, and discounts across entries and rules.
- **G2** (Required) Verify insufficient balance refusal without charging. Use approved zero-balance fixtures or inspect existing evidence.
- **G3** (Required) With authorization, reconcile one operation's expected debit with balances and ledger.
- **G4** (Required) With authorization, verify terminal failure on the original object before checking noncharge or refund rules and windows.
- **G5** (Required) With authorization, verify retries, refreshes, and repeated actions cannot duplicate charges or orders.
- **G6** (Conditional) With permission, check success, failure, cancellation, and timeout against order state and benefits.
- **G7** (Conditional) Check entitlement unlock, validity, and expiry.
- **G8** (Conditional) Observe where final price comes from. Never alter submitted amounts.
- **G9** (Conditional) With permission, verify actual refund or compensation separately from data cleanup.

### H Async jobs, generation, queues

- **H1** (Smoke) With necessary spending approval, verify submission, queue, processing, completion, and usable output.
- **H2** (Required) Open the actual output and compare content to input, including subject, background, or file fields.
- **H3** (Required) Check terminal failure messages, billing, and retry availability.
- **H4** (Required) Refresh, reopen, and navigate during processing. Expect the same job without duplication or extra costs.
- **H5** (Required) Check long-wait guidance. Query the original ID without resubmitting.
- **H6** (Conditional) Check cancellation state and cost, then correct retry targeting.
- **H7** (Conditional) Where approved, verify independent results and queue or limit feedback for multiple jobs.
- **H8** (Conditional) Check every dependent job, callback, and output even after parent completion.
- **H9** (Conditional) For a failed progress query capture HTTP and business codes, job outcome, output, cost, messaging, recovery, and duplicates separately. Never infer job failure or disrupt shared services.

### I Admin CRUD

- **I1** (Smoke) Create in admin, find in list, then check intended customer visibility.
- **I2** (Required) Edit, reread, and check consumer behavior.
- **I3** (Required) Check confirmation, deletion or soft deletion, visibility, and related records.
- **I4** (Required) Test empty, single, multiple, mixed eligibility, and partial failures. Reconcile item and aggregate results. Retry eligible items only.
- **I5** (Required) Apply B to admin queries.
- **I6** (Conditional) Test template download and import of valid, invalid, or duplicate rows. Verify reports, jobs, and charges.
- **I7** (Conditional) Check two-tab edit conflicts and overwrite behavior.
- **I8** (Conditional) Verify audit entries for important actions.

### J Review, publishing, transitions

- **J1** (Required) Exercise each permitted and key forbidden transition in the state table.
- **J2** (Required) Check drafts, pending, published, and withdrawn states across customer views, search, and sitemaps.
- **J3** (Required) Verify withdrawal, removal, and republication propagate.
- **J4** (Conditional) Check rejection reasons reach the submitter.
- **J5** (Conditional) Record scheduled publication windows and reread by ID.
- **J6** (Conditional) Check restrictions while locked and recovery after unlock.
- **J7** (Conditional) Verify parent publication and withdrawal effects on children.

### K Notifications and outbound messages

- **K1** (Conditional) Only with authorization, verify trigger, recipients, content, and links.
- **K2** (Conditional) Check in-app unread counts, mark-read actions, and destination.
- **K3** (Conditional) Without permission check only entry, confirmation, and pre-send validation. Mark live delivery Blocked.

### L Settings and feature flags

- **L1** (Required) After an approved setting change verify consumer behavior beyond the settings screen.
- **L2** (Conditional) Check invalid and empty value rejection.
- **L3** (Required) Restore originals and verify by rereading.

### M Navigation, routing, page state

- **M1** (Smoke) Check menus, navigation, and footer destinations.
- **M2** (Required) Refresh each page family and verify key state.
- **M3** (Required) Check Back and Forward for correct page and data.
- **M4** (Required) Open deep links including details and parameterized lists.
- **M5** (Required) Distinguish missing routes, missing or withdrawn objects, denial, empty states, and errors. Check direct load, refresh, response, copy, language, and recovery under [Site content](site-content.md) §3.
- **M6** (Conditional) Verify browser title changes with routes.
- **M7** (Conditional) Check external link opening behavior.
- **M8** (Required) Compare expected and actual pages, policies, accounts, transactions, help, and errors. Inspect entries and body under [Site content](site-content.md).

### N Languages, regions, formatting

- **N1** (Required) For every supported language check missing translations and raw keys such as `home.title`.
- **N2** (Conditional) Check long translations in buttons, headers, and navigation.
- **N3** (Conditional) Verify dates, time, zone, currency, and separators.
- **N4** (Conditional) Check persistence across refresh and navigation, URL and hreflang alignment under [SEO](seo-performance.md).

### O Editors, preview, rich text

- **O1** (Required) Compare fields from input through preview, save, reread, and actual consumer.
- **O2** (Conditional) Check dependencies before declaring conditional fields missing.
- **O3** (Required) Reedit after saving. Check stale saved indicators and data isolation after switching objects.
- **O4** (Conditional) Paste supported formatting and images. Verify filtering and reread under A6.
- **O5** (Conditional) Check undo, redo, and draft autosave.

## 2. Cross-cutting checks

Consider each dimension per included page family, capability, and deployment unit. Explain N/A decisions.

### X1 Visuals, interaction, usability

See [UI review](ui-review.md).

### X2 Compatibility and responsiveness

Use project breakpoints. Otherwise label representative samples such as 375×812, 768×1024, and 1440×900 for public pages, or 1280 and 1920 widths for desktop-only admin. At each size check unintended horizontal overflow, collapsed navigation, scrollable and dismissible dialogs, table wrapping or scrolling, and distinct targets. Check 200% zoom when relevant. Resize and confirm actual viewport if emulation is missing. Request assistance or report limits. Never claim device coverage from resizing or substitute a different browser for a required one.

### X3 Basic accessibility

Check logical Tab order, Enter or Space activation, Escape dismissal, visible focus, dialog entry and focus return, readable control names, labels, linked errors, meaningful alt text and valid empty decorative alt. Check cues beyond color. Record measured contrast where possible. Avoid claiming certification.

### X4 Console and network

After each page family loads and each key action, inspect current errors, rejected promises, hydration and key warnings, unexpected 4xx/5xx, CORS, timeouts, HTML instead of JSON, duplicates, endless polling, and missing images, fonts, or scripts. Link each to the page and action. Separate historical, extension, and third-party noise.

### X5 Non-destructive security checks

Use ordinary browsing and benign inputs only with authorized test identities and run data in development or test. Production is passive observation only. Exclude scanning, brute force, load tests, exploitation, and payment bypass. Review D3–D4, E2–E4, A6, and O4. Where visible, check session cookie attributes HttpOnly, Secure, and SameSite. Look for accidental exposure of credentials, hashes, tokens, personal data, keys, internal addresses, stack traces, database errors, SQL, paths, or versions in responses, source, logs, and URLs. Record type and location only. Privately alert the user immediately to critical unauthorized access or secret exposure. Rate Critical and omit actionable details from public records.

### X6 Pages and cross-stack content

Follow [Site content](site-content.md) for policy, support, and copy across roles, states, languages, and components. Trace actions, prices, units, statuses, and errors from settings and data through display, notifications, and exports. Record exact wording, positions, evidence, and unknowns. Check typos, placeholders, branding, translations, and links. Preferences, historical years, and page presence alone cannot establish defects or legal compliance.

### X7 SEO

For full web acceptance or SEO and performance work read [SEO and performance](seo-performance.md). Check public pages and intended access or indexing limits for private admin pages.

### X8 Web performance

Measure actual workflows including private admin interfaces under the preceding guide.

### X9 Effective environment configuration

For full projects or configuration work read [Environment configuration](environment-config.md). Trace environments, units, overrides, fallbacks, build and runtime evidence read-only. Look for development URLs, stores, modes, and callbacks in production. Require effective evidence.

## 3. Depth

- **X91** (Required)  Smoke covers applicable Smoke points, P0 success paths, and serious console or network errors.
- **X92** (Required)  Full acceptance covers all applicable Smoke, Required, and triggered Conditional points, cross-cutting checks, and project-specific rules, boundaries, states, and risks. Specialist actions retain their permission requirements.
- **X93** (Required)  Regression covers the original steps, checks directly affected by the fix, and Smoke points for major consumers of affected shared components.

When constrained by time or budget prioritize explicitly and report omitted points.

## 4. Coverage review

Record applicability, rationale, linked IDs, result, and gaps for every A–O and X1–X9 row. Return to stage 3 for applicable dimensions lacking cases.

## 5. Exploration

Use [Test design](test-design.md) §6 for targeted P0 and P1 exploration alongside designed cases. Record risk, starting identity and data, paths, findings, and unexplored scope. Try likely mistakes, reordered steps, rapid tab or filter changes, leaving and returning, extreme benign data, and permitted two-tab edits. Assign a case ID to each finding. Time alone cannot establish completion.
