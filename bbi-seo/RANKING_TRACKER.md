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

## Weekly re-check 2026-12-30 (GSC, data through Dec 28; read-only)
**CORRECTION - the "28-day" totals are not like-for-like.** The Days tab shows data for this property only from Dec 10. The 12/23 baseline therefore held 11 days (Dec 10-20: daily rows sum to 168 clicks), the 12/26 check 15 days, and today 19 days. Totals and query impressions rise simply because days are being added. The windows will not be full until data reaches about Jan 6. Use per-day figures or equal date ranges until then.

| Metric | Baseline 12/23 (11 days) | 12/26 (15 days) | 12/30 (19 days) |
|---|---|---|---|
| Clicks | 168 | 216 | 251 |
| Impressions | 2,620 | ~3,600 | ~4,300 |
| CTR | 6.4% | - | 5.8% |
| Avg position | 8.9 | 9.5 | 10.8 |

Per day: Dec 10-20 = 15.3 clicks / 239 impressions; Dec 21-28 = 10.4 clicks / 210 impressions. Lowest day Dec 25 (4 clicks), back to 19 on Dec 28. The dip coincides with Christmas; cause not proven.

### Key queries (cumulative windows, so compare POSITION, not impressions)
| Query | Baseline imp @pos | 12/30 imp @pos | Clicks 12/30 | Position |
|---|---|---|---|---|
| bbi law group | - @1.0 | 209 @1.0 | 84 | same, #1 |
| bbilawgroup | - @1.0 | 45 @1.0 | 27 | same, #1 |
| bhanu ilindra attorney | - @1.0 | 15 @1.8 | 7 | slightly lower, tiny sample |
| bhanu b ilindra | 2 @1.0 | 3 @1.0 | 1 | same |
| sirui zhang attorney | - (brand group 1.0-1.4) | 6 @1.2 | 4 | same |
| o visa | 86 @15.4 | 97 @16.8 | 0 | lower |
| a and g visa holders | 48 @6.8 | 64 @7.7 | 0 | lower |
| s5 visa (no page on site) | 41 @8.5 | 44 @9.3 | 0 | lower |
| alien in transit | 32 @3.8 | 49 @3.4 | 0 | slightly better |
| alien in transit visa | 23 @8.1 | 35 @6.2 | 0 | better |
| alien crewman visa | 31 @4.0 | 50 @4.2 | 1 | flat |
| v visa | 30 @10.1 | 40 @9.9 | 0 | flat |
| life visa | 13 @8.2 | 15 @7.5 | 0 | slightly better |
| p visa | 10 @28 | 15 @29.3 | 0 | flat/lower |
| immigration lawyer herndon va | 4-5 @6.4-10.8 (local group) | 5 @8.8 | 0 | no new impressions since 12/26 |
| immigration lawyer in herndon va | 4-5 @6.4-10.8 (local group) | 5 @6.4 | 0 | no new impressions since 12/26 |
| herndon immigration lawyer | 4 @10.8 | 12 @10.1 | 0 | flat |

### Retitled pages: equal Thu-Mon ranges before and after the 12/23 change
Format: clicks / impressions @ position. All 8 new titles confirmed live today (HTTP 200).
| Page | Dec 17-21 (before) | Dec 24-28 (after) | All data Dec 10-28 |
|---|---|---|---|
| /outstanding-worker-o-visa/ | 0 / 109 @15.7 | 0 / 78 @35.1 | 0 / 254 @24.6 |
| /foreign-a-visas/ | 1 / 18 @2.4 | 0 / 2 @4.0 | 1 / 73 @3.1 |
| /foreign-officials-g-visa/ | 0 / 47 @9.1 | 0 / 46 @8.8 | 0 / 315 @8.0 |
| /aliens-transit-c-visa/ | 0 / 124 @6.2 | 0 / 111 @7.2 | 0 / 509 @6.1 |
| /crewmen-d-visa/ | 0 / 152 @6.7 | 0 / 142 @7.8 | 1 / 579 @7.0 |
| /life-spouse-children-v-visa/ | 0 / 28 @9.3 | 0 / 15 @11.4 | 0 / 96 @9.7 |
| /life-visas/ | 0 / 40 @7.2 | 0 / 37 @17.9 | 0 / 120 @11.0 |
| /athletes-p-visa/ | 0 / 12 @23.7 | 0 / 11 @31.8 | 0 / 51 @23.6 |
| **Whole site** | 59 / 1.21K @9.4 | 41 / 912 @17.1 | 251 / 4.3K @10.8 |
| /bhanu-b-ilindra/ (new page) | none | 2 / 28 @4.6 | 2 / 28 @4.6 |

### Reading
- New titles: NO benefit visible. Zero clicks on the 8 pages in Dec 24-28, and average position is weaker on 7 of 8. The whole site weakened over the same days (9.4 -> 17.1), over a holiday, so the titles cannot be singled out as the cause. We also do not know when Google recrawled each page.
- Watch: O visa (15.7 -> 35.1) and LIFE visas (7.2 -> 17.9) fell the most. If still down on 2027-01-06, inspect their queries and consider the rollback in TITLE_DRAFTS.md. No change made now.
- Real gain: the attorney bio page now appears in Google (it had 0 impressions on 12/26).
- Local: still nearly invisible, no clicks.
- Next check 2027-01-06, using equal date ranges. Title verdict about 2027-01-20.
