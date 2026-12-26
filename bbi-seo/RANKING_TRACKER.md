# Ranking tracker (Google Search Console, evidence only)
Source: GSC property https://www.ilindralawgroup.net/ (Google account authuser=3), Performance > Search results, Web, last 28 days. GSC data lags ~2-3 days. Positions are AVERAGES over impressions, not a live SERP rank. Google SERP scraping is blocked (CAPTCHA) so this is the only trustworthy source; no third-party rank tracker is connected. #1 is a goal, not a promise.

## Snapshot 2026-12-23 (window ends ~Dec 20)
Totals: 168 clicks, 2,620 impressions, CTR 6.4%, avg position 8.9.
Branded (bbi / bbl / ilindra / bhanu / sirui): ~310 impressions, positions 1.0-1.4 - already #1 (bbi law group 56 clicks, bbilawgroup 19, bhanu ilindra attorney 3, sirui zhang attorney 4).
Non-branded: ~844 impressions in the 214 queries listed. By average position: top-3 = 17 queries, 4-10 = 80, 11-20 = 24, 21+ = 68.
Informational visa queries carry the impressions, with ~0 clicks: o visa 86 imp @15.4; a and g visa holders 48 @6.8; s5 visa 41 @8.5; alien in transit 32 @3.8; alien crewman visa 31 @4.0 (1 click); v visa 30 @10.1; life visa 13 @8.2.
Local / commercial intent is nearly invisible: immigration lawyer (in) herndon va 4-5 impressions @6.4-10.8; herndon immigration lawyer 4 @10.8; indian divorce lawyers va 11 @18.8; green card representation vienna va 2 @76. No impressions at all for h1b/green card lawyer + Virginia style queries in the top rows.

## Change vs baseline (KEYWORD_MASTER.csv, taken 2026-12-21)
Almost identical: the two 28-day windows overlap by ~26 days, so NO real movement can be claimed yet. Only notable change: "o visa" 12 -> 86 impressions, avg pos 37.7 -> 15.4 (worth watching; O-visa page /outstanding-worker-o-visa/). New: "bhanu b ilindra" 2 imp @1.0.
Changes shipped since baseline that SHOULD show up in GSC over 2-6 weeks: bio page + Person schema, founder/identity schema, blog schema, hub/parent internal links, H1 fixes, speed gains (LCP 11.4 -> ~5.6 s).

## Reading
1. Brand is won. Growth must come from (a) page-1-but-no-click informational visa queries (positions 4-10: CTR is ~0%, titles/snippets are not winning the click) and (b) local commercial queries where the site barely appears.
2. Next levers that need no new legal copy: title/meta tuning for the position 4-10 queries (A and G visa, S-5, alien in transit/crewman, V, life visa) via Rank Math; GBP/listing consistency for "immigration lawyer herndon va"; internal links to those pages (done for hubs).

## Re-check protocol
Same screen weekly (next 2026-12-30): record totals + the rows above; compare against this file. Keep claims to what GSC shows.

## Status check 2026-12-26 (GSC 28 days, last update 3 h ago; GA4 Nov 28-Dec 25)
| Metric | 2026-12-21 baseline | 2026-12-26 |
|---|---|---|
| Clicks | 168 | 216 |
| Impressions | 2,620 | ~3,600 |
| Avg position | 8.9 | 9.5 (more impressions on weak terms; not a drop in brand) |
- Brand: "bbi law group" 77 clicks / 189 imp @1.0; "bbilawgroup" 20/35 @1.0; "bhanu ilindra attorney" 5/10 @1.0; "sirui zhang attorney" 4/6 @1.2. All at #1.
- Non-brand: ~1,117 impressions, 2 clicks. o visa 90 imp @15.7; a and g visa holders 61 @7.6; s5 visa 43 @9.0; alien in transit 43 @3.4; alien crewman visa 39 @4.3 (1 click); v visa 38 @10.1; p visa 13 @28.4.
- Local: immigration lawyer herndon va 5 @8.8 / 5 @6.4; herndon immigration lawyer 10 @9.4. Still tiny.
- Pages: /contact/ 490 imp, /about/ 523, /crewmen-d-visa/ 469, /aliens-transit-c-visa/ 418, /law-enforcement-visas/ 368 (3 clicks). CTR near 0 on visa pages. Retitled pages are too new (changes made 12/23) to judge; compare ~2027-01-20.
- /bhanu-b-ilindra/: NOT in the Pages report (0 impressions).
- GA4: 1,268 sessions; Organic Search 574, Direct 504, Referral 173, Social 9, AI Assistant 1; 69 key events; Organic key-event rate 3.66%.
- Honest read: brand is won; non-brand and local #1 is not reached and is not guaranteed.
