# Stage 2. Inventory the project and its behavior

Read [Scope analysis](scope-analysis.md) §§1–6, [Test design](test-design.md) §§0–1 including §1.1, and the [progress template](../templates/test-progress.md) §§1–2 including subsections. For web pages read all of [Site content](site-content.md). For UI read [UI review](ui-review.md) §1 including §§1.1–1.2. For full project acceptance or configuration checks read all of [Environment configuration](environment-config.md).

## Procedure

Follow [Scope analysis](scope-analysis.md) §§1–6. Save these records in progress.

1. **Components**. List customer app, admin console, services, and stores with entry points, responsibilities, test methods, and missing conditions. Keep all relevant components even when only one URL is supplied.
2. **Capabilities**. Map business capability → page or admin entry → API or job → data object → feature type → scope decision and rationale. Inspect implementations and callers. Directories and commit titles supply leads only. Map expected pages and content to actual locations using [Site content](site-content.md), including missing routes. Inventory controls under [UI review](ui-review.md) §§1.1–1.2 by stable ID, feature, visibility conditions, and discovery evidence.
3. **Call paths**. Trace critical, changed, monetary, and permission-sensitive flows until precise expectations are possible.
4. **States, permissions, and data**. Build applicable matrices and prepare data. For configuration, track sources and effective evidence by environment and deployment unit.
5. **Contracts and outcomes**. Record each goal, prerequisites, inputs, rules, results, and sources. Link states and calls. Trace who receives a usable outcome, which data changes, and what must stay unchanged. See [Test design](test-design.md) §1.1.
6. **Variants**. For each requested workflow trace real starts, methods, object types, and endpoints. Separate creation, reuse, editing, and reruns. Viewing existing data cannot prove creation. Track each object's state and downstream release conditions. Distinguish job completion, object usability, and publication. Bind each expected field to its owner and event. Record conflicting demos, documentation, code, and builds for clarification.

At initial review and reassessment, trace goals forward through actors and handoffs, then trace entries, jobs, and data changes back to goals. Add missing required behavior and overlooked existing behavior to the inventory with sources and unknowns. Without code use authorized roles, pages, and observable states. Compare new builds to baseline. Map existing cases back by evidence. Check activation conditions and whether missing samples can be prepared within permission.

## Gate 2

- [ ] Classify every component and capability as included, excluded, or N/A with grounds. Mark unfinished analysis pending.
- [ ] Give every inclusion a contract or open question. Distinguish success, refusal, and unfinished work. Trace similarly named actions separately.
- [ ] Inventory page completeness, copy, and environment matrices as applicable. Separate unclear applicability from missing access.
- [ ] Inventory controls by page, role, and state. Retain unreachable conditions and add dynamically revealed controls.
- [ ] Account for named workflows, variants, and handoffs. Record unknown starts, outcomes, and rules as design gaps even if execution is blocked.

Save records. Continue independent work in [stage 3](stage-3-cases.md).
