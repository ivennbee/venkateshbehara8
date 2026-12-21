# Performance Baseline – GSC (property https://www.ilindralawgroup.net/, Google account /u/3)
Captured 2026-12-21. Data window only 12/10–12/19/2026 (10 days; property data is new).
| Metric | Value |
|---|---|
| Clicks | 156 |
| Impressions | 2,370 |
| CTR | 6.6% |
| Avg position | 8.6 |
| Indexed / not indexed | 44 / 8 (overview) |
| Breadcrumbs | 26 valid |
| CWV | no data (mobile: 27 URLs HTTPS) |
## Top queries (205 total) – overwhelmingly BRANDED
bbi law group 52c/124i; bbilawgroup 17/26; bbi law 5/16; bbi law firm 5/14; bbl law group 5/10; sirui zhang attorney 4/6; bhanu ilindra attorney 3/8; bhanu ilindra law firm 2/3; alien crewman visa 1/30.
-> Non-branded clicks ≈ 0 so far. Misspelling "bbl" queries exist.
## Top pages (34 total)
/ 129c/635i; /?utm_source=google&utm_medium=organic&utm_campaign=gbp 16/248 (GBP link indexed as separate URL); /contact/ 5/316; /law-enforcement-visas/ 3/304; /about/ 2/341; /crewmen-d-visa/ 1/315; /religious-worker-r-visa/ 1/4; /aliens-transit-c-visa/ 0/308; /foreign-officials-g-visa/ 0/229; /ourservices/ 0/206.
## Observations
- Impressions on niche visa pages (D, C, G, law-enforcement) with ~0 CTR: low commercial value, but show Google surfaces service pages; opportunity to strengthen core pages (family, employment, green card, naturalization, removal defense) instead.
- GBP UTM URL appears as its own page: check canonical handling.
- Other GSC property venkateshbehara.com (u/2) is unrelated; ignore.

# GA4 baseline (captured 2026-12-21)
- Access: Google account authuser=3, account a138608101, property p250801493 (BBI). The default account (authuser=0) holds unrelated properties; ignore.
- YTD (Jan-today): 12K active users, 75K events, 24K views, 27 key events.
- Last 7 days sessions by channel: Organic Search 153, Direct 148, Referral 61, Organic Social 1, AI Assistant 1.
- Source/medium (7d): google/organic 140, (direct) 148, ilindralawgroup.smartlawhub.com referral 38 (own client portal; should be excluded as referral), l.wl.co 14, bing/organic 9, yahoo/organic 4, serpcraft.online referral 6 (likely spam/SEO tool referral; review).
- Geography (7d active users): US 187, India 19, China 8, Brazil 6, France 6, Singapore 6, UK 5. Cities: Ashburn 12, Hyderabad 7, Dallas 6.
- Top page titles (7d views): home 286; Contact Us 69; Family Green Card 18; Employment-Based Green Card 14; Nonimmigrant Visas 9. Older title variants still appear ("Contact – BBI Law Group", "BBI Law Group – Immigration Attorney Herndon, Virginia"), consistent with recent title edits.
## Issues
- GA4 linked to Search Console 2026-12-21 (data appears in GA4 reports within ~48h).
- smartlawhub.com referral should be added to unwanted-referrals list (changes tracking; validate first).
- Need to confirm which of the 27 key events are real leads (form submits/calls).

# Ranking crawl (GSC, 12/10-12/19/2026, top ~100 of 205 queries; see KEYWORD_MASTER.csv, cache/gsc_queries_20261219.tsv)
- Branded (13 queries): 95 clicks / 264 impr, position 1.0-1.4. Already #1.
- Commercial target queries found: "immigration lawyer in herndon va" 6.4 (5 impr), "immigration lawyer herndon va" 9.5 (4), "herndon immigration lawyer" 10.8 (4), "family preference visa lawyer" 11.0 (3), "immigration attorney" 1.0 (2 impr, noise). No impressions at all yet for: immigration attorney virginia, immigration lawyer virginia, green card attorney virginia, naturalization/deportation defense attorney virginia.
- Informational visa queries (19): ~385 impr, 1 click: s5 visa, alien in transit, crewman, a and g visa holders, v visa, o visa/p visa (pos 28-40). Low commercial value.
- Irrelevant (divorce lawyer, other firms): 51 impr, 0 clicks -> not practice areas; ignore.
- Footprint note: "bbi law group reviews" 12 impr at 4.7 -> review/entity signals matter.
