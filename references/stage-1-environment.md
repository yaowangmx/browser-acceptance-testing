# Stage 1. Verify the environment and tools

Read [Browser execution](browser-testing.md) §§1–2. For full project acceptance or configuration work, read all of [Environment configuration](environment-config.md). Retain gaps for inaccessible environments.

## Procedure

1. Identify the source root, stack, dependencies, and test configuration. Inspect Git branches, commits, local changes, and existing worktrees read-only. Inspect an existing requested ref without switching anyone's branch. Ask if inaccessible. Record alternative version evidence outside Git. Without source, use the black-box procedure in scope analysis §3.2.
2. Reuse running services. If stopped, provide the verified start command and ask the user to start them unless already authorized.
3. Identify the actual environment for pages, APIs, storage, and third-party billing. A local page can use live services. Inspect only necessary settings and redact secrets. For full projects or configuration checks, follow [Environment configuration](environment-config.md) through sources, overrides, effective stages, and cross-environment leakage. Separate code from deployment and runtime evidence. Never pass inaccessible production.
   - Distinguish the requested baseline, local source and edits, deployed versions per unit, and observed behavior. A UI difference cannot establish commit ancestry. Current code cannot establish a historical snapshot.
   - Preserve required database verification. First inspect existing read-only access and target environment. Query minimal fields for the same object and related keys. Leave credentials in place. Existing access never expands permission. If needed, request scoped read access or sanitized results. Matching UI views cannot establish shared physical storage.
4. Use [Browser execution](browser-testing.md) §1 to select an authorized tool and verify the target page. Identify minimal missing setup or permissions.
5. Check console, network, screenshot export, viewport control, file writing, API access, and read-only queries separately.
6. Verify identity and role in the actual controlled browser session.

Plans may list build, login, and tools as pending execution prerequisites without triggering business actions.

## Gate 1 for live execution

- [ ] Each URL and environment verified or explicitly Unverified.
- [ ] Connection demonstrated with a harmless action. If unavailable, mark dependent cases Blocked and request support.
- [ ] Record each supporting capability as available or missing.

Save evidence and gaps. Continue independent work in [stage 2](stage-2-analysis.md).
