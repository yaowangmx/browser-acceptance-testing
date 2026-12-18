# Project analysis, case generation, and reconciliation

## 1. Determine scope

| Request | Include | Limit of the conclusion |
| --- | --- | --- |
| Full project or site acceptance | Existing customer, admin, backend, data, expected content, configuration, and workflows | Require every mandatory component and critical handoff for a full-stack pass |
| Module, page, or flow | Named area and necessary cross-system dependencies | Only that area and verified dependencies |
| Recent changes | Changed behavior, entries, rules, roles, APIs, data, shared consumers | Actual impact area |
| Defect regression | Original steps and directly affected workflows | Historical issues without retests remain untested |

For changes establish the requested time or commit range, baseline, current worktree, and actual deployment. Read diffs and callers. Without a reliable baseline, report the comparison gap. For regression find original IDs, evidence, conditions, and fixes.

## 2. Inventory components

- Customer site. Identify routes, roles, and main flows. Verify with real browser actions.
- Admin. Inspect menus, operations, permissions, and APIs. Check downstream customer and data effects.
- Backend. Trace authorization, validation, transitions, queues, callbacks, and schedules via observed traffic, approved APIs, and accessible logs.
- Storage. Identify models, relationships, state enums, money and quota fields. Reread via UI, API, or authorized read-only queries.

For each, record entry, environment, responsibility, role, method, scope basis, and missing access. Ask for missing prerequisites. Explain nonexistent components separately from user exclusions and inaccessible targets.

## 3. Discover capabilities

### 3.1 With source

Follow project conventions first. Use these starting points.

| Stack | Page and service entry points | Data definitions |
| --- | --- | --- |
| Next.js App Router | `app/**/page.*`, layouts, route handlers, Server Actions | Prisma schema, Drizzle, ORM models |
| Next.js Pages Router | `pages/**`, `pages/api/**` | ORM models |
| Nuxt | `pages/**`, `app/pages/**`, `server/api/**`, `server/routes/**` | ORM models |
| Vue or React | Router definitions, `createBrowserRouter`, route components, API clients and service wrappers | Backend project |
| Angular | `app.routes.ts`, routing modules, HttpClient services | Backend project |
| Express, Koa, NestJS | Route registrations, routers, controllers | Models, entities, migrations |
| Django, Flask, FastAPI | `urls.py`, route decorators, views | `models.py`, migrations |
| Laravel | Web and API routes, controllers | Database migrations |
| Spring | Request mappings, controllers, services | Entities and migrations |
| Rails | `config/routes.rb`, controllers | `db/schema.rb` |
| Go | Router method registrations and handlers | Models and migrations |

Search project terminology for menus, sidebars, dashboards, roles, guards, middleware, states, status enums, credits, balances, quotas, charging, orders, workers, jobs, webhooks, polls, notifications, and outbound messages. Read implementations and callers in manageable sections. Preserve alias, redirect, and proxy mappings while deduplicating. Similar names can conceal different services, such as reviewing assets versus managing generation history.

### 3.2 Without source

Visit authorized navigation, menus, footers, and sitemap entries. Inventory observed methods, paths, key parameters, and response fields. Supplement with requirements, API docs, and demos. Identify limits around internals, hidden branches, and background jobs.

### 3.3 Capability inventory

Assign a stable ID. Record behavioral contract, component, customer or admin entry, API or task, object and state, type, decision and basis, and linked cases. Use one or more A–O codes from [Test dimensions](test-dimensions.md). Follow [Test design](test-design.md) §1.1 for expectations and sources. Link call paths, states, permissions, and outcomes. Retain unvisited entries. Obtain agreement before narrowing requested scope.

### 3.4 Content and configuration

Compare requirements and actual business with routes, CMS, menus, footer, and contextual entries under [Site content](site-content.md). Include absent required pages, error handling, policy and help modules. Link missing content to cases. Ask concrete questions where applicability is unclear. Trace wording through backend fields, APIs, UI, messages, and exports.

For full acceptance or configuration scope build an environment × deployment unit × setting matrix under [Environment configuration](environment-config.md). Separate source, deployment, and runtime. Keep inaccessible staging and production in scope.

### 3.5 Controls

Use [UI review](ui-review.md) §§1.1–1.2 on actual pages. Link stable IDs to capabilities, regions, roles, states, conditions, evidence, and unknowns. Refresh the inventory after menus, dialogs, and tab changes. Discovery grants no permission to act.

## 4. Critical call paths and branches

Trace core, changed, monetary, and permission-sensitive paths until expectations are clear.

**Entry → event and client wrapper → route and method → authorization and validation → service branch → data change → job or admin action → visible result**

Record source locations, ID propagation, branch conditions including parameters, mode, state, configuration, and task type, success and failure signals, and costs. Existing tests suggest boundaries. Prove branch execution using same-object requests, task types, distinguishing behavior, logs, or rereads. Preserve gaps rather than inferring from names.

Read every caller for list, detail, modal, share, and other entries. Separate cases for differing parameters, permissions, or upstream services. For changes map each behavior to triggers, cases, and observed runtime proof.

## 5. End-to-end workflows

Define the initiating role, conditions, object, transitions, handoffs, beneficiary, usable outcome, prohibited effects, and expected failure, cancellation, or withdrawal. Track one ID and related IDs across steps. Record actor, prior state, action, expectation, actual state, and reread proof.

