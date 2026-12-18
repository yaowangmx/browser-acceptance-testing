# UI layout, interaction, and usability

Review customer and admin interfaces under the agreed conditions. Verify what users can see, understand, operate, and recover from.

## 1. Define scope

1. Use [Site content](site-content.md) to compare expected pages with actual locations. Keep missing modules visible. List actual page families such as home, lists, search, details, creation, account, pricing, payment, errors, admin filters, editing, review, and dashboards.
2. Identify populated, empty, loading, success, error, disabled, restricted, expanded, and overlay states where applicable.
3. Use [Test dimensions](test-dimensions.md) X2. Record actual viewport and zoom. For desktop-only admin include dense data at supported widths.
4. Compare designs, demos, conventions, and peer pages. Without a design, document concrete obstacles and separate preferences.
5. Document which pages a shared layout sample represents. Verify page-specific differences individually.
6. Use UI N/A for API-only or data-only work. Document explicit exclusions separately.

Record results by page family × role × viewport × state.

### 1.1 Inventory interactive controls

1. Inspect actual rendered pages with the authorized browser. Combine visible evidence with DOM or accessibility information where available. Include links, buttons, fields, selectors, radio groups, checkboxes, switches, tabs, menus, sorting, pagination, row actions, file and drop areas, editors, icons, and interactive cards.
2. Check initial and scrollable regions. Within scope expand menus, dialogs, and conditional controls. Revisit roles and states as available.
3. Observing a control grants no authorization to spend, send, delete, or publish. Opening a dialog can itself cause changes. Ask if effects are unclear. Avoid forcing unavailable roles and states.
4. Assign stable IDs such as `EL-ORD-001`. Record accessible name, type, region, object category, conditions, and evidence. Distinguish duplicate names. Refresh temporary tool references after page changes. Describe location when no reliable selector exists.
5. Distinguish observed from pending. Retain expected controls that were unreachable, with search boundaries. Test hidden or disabled rules without bypassing them.
6. Deduplicate repeated rows only for verified equivalent controls and rules. State sampling rationale and ownership or state differences. Preserve distinct contexts, permissions, effects, regions, and entry points.
7. Update the inventory after state changes. After each batch find controls without points, points without cases, and unverified conditions. Fill or explain gaps.

### 1.2 Feature → control → test point → case

Reuse capability IDs such as `CAP-ORD-01`. Link stable control IDs with role, page, and state. Assign point IDs such as `TP-ORD-001` to individual rules, expected effects, and sources. Link the report cases specifying data, prerequisites, steps, and proof. For backend or data-only checks explain control N/A. Count discovery, mapping, execution, and verification separately.

Example: order filtering → status selector → only paid orders shown → compare a mixed-status sample and count with the source. Add distinct tests for clearing, pagination, and export when applicable.

## 2. Review each page

1. Wait for stability. Compare initial and final states to distinguish loading from persistent defects.
2. Inspect above the fold, middle, bottom, nested regions, and horizontal overflow.
3. Follow the inventory and mappings. Register new controls and execute allowed checks.
4. Inspect immediate feedback and final state.
5. Check consistency after refresh, Back, or navigation.
6. Save results immediately.

Inspect the images themselves. Use full-page thumbnails to locate details, then check text, icons, transparent areas, and apparently empty cards at native size. Recapture at the actual viewport if needed. Record scroll, zoom, and loading state. Keep ambiguous evidence as an observation.

DOM presence and identical classes cannot establish visibility. Inspect bounds, computed styles, and occlusion where available, then verify visually. Scroll lazy content into view and wait. Separate selected values, preview, and actual output. For example, inspect transparency in the output independently. For unavailable controls check loading, permission, data, overlap, and tool targeting first.

## 3. Three review areas

### 3.1 Visual layout

- [ ] Consistent spacing, alignment, type hierarchy, and visual grouping.
- [ ] Long titles, numbers, and column headings wrap or truncate with access to their full values.
- [ ] No accidental horizontal overflow, double scrollbars, or clipping.
- [ ] Fixed elements leave controls, content, and anchor targets visible.
- [ ] Dialogs, dropdowns, and tooltips stack correctly and remain usable on narrow screens.
- [ ] Media preserves aspect ratio and provides fallback.
- [ ] Table headings, values, and fixed columns align under scrolling and dense data.
- [ ] Stable layout after loading and readable text in supported themes.

### 3.2 Interaction and feedback

- [ ] Discoverable primary actions and clear hover, focus, selection, and disabled states.
- [ ] Immediate busy feedback, duplicate prevention, and accurate completion feedback.
- [ ] Inline validation clears after correction.
- [ ] Menus and dialogs open, dismiss, and manage focus correctly.
- [ ] Filtering, clearing, paging, refreshing, and Back preserve the intended state.
- [ ] Errors explain the cause and offer a usable retry, return, or reset.
- [ ] Destructive actions require appropriate confirmation.
- [ ] Main controls support keyboard operation under [Test dimensions](test-dimensions.md) X3.

### 3.3 Information and usability

Use [Site content](site-content.md) for cross-system semantics and policies.

- [ ] Titles, hints, empty states, and errors match the current object, tab, filter, and action.
- [ ] Price, quota, units, and charge timing agree with actual effects.
- [ ] Totals distinguish filtered from overall counts. Status terms and metrics remain consistent.
- [ ] Editing again clears misleading saved indicators. Failures remain visible and recoverable.
- [ ] Editor fields, preview, and consumer behavior agree. Verify dependencies before judging hidden fields.
- [ ] Payment, expiry, benefits, and branding reflect actual outcomes. The next step is clear.

Treat arbitrary filenames or branding preferences as suggestions unless a requirement or demonstrated obstacle establishes a violation.

## 4. Common symptoms

Look for clipped button text, misplaced wrapped controls, dropdowns cut off by containers, unscrollable mobile dialogs, duplicate submissions during loading, console-only errors, empty lists with impossible page counts, hidden anchors, broken images, drifting table columns, low contrast, stale tab content, and success messages for the wrong object.

## 5. Triage

Apply [Defect diagnosis](defect-diagnosis.md) §3. Record position, state, viewport, symptom, expected basis, user impact, and evidence. Rate actual impact. Separate symptoms from causes and suggestions. An error overlay proves its appearance alone.

## 6. Records and completion

Record page family, URL, role, actual viewport, state, layout, feedback, information quality, evidence, gaps, and UI status. Passed requires all agreed areas with adequate evidence. Incomplete regions, missing visual proof, or untested key states warrant Partial after some execution. Reconcile mappings and dynamic conditions. Review observations for new evidence. Summarize workflow and UI outcomes separately.
