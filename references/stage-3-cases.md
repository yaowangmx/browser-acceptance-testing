# Stage 3. Design test cases

Read [Test design](test-design.md) §§2–5 including §3.1, [Scope analysis](scope-analysis.md) §§7–8, and the [report template](../templates/test-report.md) §§0–5 including subsections. Review the introduction, all A–O and X1–X9 headings, and §§3–4 of [Test dimensions](test-dimensions.md). Read every applicable or uncertain section in full. Retain all applicable checks for full acceptance. Read all of [UI review](ui-review.md) for UI work and [SEO and performance](seo-performance.md) for full web acceptance (including private admin pages) or either specialist topic.

## Procedure

1. Derive points from project rules. Use [Test dimensions](test-dimensions.md) to tag feature types A–O, keeping unmatched business capabilities by name. Add applicable X1–X9 checks for UI, responsive compatibility, accessibility, console and network, basic security, content, SEO, performance, and configuration.
2. Follow [Test design](test-design.md) §3.1. Identify behavioral differences and select partitions, boundaries, decision tables, transitions, or other suitable methods. Map rules and risks to cases. Give each independently decidable result an ID. Split normal, exceptional, permission, and differing data outcomes. Map feature → interactive control → test point → case in the report. Reuse capability IDs. For noninteractive checks, mark the control N/A and keep the point.
3. Specify ID, component, module, priority and rationale, role, data, state, action, expectation and basis, observation point, completion signal, permissions, and required proof for critical checks.
4. Add project-specific risks from requirements, rules, historical defects, and changes.
5. Initialize the case table once. Later append or update only affected entries with evidence. Preserve IDs, statuses, builds, and history. Keep statuses solely in the report. Update dimension applicability and links.
6. Trace each requested workflow and variant to end-to-end cases. Check every applicable dimension independently. Reuse and list views cannot prove creation. Even for blocked execution record known actions, expectations, and required support. Separate unknown rules.
   - Identify the object governed by the rule. Choose data that would expose a wrong result. Record the same object's baseline and expected delta before claiming change.
   - Identify a plausible wrong outcome still consistent with current evidence. Add the smallest observation and criterion that distinguishes it. Reuse an existing sufficient assertion.
   - For conditional rules, compare two conditions with different expectations, varying one factor where possible. State expected changes and invariants for each.
7. Report design completeness, components, counts by priority, batches, and gaps. For plans go to delivery. Wait only for agreed review. Otherwise immediately capture the first executable baseline and act.

Smoke covers applicable smoke checks and P0 success paths. Full acceptance includes all applicable checks and supported risks. Regression covers original reproduction steps and direct impact. Preserve requested depth.

## Gate 3

- [ ] Each capability and named branch maps to cases, including normal, exceptional, and applicable permission outcomes for core features. Missing cases or criteria mean draft or partial design.
- [ ] Each control has test points or justified exclusion. Each point has cases or specific prerequisites. Mapping alone never proves execution.
- [ ] Assertions are independent and discriminating. Split broad page or tab claims. Use varied sort keys, multiple batch items, mixed states, and partial failures.
- [ ] Complete dimension decisions, risk links, independent expectations, sampling rationale, and target depth.
- [ ] Set report to In progress. Initialize only new unexecuted cases as Not run or Blocked. Preserve evidence-based early findings. Explain all build or recheck status changes.

Save records. Plans go to [stage 6](stage-6-delivery.md). Live testing proceeds to [stage 4](stage-4-execution.md) for ready cases.
