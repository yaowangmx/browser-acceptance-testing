# SEO and web performance

Use for full web acceptance including private admin pages, publishing workflows, or explicit SEO and performance requests.

## 1. Scope and environment

- Check public pages for SEO and performance. For private pages verify intended access and indexing boundaries and measure actual workflows.
- Restrict module checks to affected pages and shared settings. Derive public and excluded URL inventories from routes, publishing records, and sitemaps. Record expected domains, canonical targets, crawler policy, and environment. Intentional development noindex is valid.
- Use only authorized browser, network, file, and measurement tools. HTTP reads can clarify raw responses. They cannot establish crawler behavior. Request minimal evidence for missing headers, source HTML, or measurements.
- Use Search Console or PageSpeed Insights only within permission. Never upload private URLs, source, reports, credentials, or authentication state for scoring. Sitemap submission, indexing requests, configuration changes, deployments, load tests, and driver installation fall outside read-only acceptance.

## 2. Minimum SEO checks

**Per public domain**

- [ ] Verify robots.txt response, final URL, content, user-agent rules, resources, and sitemap declarations.
- [ ] Parse applicable sitemaps and indexes. Check absolute URLs, domain, omissions, duplicates, and exclusions.
- [ ] Verify documented behavior for missing URLs, including 404 or 410 where appropriate.
- [ ] Check HTTP to HTTPS and preferred host redirects for loops and unintended destinations.

**Per public page family**

State which pages each sample represents.

- [ ] Compare direct visit, internal navigation, and refresh for status, final URL, and content.
- [ ] Check page-specific title changes, descriptions, heading hierarchy, and visible primary content.
- [ ] Check canonical host, protocol, path, and parameters against the content.
- [ ] Compare robots metadata and X-Robots-Tag with intended visibility.
- [ ] Verify discoverable navigation and rendered links.
- [ ] Inspect meaningful image alternatives and empty decorative alternatives.
- [ ] Check applicable hreflang targets, reciprocal and self references, locale, and availability.
- [ ] Validate existing or required structured data against type, syntax, and visible content.

**Per publishing workflow**

Follow one object through authorized publication, consumer access, internal links, and sitemap inclusion. Check withdrawal or removal under the agreed policy and propagation window.

## 3. Interpretation

Inspect actual responses before interpreting rendered pages. Technical checks cannot establish indexing or ranking. See [Google SEO starter guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).

- **Crawling and indexing**. Match Allow and Disallow to applicable agents, pages, and resources. Record conflicts with page directives. Crawling restrictions cannot protect secrets or prove exclusion. A blocked crawler may miss noindex. Assess missing files against the project and actual responses. See [robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro) and [indexing directives](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).
- **Sitemaps**. Inspect index children in scope, encoding, format, duplicates, absolute destinations, state, canonical, and indexing intent. Compare lastmod to substantive changes. Respect official size and count limits. Avoid treating priority or changefreq as ranking controls. Establish sitemap requirements first. See [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
- **Routes**. Compare redirects, final status, and content on direct load, navigation, and refresh. Verify documented exclusion, removal, or redirection rules. HTTP 200 alone proves no indexing. See [HTTP status codes](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
- **Canonical and locale**. Compare paths, protocol, parameters, domain, and sitemap. Check consolidation of actual duplicates. Distinct content or pagination should follow project policy. Evaluate missing annotations in context. See [canonical URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) and [localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions).
- **Titles and body**. Distinguish HTML title, visible heading, and element title attributes. Check for stale titles. Avoid arbitrary lengths or keyword density. Search snippets can differ. See [title links](https://developers.google.com/search/docs/appearance/title-link).
- **Images and discoverability**. Check loading, accessible resources, useful alternatives, context, and link purpose. Visibility after scrolling or clicking does not establish crawler discovery. See [image SEO](https://developers.google.com/search/docs/appearance/google-images) and [decorative images](https://www.w3.org/WAI/tutorials/images/decorative/).
- **Rendering and structured data**. Compare initial HTML, rendered DOM, and key resources for content, links, canonical, and directives. Neither an empty initial body nor successful browser rendering settles crawler behavior. Validate applicable structured data without promising rich results. See [JavaScript SEO](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) and [structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).

Record intended policy, response evidence, rendered behavior, differences, and unresolved questions.

## 4. Actual search presence

With authorized data, record inspection date, URL, indexing status, and selected canonical. Keep live accessibility separate from indexed state. For search observations record query, locale, region, device, and time. A screenshot or site query cannot establish complete coverage, stable rank, or causation. Label newly published pages and inaccessible data accurately. Avoid unrequested monitoring. See [URL inspection](https://support.google.com/webmasters/answer/9012289) and [site query limits](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site).

## 5. Performance

Measure content availability, interaction, stability, and background completion separately across public and admin workflows.

### 5.1 Measurement conditions

Record route, role, data volume, running build, development or production mode, device and viewport, tool version, network, CPU, cache, and first compilation. Compare equivalent conditions. Isolate development compilation, hot reload, and volume differences. Avoid automatic builds and production extrapolation.

### 5.2 Minimum checks

- [ ] Observe main content appearance, blank intervals, and LCP where available.
- [ ] Measure feedback for input, filtering, dialogs, and submission including interaction latency when available.
- [ ] Observe shifts from images, fonts, and async content. Capture CLS if supported.
- [ ] Check large assets, failures, duplicates, blocking requests, and cache effectiveness.
- [ ] Inspect rendering and scrolling on long lists.
- [ ] Separate job completion from input responsiveness.

### 5.3 Tools

Use approved existing DevTools, Lighthouse, or PageSpeed Insights data. Keep inaccessible local or authenticated pages private. Check whether reload can retrigger jobs or charges. If instrumentation is unavailable, describe observed stalls or shifts and request existing measurements. Keep subjective observations qualitative.

### 5.4 Metrics and evidence

- Inspect request timelines, TTFB, FCP, LCP, critical dependencies, resource sizes, and cache behavior. Link bottlenecks to measured effects.
- Exercise typical controls. Record concrete interactions, feedback latency, long tasks, and shifts. Polling intervals cannot measure exact job duration.
- Preserve lab settings, raw reports, run count, individual results, and range or median for repeated comparable measurements. Never cherry-pick. TBT from navigation is distinct from INP. Leave missing samples unknown.
- For CrUX, PSI, or other field data record sampling window, page or origin granularity, device segment, and percentile. PSI can reflect a 28-day window and origin fallback. Avoid treating aggregates as instantaneous build measurements.
- Separate client duration, server processing, dependency round trips, and transfer. Record counts, repeated reads, payload sizes, and timing where available. A large response alone cannot identify slow SQL. Report unknown causes and real development blockers even when topology differs.

### 5.5 Thresholds

Keep official reference values, project thresholds, and observations separate. Reference good values for Core Web Vitals are LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1 at field p75 by mobile and desktop. Single tests or lab averages cannot establish field p75. Preserve missing data. See [Web Vitals](https://web.dev/articles/vitals) and [PSI data limits](https://developers.google.com/speed/docs/insights/v5/about).

Without agreed criteria report observations against reference values. Establish measurement method and criteria before formal judgment. Avoid arbitrary perfect scores or universal API limits. Record clear functional blockers independently. Scores cannot guarantee rankings. See [page experience](https://developers.google.com/search/docs/appearance/page-experience).

## 6. Records and closeout

Reuse case IDs. Record URL, family, publication state, environment, expectation, actual evidence, date, tool, result, and limitations. Identify untested families, unread sitemap children, inaccessible search data, and missing metrics. Separate confirmed issues, observations, suggestions, and environment limits. Pass only completed applicable checks.
