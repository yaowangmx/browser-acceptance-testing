# Stage 0. Agree on goals and permissions

Read the entire [agreement template](../templates/test-agreement.md). Map required fields to the user's format if provided. Throughout all stages, reuse rules still in context, reread missing or truncated sections, and record inaccessible material as a gap.

## Procedure

1. Review the request, project instructions (README, CLAUDE.md, AGENTS.md, docs), prior tests, and reporting conventions.
2. Create this run's [agreement](../templates/test-agreement.md). Discover the stack, paths, commands, and directories yourself.
3. Choose mode before scope and depth.
   - Plan only. Analyze and design without business writes or spending. Defer execution permissions and runtime checks until execution. Go from stage 3 to stage 6.
   - Design and run, resume, or recheck. Use existing permissions. A request for both planning and testing requires execution.
   - “Test the project”, “whole site”, “end to end”, and unqualified acceptance requests mean full acceptance of all existing customer, admin, backend, and data components.
   - A named module, page, change, or defect limits coverage to that target and necessary cross-system dependencies. A quick check means smoke testing.
4. Group unresolved blockers into a brief interactive question or chat message. Explain options and effects. Cover scope, exclusions, requirements or demo, success criteria, URLs, environment, live services and billing, roles, session reuse, verification, API and database access, data creation and changes, spending by action and unit, outbound communications, report format and destination. Offer immediate authorized rechecks (recommended where suitable), confirmation after the first pass, or recording only.
5. Match recommendations to the requested coverage. A frontend URL alone cannot narrow full-stack scope. Distinguish present, unknown, and irrelevant components. Silence grants no permission. Update the agreement after answers. Continue independent work while waiting. For login or an inaccessible native file picker, specify the page and exact user action, verify the result, and resume.
6. Use the requested directory, then an established project test documentation directory, otherwise ask. Avoid the project root, `src/`, and `public/`.

## Gate 0

- [ ] Record scope, depth, inclusions, exclusions, and the user's exact restrictions.
- [ ] Record permission per action. For spending, record denial or the action, environment, target, unit, and numeric cap or explicit waiver. Clarify “small amount”. Planned sample sizes confer no authority. Plans may defer confirmation.
- [ ] Record report path, format, recheck policy, and outstanding questions.

Save the agreement. Proceed with independent work in [stage 1](stage-1-environment.md). Missing prerequisites pause only dependent work. Keep gaps visible.
