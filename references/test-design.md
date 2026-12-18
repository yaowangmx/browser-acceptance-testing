# Risk, case design, and verification depth

## 0. Rules and guidance

Honor the operating boundaries, canonical statuses, evidence limits, authorizations, and required artifacts for every project. Adapt methods, order, examples, questions, and template details to the project. Work on independent paths as they become ready. Preserve required evidence before drawing conclusions.

- Judge depth by rules, complete workflows, and runtime evidence under [verification depth](test-design.md) §5. Time, screenshots, case counts, and code coverage alone are insufficient.
- Iterate from contract to differences, cases, expected and actual effects, gaps, and next checks under [design guidance](test-design.md) §§1.1, 3.1, and 7. Save the basis and artifacts concisely.
- Add domain risks such as reconciliation, privacy rules, or concurrent edits where applicable. A request for depth does not authorize costly or invasive actions. In doubt consult [SKILL.md](../SKILL.md), the stage guide, and the relevant specialist reference.

## 1. Establish a factual basis

Extract testable expectations from requirements, API contracts, designs, demos, and confirmed rules. Source reveals implementation paths. Check correctness independently. Assign stable IDs to critical rules, transitions, permission cells, and risks. Connect them to capabilities and cases. Progress holds design evidence. The report owns case definitions and results.

Separate the rule, observation, and diagnosis. A question worth testing is not yet a defect.

### 1.1 Define the behavior

For each capability identify the actor, starting conditions, input, rules, transitions, usable outcome, affected objects, and invariants. Cite sources and open questions. For static content specify audience, content, and display conditions.

Summarize in the capability inventory or link existing requirements. Reference paths, state tables, permissions, and workflow definitions. Record conflicting evidence. Distinguish success, refusal, and incomplete processing using named views, services, or objects. Ask precise questions where rules are unclear. Continue independent work without substituting familiar product conventions for project requirements.

## 2. Prioritize consequences

Record known facts, affected parties, failure impact, and priority rationale. Use available production frequency and incident data. Avoid invented probabilities, losses, or scores.

Prioritize money, benefits, identity, permissions, ownership, and irreversible changes. Relevant boundaries and exceptions may be P0. Adjust for changed paths and service dependencies. Wording or layout that causes mistaken payment can be high priority. Ordering work never silently reduces scope. Preserve time and budget gaps.

## 3. Methods and expected records

| Situation | Method | Record |
| --- | --- | --- |
| Valid and invalid classes | Equivalence partitioning | Representative values and rationale for valid, missing, and malformed classes |
| Quantity, amount, length, or time limit | Boundary values | Units, inclusive or exclusive rules, boundary and adjacent representable values using correct precision and time zone |
| Outcomes depend on multiple conditions | Decision table | Conditions, feasible combinations, actions, and reasons for unreachable or irrelevant combinations |
| Lifecycle | State transitions | State, event, guard, next state or refusal, and unchanged state on rejection |
| Role or ownership | Permission matrix | Identity, ownership, action, allow or deny, enforcement and data effects |
| Many interacting parameters | Combinatorial tests | Factors, values, constraints, achieved strength, and explicit high-risk combinations beyond pairwise |
| Repeatable or interrupted sequence | Workflow and exploration | Skips, reentry, repetition, Back, refresh, cancellation, and allowed side effects |
| Important readable code branch | Source-assisted design | Condition, triggering entry, distinguishing observation, and runtime proof of actual execution |

