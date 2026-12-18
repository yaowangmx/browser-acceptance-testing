# Effective configuration across environments

Read at stage 1 for full project acceptance or configuration work. Build the matrix at stage 2, create cases at stage 3, and verify available runtime evidence during execution.

## 1. Scope and permissions

Identify target environments, applications, and builds. Separate local source, deployed settings, and observed runtime behavior. Production is read-only by default. Avoid starting services, building, editing settings, deploying, changing access, or triggering paid work without approval.

Inspect only necessary names, sources, consumers, and non-sensitive resource identifiers. Never dump environment files, credentials, tokens, complete connection strings, or secrets. Request scoped read access or redacted evidence when deployment settings, build records, or logs are unavailable.

## 2. Sources and environment matrix

Read project configuration mechanisms, startup and build scripts, CI/CD, and deployment instructions.

1. Inventory environments and deployment units including customer app, admin, backend, and jobs. Establish intended resource ownership and approved sharing.
2. Trace defaults, environment files, build arguments, CI variables, deployment settings, runtime injection, service discovery, and overrides in the project's actual precedence order.
3. Distinguish public values embedded in browser assets at build time from server startup or request-time settings. Verify the deployed artifact and effective version. Later variable changes may leave earlier builds unchanged.
4. Record setting and consumer, environment, unit, build, expected use, evidence of ownership, source, override, fallback, effective stage, sanitized observation, evidence level, gap, next action, and linked case.

## 3. Architecture-specific checks

| Group | Inspect |
| --- | --- |
| Site, API, admin, WebSocket | Actual destinations, proxies, rewrites, server calls, relative resolution, localhost, staging, old domains, unreachable URLs |
| Build, defaults, switches | Development fallbacks, mocks, debug routes, test flags, disabled authentication, missing versus empty values, actual activation |
| Database, cache, queue, search, storage, CDN | Approved aliases, tenant, namespace, bucket, queue, index, public asset path, cross-environment collisions. Accept verified intentional sharing |
| Login and trust boundaries | Origin, allowed origins, cookie domain, path, security attributes, OAuth redirects, sessions, and authentication settings. Never relax protections to bypass a failure |
| Billing, generation, external services | Sandbox or live, merchant and project aliases, pricing, quotas, callbacks, webhooks, sender domains, templates, SMS and AI environments. Historical receipts alone cannot verify a new transaction |
| Jobs and schedules | Worker and backend targets, queue, switches, time zones, callback base, builds, available health and run logs. Never replay production jobs |
| Public content | Domain, canonical, sitemap, robots, noindex, assets, language, brand, contact, policies. Match each environment's publication policy |
| Monitoring and limits | Log and monitoring ownership, reporting tags, timeouts, upload limits, feature flags, and agreed budgets |

## 4. Detect development settings in production

- Trace each consumer to the winning source. Verify whether missing production values activate development defaults. Resolve actual URLs before interpreting names.
- Compare builds and identifiers for customer, admin, backend, and workers. Confirm shared resources are intentional and appropriately separated.
- Use authorized harmless browser visits. Compare actual API and asset destinations, redirects, console, and network observations. Corroborate server-side targets with authorized read-only deployment or log evidence. A production-looking URL or HTTP 200 cannot establish dependency ownership, authentication, jobs, or billing.
- Record a development default in source as a source fact. If overrides are unavailable leave deployed behavior Unverified.
- Pause dependent writes and charges when cross-environment risk appears. Report affected units and evidence immediately. Continue safe independent checks.

## 5. Results and completion

For each case document expected basis, target, build, source, overrides, effective stage, sanitized facts, impact, and gaps. Use Partial or Blocked for evidence limits according to actual execution. Distinguish unverified conditions from confirmed mismatches. Full project acceptance requires decisions for each included deployment unit and critical setting. Never extrapolate from development. After an authorized correction, verify the new build and deployment, rerun the failed assertion, and check affected consumers.
