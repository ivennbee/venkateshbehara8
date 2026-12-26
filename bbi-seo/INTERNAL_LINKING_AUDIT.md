# Internal linking audit - service pages (2026-12-22, read-only, no changes)
Crawled all 40 sitemap URLs; 28 are service pages (Service schema). Counted links inside page body (header/footer/nav excluded).
- ORPHANS: none. Every service page has 22-23 inbound links from other service pages.
- 22 individual visa pages (A-V, TN, family/employment/naturalization, K, V...) have a "Related Visas" sidebar (service_categories widget) linking all 27 other services, hubs included.
- Hub pages use a different template (no sidebar) and link DOWN to their children: Labor -> 13 visa pages (A,B,C,D,E,G,H,I,L,O,P,Q,R); Learning -> F,M,J; Life -> K,V; Nonimmigrant -> 4 hubs; Immigrant -> family/employment/naturalization. Each hub also links to /ourservices/ and Nonimmigrant Visas.
- GAPS: (1) Law Enforcement hub has NO child pages to link to (site has no S/T/U-type pages; creating them = new legal content, out of scope per owner rule). (2) Visa pages link to their parent hub only through the flat sidebar list (equal weight to 27 other links); no explicit parent/breadcrumb link. (3) hubs 'Learning'/'Life'/'Labor' don't cross-link to sibling hubs in body (only via Nonimmigrant parent).
- Link text is the page titles (descriptive) - good.
PROPOSAL (needs owner OK, production snippet, adds only link labels/titles, no legal copy): a small snippet printing a one-line "Part of: <Hub name>" breadcrumb-style link above each visa page's heading (Labor: 13 pages, Learning: 3, Life: 2) plus "Related: <sibling hubs>" on hubs; optionally enable Rank Math breadcrumb schema. Expected effect: modest (structure is already healthy).

## IMPLEMENTED 2026-12-22/23 - snippet 11 "BBI - parent/related hub links on service pages"
the_content + elementor/frontend/the_content filters (priority 20), bdevs-services posts only, matched by POST ID (post slugs do not always equal URL slugs - slug matching missed 15 pages).
- 18 visa pages: "Part of: <hub>" (Labor 13: 2435,2442,2455,2460,2466,2473,2480,2487,2494,2500,2506,2513,2520 | Learning 3: 2532,2537,2544 | Life 2: 2551,2558) + 3 Immigrant children (2308,2309,2310 -> Immigrant Visas 2312).
- 4 hubs (Labor 2349, Learning 2362, Life 2373, Law Enforcement 2379): "Related: <other 3 hubs>". Nonimmigrant (2392) and Immigrant (2312) hubs intentionally not changed.
- Link text = existing page titles only; no legal copy. Duplicate guard: skip if class "bbi-parent-link" already in content (a static flag was tried and failed on 3 hubs).
- VERIFIED: 25/27 pages exactly one line, 1 H1 each, HTTP 200; absent on home, /about/, /contact/, /ourservices/. Visual check on /student-f-visa/ OK.
- Note: Breeze "Purge All Cache" via hover-click opened the WP About page once; clicking the admin-bar anchor with JS works. Rollback: deactivate snippet 11.