Check counts, money, units, ownership, linked records, benefits, and uniqueness. Distinguish acceptance, processing, completion, and consumer availability. Respect callback, cache, and distribution windows. Reread the same object. Leave unresolved results unknown. For publication trace public content, internal links, and sitemap under [SEO and performance](seo-performance.md).

Test applicable recovery and reentry within permissions. Cleanup cannot establish compensation or refund. Avoid inventing missing stages. For example, a membership purchase needs a pending order, successful payment, paid state, active benefits, unlocked features, matching admin amounts and ledger or invoice where applicable. Merely opening checkout proves one step.

Record the exact break, upstream and downstream effects, and independent work. Require evidence for every necessary step and invariant.

## 6. States, permissions, and data

### 6.1 State table

Map current state, action, role, precondition, permission, target state, visibility, and case ID. Include valid transitions and important refusals. Verify rejected transitions preserve state.

### 6.2 Permission matrix

For each action compare signed-out users, owners, other authorized test identities, admins, and custom roles. Separate visibility from actual enforcement and data effects.

### 6.3 Test data

- Prepare enough distinct samples for multiple pages, ties, different sort values, ownership, roles, and state combinations.
- Reuse approved fixtures first. Create the minimum missing records via normal flows using project naming or `QA-YYYYMMDD-NNN`. Protect and recheck non-target records.
- Before batches or imports identify downstream jobs, external calls, and costs. Ask when effects cannot be bounded. Avoid wasteful paid data creation. Direct database writes require separate permission.
- Retain blocked scenarios. Ask for suitable objects, restoration baselines, or missing permissions. Compare approved cap, actual usage, and next cost. Never spend merely to consume a budget.

## 7. Generate cases

### 7.1 Procedure

Read [Test design](test-design.md) §3.1 to derive points from behavioral differences. Apply [Test dimensions](test-dimensions.md) per capability. Explain N/A once per type. Add X1–X9, key state and permission cells, and feature → control → point → case links. Allow collaborating controls and multiple cases. Explain noninteractive N/A. Give each critical workflow an end-to-end case with child steps as useful. Add domain, history, and change risks. Record priority, permission, method, representative data, and required depth.

### 7.2 Case format

Use a stable ID, component, priority, role, object, data, state, action, expected observable outcome, basis, completion signal, and dependencies. Split independently failing rules. Examples assume a matching contract.

- TC-ORD-001. Filter by Paid. Expect only paid orders and the same count as the equivalent admin query.
- TC-AUTH-002. Invalid test login gives a generic error without redirect or account disclosure.
- TC-UP-004. With a 10 MB limit, reject an 11 MB image with clear guidance and no upload or explicit server rejection.
- TC-REV-003. An admin rejects a pending asset with a reason. The author sees the reason and the asset stays off public lists.

### 7.3 Default priorities

- P0. Critical outcomes, sessions, money, benefits, ownership, access, and core changed paths including high-impact boundaries and exceptions.
- P1. Main failure paths, admin operations, direct dependencies, and principal shared callers.
- P2. Verified low-impact details. UI, copy, rare cases, and boundaries are not automatically low priority.

### 7.4 Sampling and consolidation

Sample only equivalent implementation, rule, and consequence. State represented and omitted differences. Keep distinct billing, authorization, state, data, and implementation paths separate. Individual verification requests require individual records. Map meaningful rule groups without mechanically taking every combination. Count either parent or child cases. Any confirmed child violation fails its parent. Unfinished branches preclude a pass.

## 8. Readiness checks

Progress should contain components, capabilities, paths, workflows, and applicable state, permission, data, content, configuration, and control inventories including unreachable states. The report needs mappings, cases, and dimension decisions.

Trace each included capability to cases. Verify independent criteria, risks, and target depth under [Test design](test-design.md). Include submit, effect, error, and recovery beyond page loads. Check previous analysis against the implementation. Cite completed artifacts and name unfinished areas. Execute ready independent flows while filling gaps.

## 9. Completion and consistency

Stop only on agreed completion, user stop, run-wide budget or deadline, or unresolved prerequisites after asking. Local caps pause related spending only. Continue large projects in batches. No new bugs, one success, self-imposed counts, or context pressure cannot establish completion. Distinguish a finished run from passing scope and residual risk.

1. Derive totals from agreed deduplicated cases. Document aliases, groupings, and sampling.
2. Match BUG and OBS links. Link specialist failures to cases. Confirmed violations mean Failed. Other incomplete cases remain Partial, Blocked, or Not run.
3. Specify actual UI, API, admin, and database proof separately.
4. Recalculate totals by ID. Component counts may overlap. Check layers against overall results. Use timestamped elapsed, waiting, and verified active times only.
5. Record risks, support requests and answers, and unavailable evidence. Chat-only captures are not saved files.
6. Decide each dimension. Require same-object evidence and invariants. Count each case once. Keep missing pages and inaccessible production settings visible.
7. Use [Test design](test-design.md) §7 to trace rules, states, and changes backward. Separate sampling and coverage measures. Never estimate unknown denominators.
8. Validate all four mapping levels. Fill or explain missing links and unreached conditions.
9. Apply [Defect diagnosis](defect-diagnosis.md) §11 corrections throughout. Record completed rechecks and outstanding IDs, actions, and costs. Rechecks alone never establish a repair.
