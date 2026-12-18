# Browser Acceptance Testing

**English** | [简体中文](README.zh-CN.md)

Use an AI assistant to test a web application in a real browser. Each test records the actions taken, the expected and observed results, and supporting evidence. Cover an entire project, a single module, a change, or a set of known defects.

For example, when testing order cancellation, the assistant checks whether the customer can cancel the order, whether the status persists after a refresh, and whether the admin console shows the same status for that order. If admin or database access is missing, the report identifies what remains unverified.

## Installation

Clone the repository into your assistant's skills directory. For Codex, use the default user skills directory.

```sh
git clone https://github.com/yaowangmx/browser-acceptance-testing.git ~/.codex/skills/browser-acceptance-testing
```

Reload skills in your assistant. For other assistants that support `SKILL.md`, put the entire folder in the appropriate skills directory. Keep `references/` and `templates/` alongside `SKILL.md`.

The instructions and templates are in English. Reports default to English. Request another language in your prompt if needed.

Planning works without a browser. Live tests require an authorized way to control a real browser, such as a built-in browser, an extension, an MCP tool, or an existing Playwright setup. The skill supplies no drivers, test accounts, or paid credits.

## Example prompts

**Review the plan first**

> Use browser-acceptance-testing to analyze the customer site, admin console, and APIs. List the end-to-end workflows, test data, and acceptance criteria. Wait for my approval before running the tests.

**Test a single module**

> Use browser-acceptance-testing to check order lookup and cancellation in development. Use test orders only. Compare customer and admin views. Do not make real payments or refunds. Capture anomalies, reproduction steps, and evidence.

**Run regression tests**

> Read the previous report and review the latest changes. Rerun failed cases and directly affected workflows. Preserve the original results and list anything still unverified.

## Test artifacts

| Template | What it records |
| --- | --- |
| [Test agreement](templates/test-agreement.md) | Scope, environments, roles, permissions, and spending limits |
| [Test progress](templates/test-progress.md) | Completed steps, evidence locations, data changes, and where to resume |
| [Test report](templates/test-report.md) | Case results, defect analysis, suggested fixes, coverage gaps, and data restoration |

Production is read-only by default. Real spending requires explicit permission. If browser access is unavailable, the assistant can still analyze the project and design cases while documenting blocked work. Keep passwords, tokens, and real business data out of this repository.

See [SKILL.md](SKILL.md) for the full workflow and [Third-party notices](references/third-party-notices.md) for sources and licenses.
