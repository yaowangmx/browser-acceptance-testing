# Stage 6. Restore, reconcile, and deliver

Read [Scope analysis](scope-analysis.md) §9, [Test design](test-design.md) §7, and [Report](../templates/test-report.md) §§14–16. If test data changed, read [Browser execution](browser-testing.md) §9. Reconcile the whole run in batches if needed.

## Plans only

Check scope, workflows, variants, sources, independently decidable cases, prerequisites, and design gaps. State design completeness. Mark incomplete designs as drafts, fill known gaps, and ask specific questions with their impact. Skip business restoration and live completion criteria. Never mark planned cases Passed.

## Live runs

Before cleanup match each requested object, entry, and outcome, including later requests, to a case and latest evidence. Add missing cases. Return to stage 4 for any ready authorized work. Preserve pending jobs, objects, and outputs needed for rereads.

1. Restore this run's changes through normal business interfaces under [Browser execution](browser-testing.md) §9. Remove only authorized test records and reread to the agreed depth.
2. Trace inventory → cases → assertions → runtime evidence and work backward from each final outcome through handoffs. Reconcile contradictions under [Scope analysis](scope-analysis.md) §9. Report unknown scope, design gaps, representative sampling where individual tests were required, and outstanding assertions. For tool limitations compare every original point with the last successful operation. Resume newly reachable checks. Summarize proven behavior, gaps, IDs, and retest conditions for affected modules. Alternate samples prove only their actual steps.
3. Stop on scope completion, user stop, agreed run-wide budget or deadline, or unresolved prerequisites after asking. Exhausting one allowance pauses only related charges. One success, no new defects, or context pressure cannot establish completion. Save a checkpoint and resume when needed.
4. Preserve necessary redacted evidence. Follow [Browser execution](browser-testing.md) §2 item 5 to close only test-owned groups or tabs and verify closure. Protect unrelated tabs in mixed groups. Record retained or unclosable tabs and reasons. Keep temporary captures in the artifact or temporary directory and clean up unneeded files.
5. After cleanup set the report to Closed. This describes run state only. Provide the path, bounded conclusion, high-priority defects, gaps, and support needed. Separate execution from analysis. Calculate durations from actual timestamps with time zones.
6. Without a request, never commit, publish reports, send messages, modify the skill, or upload results to its author.

For corrections or third-party follow-ups, link each original case and evidence to new evidence and applicable builds. After withdrawing false positives, recheck missing sample and branch coverage. Keep samples, expected differences, evidence locations, and recovery conditions. Merge duplicate IDs and distinguish completed from pending work.

When resuming a delivered run, set In progress first. Keep dated snapshots. Synchronize the current summary, original rows, findings, and spending after each batch. Deliver one current conclusion with cutoff time and last known pending states.

Missing required components or critical flows preclude a full-stack pass. Module conclusions cover only the tested module and verified dependencies. Smoke establishes basic usability only for executed paths. Return to the appropriate stage if unfinished. When waiting for help, save pending work and label interim delivery clearly.
