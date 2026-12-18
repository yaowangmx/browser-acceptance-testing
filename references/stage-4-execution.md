# Stage 4. Run live browser tests

Read [Browser execution](browser-testing.md) §§3–12, [Test design](test-design.md) §§6–7, [Test dimensions](test-dimensions.md) §5, [Progress](../templates/test-progress.md) §§3–7 and [Report](../templates/test-report.md) §§6–16 with subsections. Continue the existing files. Keep the complete [UI review](ui-review.md) for UI work and [SEO and performance](seo-performance.md) for full web acceptance or relevant specialist tests. Reread any missing batch rules before acting.

## Each case

Follow [Browser execution](browser-testing.md) §§3–12.

1. Record IDs, key fields, states, remaining allowance, expected changes, invariants, and observation points.
2. Observe the current page before selecting a control. Inspect it again after each change.
3. Wait for a business completion signal such as a status, new record, or terminal job state. Dispatching a click proves only that attempt.
4. Compare UI choices → request parameters → business response fields → rendered values. Inspect business codes even on HTTP 200.
5. Reread the same object after reload, navigation, admin lookup, or a permitted read-only query.
6. Check changes, invariants, and next-step usability. Rate UI under [UI review](ui-review.md), business logic, and data independently. Resolve contradictions and new branches through further analysis. Open exported files and inspect contents.
7. Immediately update the report row, append a progress event, and update findings and ledgers. Reread saved records before proceeding.

## Continue through blockers

- Complete authorized success paths before exceptions and boundaries. Track one business object across components. For named outputs, obtain parent and child IDs and actual entries from the job. Visit each, reread it, and use its output as agreed. Keep comparison samples separate. Check different entry contracts even with identical-looking outcomes. Credit pending tasks only for observed steps.
- Classify cases as dependent, independently executable, or needing specific help, with reasons. Continue independent cases now. Identify affected scope and recovery conditions during unstable deployments. Follow [Browser execution](browser-testing.md) §§3 and 5. Slow work and adjacent errors alone never justify skipping a flow.
- Review the feature → control → point → case map within each module. Identify the precise blocked action, checks possible on the current object, and alternate entries. An authorized existing batch can demonstrate results and detail views while new upload, parsing, and creation remain unverified. After a scroll timeout inspect actual position and continue reachable checks and independent routes.
- Record shared blockers, release conditions, and original case IDs at the checkpoint. When navigation, file selection, or connectivity succeeds, immediately revisit all dependent points by role, object, and state. Update original rows. Reread confirmed submissions, charges, and imports by original ID.
- Save long-running job IDs, latest states, and next read conditions. Check processing states across components and work on independent cases. At the next check, inspect original and child jobs. Open details for stalled summaries. Handle pending review within permission or request precise support. When only waiting remains, use supported waits and reread. Respect polling limits. If tools cannot continue, record last state and resumption conditions without promising background monitoring.
- Without spending permission, mark real charge cases Blocked and explicitly record the unverified live path. Test noncharging price displays, insufficient funds, permissions, and validation. Label authorized sandbox, mock, or test payment passes as controlled-environment results. Retain the live gap. Check remaining budget against cost before requesting more.
- Add cases for newly discovered in-scope branches. Recommend out-of-scope work separately. After scripted cases, explore core page families under dimension §5 and assign IDs to new findings.

## Gate 4 after each batch

- [ ] Reread evidence. Review remaining assertions in Failed, Partial, and Blocked cases. Continue independent checks even after failure. Prioritize newly ready dependencies and untested capabilities.
- [ ] Reconcile spending and data changes. List unknown outcomes.
- [ ] Apply [Test design](test-design.md) §7 to rules, states, and data consequences. Record next checks and required help. Start the next ready batch.

## Examples under the [canonical statuses](../SKILL.md)

| UI | Business | Data | Overall | Reason |
| --- | --- | --- | --- | --- |
| Passed | Passed | Passed | Passed | All applicable checks passed |
| Passed | Failed | Not run | Failed | One confirmed violation |
| Passed | Blocked | Blocked | Partial | Charge unauthorized after UI verification |
| Blocked | Blocked | Blocked | Blocked | Browser unavailable and no independent check |
| N/A | Passed | Partial | Partial | Page reread available but required database check missing |

## Collaboration and routing

Collaboration is optional. Verify delegated read-only analysis against the implementation. Parallel test sessions require a user request. Serialize shared browsers, accounts, and objects. Reconcile each contribution with evidence. Avoid hardcoded models, reasoning levels, and session links.

Return to [stage 3](stage-3-cases.md) for new cases. Enter [stage 5](stage-5-findings.md) immediately for anomalies and resume the interrupted case afterward. Enter [stage 6](stage-6-delivery.md) only when stop conditions hold.
