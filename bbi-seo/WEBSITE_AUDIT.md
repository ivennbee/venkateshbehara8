# Website Audit (2026-12-21)
## CRITICAL: bbilawgroup.com is a mirror of www.ilindralawgroup.net
- bbilawgroup.com/ returns 200 with the other domain's content: canonical, og:url, schema @id, sitemap and ALL assets (179 refs) point to www.ilindralawgroup.net.
- Result: Google is told the canonical home is ilindralawgroup.net; bbilawgroup.com is unlikely to rank. Needs owner confirmation on intended primary domain (rebrand?) and a fix at WordPress/host level (site URL, canonical, 301s).
- bbilawgroup.com: /robots.txt, /sitemap_index.xml, /sitemap.xml, /wp-sitemap.xml all 404. HEAD requests return 405.
## ilindralawgroup.net (source site)
- Rank Math + Breeze cache; robots.txt allows Googlebot and AI crawlers (GPTBot, ClaudeBot, PerplexityBot etc.).
- Sitemap index: post, page, awsm_job_openings, bdevs-services, service-categories (37 URLs total).
- Homepage title "Immigration Attorney in Herndon, VA | BBI Law Group"; LegalService schema present; GTM present.
- No duplicate titles. Missing meta description: /service-categories/immigrant-visa/, /service-categories/nonimmigrant-visa/. Two H1s: those plus /news-updates/, /newsroom/, /ourservices/ (likely /news-updates vs /newsroom overlap: check cannibalization).
- Brand mismatch: site name "BBI Law Group" vs domain/content "Ilindra Law Group" (smartlawhub.com ref) -> NAP/entity consistency risk.

## DECISION (2026-12-21, owner): primary domain = https://www.ilindralawgroup.net
- Existing canonicals on ilindralawgroup.net are already correct; no canonical change needed there.
- bbilawgroup.com should 301 (path-preserving) to www.ilindralawgroup.net. This is a hosting/DNS-level change -> prepared, not executed (blocker below).
- Open: firm name shown is "BBI Law Group" on an "ilindra" domain; confirm legal/brand name to standardise NAP, schema and directory listings.

## DECISION: legal/brand name = "BBI Law Group, P.C." (owner, 2026-12-21)
- Use consistently in schema name/legalName, titles, footer, directories, GBP. Audit "Ilindra" mentions in content/schema/social profiles for cleanup (needs WP access).
