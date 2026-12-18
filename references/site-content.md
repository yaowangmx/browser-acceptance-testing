# Page completeness and cross-stack copy

Read during stage 2 and before designing web cases in stage 3. Cover all applicable items for full acceptance. Respect narrow scope, smoke and regression agreements. Use [UI review](ui-review.md) for visual layout.

## 1. Compare expected and actual content

1. Derive expectations from requirements, target users, business model, roles, regions, languages, project standards, and approved policies. Existing routes cannot reveal missing pages by themselves.
2. Cross-check routes, catch-all handlers, middleware, CMS publication, navigation, footer, contextual links, and actual pages.
3. In progress, record applicability, scope, location or search boundary, audience, language, sources, evidence, questions, and cases. Keep applicable missing modules.
4. Ask specific questions about uncertain capabilities such as subscriptions, supported regions, or publication rules. Distinguish unknown requirements from verified omissions.

## 2. Candidate modules

| Area | Check when supported |
| --- | --- |
| Product and brand | Home, product and feature descriptions, navigation, about and operator details. Verify identity and claims |
| Discovery and detail | Categories, search, lists, details, help. Distinguish empty results from missing objects |
| Account and access | Login, signup, recovery, profile, expiration, denial, deletion entry. Avoid unauthorized resets or deletion |
| Transactions and benefits | Prices, orders, payment outcomes, subscriptions, cancellation, refunds, invoices, currency, tax wording, cycle, renewal, and benefits |
| Policies and trust | Privacy, terms, cookies and preferences, refund rules, cancellation, licensing and usage limits under confirmed requirements |
| Support | Contact, help, FAQs, feedback, service status. Verify destinations without sending unauthorized messages |
| Errors and recovery | Missing, withdrawn, denied, expired, system error, maintenance, and offline states. Separate routes are optional |
| Administration | Configuration and publishing of content and policies, permissions, empty states, validation, and downstream display |

## 3. Error pages

Identify a known unused path from routing rules. Check top-level, relevant nested, and localized routes. Separately verify missing routes and valid routes with missing or withdrawn objects. Check direct navigation, internal links, and reload. Review explanation, language, brand, navigation, recovery, and sensitive information exposure.

Record document response, data request, and final display separately. A visible 404 cannot establish HTTP status. Evaluate SPA fallback, SSR, and static hosting against actual architecture. Use [SEO and performance](seo-performance.md) for public indexing effects. Check identity and concealment rules before interpreting 401, 403, or login redirects. Leave unsafe error, maintenance, and offline conditions unverified. Label authorized controlled responses separately.

## 4. Policy and service descriptions

- Open actual footer, registration, and checkout links. Check direct load, refresh, mobile, language versions, intended access, and substantive body content. Identify empty templates and wrong destinations.
- Verify title, operator, product, contact, scope, effective dates, version, and updates against approved materials. Flag placeholders, copied brands, dead links, and unsupported promises.
- Compare observed collection, processing, third parties, uploaded content handling, retention, deletion, charges, renewal, and refunds to specific clauses. Missing observed traffic cannot prove absence of third-party processing.
- When required, verify consent, retained versions, withdrawal, and preferences under existing permissions.
- Report completeness and confirmed discrepancies. Leave legal determinations to qualified review. A missing date alone cannot establish illegality.

## 5. Copy and business meaning across components

Check component × module × role × state × language. Reuse shared terminology checks while validating charges, statuses, permissions, and errors individually.

- Cover navigation, headings, labels, hints, actions, dialogs, empty and loading states, success and failure, metrics, notifications, downloads, exports, and configured text. Use internal codes and enums as mapping evidence.
- Compare actual effects of save draft versus publish, delete versus archive, stopping renewal versus immediate loss of benefits, and cash versus credit refunds. Check disabled reasons and recovery.
- Distinguish accepted, queued, processing, success, failure, and partial success using business evidence.
- Verify used and remaining, total and filtered, cash and credits, currency, precision, units, time zones, and expiry. Record original display, source field, formatting, and same-object reread.
- Trace admin, CMS, or translation resources through storage, API, rendered views, notifications, and exports.
- Identify typos, ambiguous phrasing, untranslated keys, interpolation errors, placeholders, conflicting brand names, broken links, and missing translations by exact location. Confirm meaning before flagging historical dates.
- Verify promises such as free, unlimited, permanent, instant, or guaranteed against approved conditions and observed behavior. Distinguish style suggestions from defects.

## 6. Records and completion

Create independently decidable cases for missing pages and semantic discrepancies under M and X6. Record expected modules, basis, actual URL, role, language, entries checked, response, body, recovery, and gaps. For text capture exact redacted wording, location, expected meaning, sources, cross-system evidence, and impact. At closeout reconcile every expected item with an applicability decision and linked cases or specific questions. Keep unverified and missing items visible.
