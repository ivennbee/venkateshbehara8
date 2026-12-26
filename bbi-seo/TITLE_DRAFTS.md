# Title / meta description drafts - 2026-12-23 (DRAFT, nothing applied)
Scope: wording of SEO titles and meta descriptions only (Rank Math fields). No page body text, no new legal statements; every description sentence is the existing one or a neutral pointer ("compare with the A visa", "talk to us"). Targets = queries from GSC at page-1-or-near positions with ~0% CTR (see RANKING_TRACKER.md). Limits: title ~60 chars (a few at 61-62 may be truncated by Google), description <= 155. No ranking or CTR promise - this is a test; measure in GSC after 3-4 weeks.

| Page | Target query (GSC) | Current title | Proposed title | Desc change |
|---|---|---|---|---|
| /outstanding-worker-o-visa/ | o visa (86 imp @15.4) | O-1 Visa Lawyer in Herndon, VA | BBI Law Group (46) | **O Visa (O-1): Extraordinary Ability | BBI Law Group** (51) | yes |
| /foreign-a-visas/ | a and g visa holders (48 imp @6.8) | A Visa for Foreign Government Officials | BBI Law Group (55) | **A Visa Holders: Foreign Government Officials | BBI Law Group** (60) | yes |
| /foreign-officials-g-visa/ | a and g visa holders (same query) | G Visa for International Organizations | BBI Law Group (54) | **G Visa Holders: International Organizations | BBI Law Group** (59) | yes |
| /aliens-transit-c-visa/ | alien in transit / alien in transit visa (32+23 imp @3.8/8.1) | C Visa for Transit Through the U.S. | BBI Law Group (51) | **Alien in Transit (C Visa) Through the U.S. | BBI Law Group** (58) | yes |
| /crewmen-d-visa/ | alien crewman visa (31+14 imp @4.0/5.1) | D Visa for Crewmembers | BBI Law Group (38) | **Alien Crewman (D Visa) for Ship & Airline Crew | BBI Law Group** (62) | yes |
| /life-spouse-children-v-visa/ | v visa (30 imp @10.1) | V Visa for Family of Green Card Holders | BBI Law Group (55) | **V Visa: Family of Green Card Holders | BBI Law Group** (52) | no (keep) |
| /life-visas/ | life visa (13 imp @8.2) | K & V Visas for Fiancé(e)s and Spouses | BBI Law Group (54) | **LIFE Visas (K & V) for Fiancé(e)s and Spouses | BBI Law Group** (61) | no (keep) |
| /athletes-p-visa/ | p visa (10 imp @28) | P Visa for Athletes & Entertainers | BBI Law Group (50) | **P Visa for Athletes, Artists & Entertainers | BBI Law Group** (59) | no (keep) |

## Proposed descriptions (only where changed)
- /outstanding-worker-o-visa/ (146): The O visa is for people with extraordinary ability in sciences, arts, education, business or athletics. See the evidence needed, then talk to us.
- /foreign-a-visas/ (139): The A visa is for representatives of foreign governments traveling to the U.S. for official activities. See how it differs from the G visa.
- /foreign-officials-g-visa/ (145): The G visa is for foreign government representatives and employees of international organizations working in the U.S. Compare it with the A visa.
- /aliens-transit-c-visa/ (136): The C visa is for aliens in transit: foreign nationals passing through the U.S. on the way to another country. Learn what you must show.
- /crewmen-d-visa/ (142): The D visa, for the alien crewman, covers crewmembers of ships and airplanes entering the U.S. while serving on board. Learn the requirements.

## Not covered
- s5 / s-5 visa (84 impressions, positions 7-8.5): the site has NO S-5 page, so nothing to retitle. A page would be new legal content - out of scope under the owner's rule; flag for the attorney.
- Local queries (immigration lawyer herndon va): handled by listings/GBP, not title tweaks.

## How to apply (needs owner approval)
Set Rank Math title + description per page, then Breeze purge and re-fetch to verify. Rollback = restore the 'Current title' column (kept in this file) and the current descriptions listed in CONTENT_OPTIMIZATION_LOG.md. Measure CTR per page in GSC, 28 days before vs after, starting 3-4 weeks after applying.

## APPLIED 2026-12-23 (owner: "Apply titles")
Set rank_math_title on 8 posts (IDs: o 2500, A 2435, G 2473, C 2455, D 2460, V 2558, life 2373, P 2506) and rank_math_description on 5 (o, A, G, C, D) via Rank Math REST updateMeta; Breeze purged. VERIFIED live: <title> and og:title match the Proposed column on all 8; descriptions updated on the 5; 1 H1 each. Baseline for measuring: GSC 28-day window ending ~Dec 20 (see RANKING_TRACKER.md); compare CTR/position per page from about 2026-01-20 onward.
ROLLBACK: re-send updateMeta with the "Current title" column values (and the old descriptions listed in CONTENT_OPTIMIZATION_LOG.md / this file's earlier table) or edit in Rank Math per page.
