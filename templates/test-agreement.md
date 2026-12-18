# Test agreement

Fill from project evidence and the request. Adapt fields while retaining scope, permissions, and delivery. Ask only about consequential gaps, then update this file and affected cases. Blank or pending fields confer no permission. Quote existing approvals. Record roles and controlled credential locations only. Keep passwords, tokens, and verification codes out.

## 1. Goals and scope

- Run ID, date, time zone
- Project and business goal
- Scope — full project, module or workflow, changes, regression
- Mode and request — plan only, plan and run, resume or recheck
- Depth — smoke, full acceptance, regression. Time limit if any
- Exact user instructions, especially restrictions and exclusions
- Change window or commit range, baseline, current version
- Prior regression report and defect IDs
- Included components, modules, workflows, roles
- Exclusions and remaining handoffs to check
- Requirements, demo, designs, API documentation
- Conflicting or uncertain rules
- Supported browsers and viewports. Label tester-selected samples
- UI comparison basis and priority page families
- Scope or reason for N/A for basic security, compatibility, responsiveness, accessibility, languages, SEO, performance
- Completion criteria and stop conditions

## 2. Project and environment

| Component | Source path | Branch, commit, local edits | URL | Local, test, staging, production | Running build evidence |
| --- | --- | --- | --- | --- | --- |
| Customer app |  |  |  |  |  |
| Admin console |  |  |  |  |  |
| Backend and related services |  |  |  |  |  |

- Stack, conventions, prior test locations
- Running services and reuse, or verified startup command awaiting user action
- Actual environments for APIs, databases, billing, and messaging
- Environments and deployment units in scope, expected resource ownership, read permissions, available deployment and runtime evidence, inaccessible targets
- Skill version and source, separate from application build
- Browser tool, permission scope, connection check, actual browser and tab
- Current-tab console and network access, restrictions, permission prompts
- Screenshot export, viewport adjustment, file writes, API calls, database reads

## 3. Components and workflows

Ask about missing URLs, accounts, or tools. Preserve gaps. Explain absent components and how exclusions limit conclusions.

| Component | Module and role | Entry and environment | Identity and access method | Included, excluded, or N/A with basis | Required verification depth | Missing prerequisites |
| --- | --- | --- | --- | --- | --- | --- |
| Customer app |  |  |  |  |  |  |
| Admin console |  |  |  |  |  |  |
| Backend |  |  |  |  |  |  |
| Storage |  |  |  |  |  |  |

- Primary workflow — actor → action → state transitions → beneficiary and result
- Module boundary and dependencies
- Expected content based on site purpose, business, audience, regions, languages, standards, approved policies, and service descriptions. Open questions

## 4. Login and assistance

| Purpose and role | Account alias | Login method and state | Who handles codes or QR scans | Allowed actions |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

- Permission to reuse current session
- Test account and data preparation
- User action, entry point, completion signal
- Help for expired sessions or insufficient privileges

## 5. Permissions and spending

Record Allowed, Denied, or Pending and quote the user for each action. Browsing permission excludes charges, outbound messages, and production writes. Development can incur real costs.

| Action | Decision and basis | Environment and target | Count, total, unit | Stopping and restoration |
| --- | --- | --- | --- | --- |
| Create test records |  |  |  |  |
| Edit or delete designated test records |  |  |  |  |
| Paid generation, API calls, credits or quota | Denied by default |  |  |  |
| Payments, orders, refunds | Denied by default |  |  |  |
| Email, SMS, push, publication | Denied by default |  |  |  |
| Read-only database queries |  |  |  |  |
| Direct database writes | Denied by default |  |  |  |
| Non-destructive security observations | Only within test scope. Passive in production |  |  |  |
| Start development services | Denied by default |  |  |  |
| Change application code or add persistent scripts | Denied by default |  |  |  |

- Billable items, currencies, units, and unit-cost evidence. Keep separate caps
- Numeric caps or quoted waiver, used amounts, uncertain operations. Sample plans convey no authority
- Coverage of failure paths, duplicate submissions, retries
- Approved sandbox, test payment, or mock and limits of its evidence. Block unauthorized charges while continuing free checks
- Irreversible effects and acceptance basis
- Pause new spending when cost or allowance is unclear

## 6. Rechecks

- Immediate within permission (recommended), decide after first pass, record only, or pending
- Choice and source
- All findings, selected IDs, or severity
- Repeatable actions, spending limits, restoration

Rechecking grants no repair permission.

## 7. Data, evidence, and delivery

- Permitted objects, creation method, prefix such as `QA-YYYYMMDD-NNN`, cleanup
- Protected records, audit history, irreversible changes
- Required reread — page, API, read-only database
- Available proof and gaps without database access
- User or skill report template
- Agreement, progress, and report paths and update policy
- Temporary and retained evidence locations, redaction, cleanup
- Delivery via local file, chat, or explicitly agreed channel

## 8. Current readiness

| Missing information or help | Affected components and cases | Question asked | Answer and basis | Status and next action |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

- Ready now
- Minimal user action needed
- Excluded or prohibited
- Last updated

## 9. Example questions

Combine only relevant unanswered questions.

- Which scope should I cover? Full acceptance includes the customer app, admin console, backend, and data. Other options are a specific module, recent changes, or known defects.
- Are these customer and admin URLs correct? Are the APIs and billing services live?
- May I reuse your signed-in session for these roles? Please complete verification on the page and keep passwords out of chat.
- These flows cost credits. Which actions and limits do you authorize? For example, up to five generations and 20 credits total. Without permission I will run the free checks.
- May I create and restore test orders? Which records must remain untouched?
- Should I recheck findings immediately within permission, review them after the first pass, or only record them?
- May I save the report in the project's existing test documentation directory?