See [ISTQB CTFL 4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) and [NIST combinatorial testing](https://www.nist.gov/programs-projects/combinatorial-testing). Examples and template mappings are adaptations.

### 3.1 Derive points from differences

1. List relevant inputs, initial data, roles, ownership, object states, entry paths, configuration, and dependencies. Keep uncertain factors separate. Avoid indiscriminate combinations.
2. Identify expected differences across allowed and denied, either side of boundaries, empty and populated, targets and non-targets, success and failure. Preserve distinct cost, permission, and data effects.
3. Ask one independently decidable question per point. Specify its basis and where to observe it. Split “button works” into parameters, target, persistence, and other independently failing rules. Link child steps to workflow cases.
4. Choose data and actions that discriminate outcomes. Map rules, controls, and conditions. Reuse steps for repeated rows while preserving differences between roles, entries, and states. Explain what sampling excludes.
5. Apply §7 after discovering rules, states, or dependencies. Propose scope extensions separately. Keep unauthorized high-impact operations Blocked.

For a filter that must also constrain exports, verify defaults, option-to-parameter mapping, matching and nonmatching records, empty results, switching, clearing, and exported contents separately. Add pagination and role differences only when applicable.

## 4. Assertions that detect errors

Record object, version, prerequisites, actions, expectation and source, observation point, completion signal, permissions, and rule or method IDs.

- Vary sort keys, include positive and negative matches, and choose distinguishable objects. Capture baselines before asserting a change.
- Avoid circular proof. Copying the actual response into the expected value cannot validate that response.
- Compare feedback, business result, persistence, and final use. Check absent effects too, such as no extra orders, charges, or changes to unrelated objects after refusal or repetition.
- Wait for an observable business condition. Verify that the condition belongs to this action and object.
- Label browser, API, database, mock, and isolated evidence separately. Record initial state, shared resources, ownership, and cleanup.

[Playwright](https://playwright.dev/docs/best-practices) and [Anthropic webapp-testing](https://github.com/anthropics/skills/blob/main/skills/webapp-testing/SKILL.md) inform these methods. Use authorized local capabilities without inheriting setup, service startup, or authentication export instructions.

## 5. Verification depth

These are independent questions. They form neither a certification nor a single score.

| Aspect | Evidence needed | Remaining limit |
| --- | --- | --- |
| Reachability | Page, route, and resources available in target conditions | Feature correctness |
| Operability | Input, feedback, controls, recovery | Backend and persistence |
| Rules | Boundaries, combinations, permissions, transitions | Complete handoffs |
| Completion | Same object processed, saved, reread, and used | Other contexts and failures |
| Resilience | Relevant repeats, interruptions, reordering, timeouts, cancellation, recovery | Load and untested failure modes |
| Target environment | Effective configuration, dependencies, and flows for named build | Other builds and environments |

Record targets, basis, cases, actual proof, gaps, and next action for each critical capability. Full acceptance requires applicable rule and completion evidence beyond reachability and operation. Select resilience checks by mechanism and risk. Distinguish design from execution. Report separate denominators, sampling, and gaps for rules, transitions, permissions, entries, and combinations.

## 6. Exploration and specialist work

Give each exploration a goal and risk. Record starting identity, data, build, paths attempted, evidence, new cases, and unexplored branches. [Vercel dogfood](https://github.com/vercel-labs/agent-browser/blob/main/skill-data/dogfood/SKILL.md) informs systematic exploration and immediate capture. Preserve project scope, source-assisted analysis, and session privacy. Use [Defect diagnosis](defect-diagnosis.md) for classification and severity.

Evaluate the need for specialist help. Do not automatically install frameworks, edit code, contact external systems, or generate load.

- [Pact](https://docs.pact.io/) can check HTTP or messaging agreements. Verify suite version, side effects, and permissions. Contracts alone cannot establish live connectivity.
- [fast-check](https://fast-check.dev/docs/introduction) can exercise justified invariants across inputs. Record seed and minimal failure. Require isolation and authorization for effects.
- [Stryker](https://stryker-mutator.io/docs/) can assess assertion strength only in an authorized isolated copy with appropriate tooling. Never mutate live production.
- [k6](https://grafana.com/docs/k6/latest/testing-guides/test-types/) distinguishes normal, stress, spike, endurance, and capacity testing. Load work is separate. Require explicit environment, rates, duration, monitoring, costs, and stop conditions.
- [OWASP WSTG](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/) provides context for identity, session, input, deployment, and business risks. Restrict this skill to non-destructive observation.
- [W3C](https://www.w3.org/WAI/test-evaluate/) and [Web Vitals](https://web.dev/articles/vitals) inform accessibility and performance evidence. Automated checks alone cannot certify accessibility. A lab run cannot describe all users.

## 7. Review gaps and choose the next action

At batch boundaries, after discovering branches, and before delivery, work backward from requirements and observations.

- Trace each goal and critical rule to a point, case, independent expectation, and evidence.
- Check new controls, roles, states, allowed and denied actions, boundaries, and unreachable conditions.
- Reconcile each write or output with the same object downstream, including expected changes and invariants.
- Challenge existing passes. Could a wrong result still satisfy the evidence? Add a distinguishing check.
- Verify shared blockers and identify independent paths, missing support requests, or newly ready work.

Revisit new states, weak assertions, incomplete handoffs, and contradictions. A quiet exploration alone cannot justify ending. Keep analysis, controlled tests, and runtime findings distinct. Explain samples and combination strength. Deduplicate. Verify fixes on the current build under original conditions and check downstream impact.

Method sources reviewed on 2026-11-09 include [verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) and [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md). Avoid unsupported causes, percentages, or automatic redesign after a fixed number of attempts. Identify the next evidence needed.
