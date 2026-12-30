# Local review - 2026-12-23 (read-only; nothing changed)
Builds on LOCAL_SEO_GBP_AUDIT.md and LISTINGS_AUDIT.md (not repeated). Target: "immigration lawyer herndon va" (GSC: 4-5 impressions, pos 6-11 - almost invisible).

## 1. Google Business Profile (checked in Business Profile Manager)
- BBI Law Group, 12901 Worldgate Dr Ste 540, Herndon VA 20170: Verified, "0 Google updates" (no pending Google-suggested edits), profile strength "Looks good", 1,525 customer interactions (was 1,523).
- Prompts still open: unanswered customer questions (attorney must answer - no legal content by me), add photos, add map to website (site already has a map embed), billing info step, "Get ready for Christmas Eve - update hours" (special hours for Dec 24/25/31 + Jan 1 were already set 2026-12-21; prompt looks generic), get review link/QR code.
- Service area edit from 2026-12-21 (Herndon, VA, MD, DC) not re-inspected in detail.
- Unrelated business in same login: IT America India Private Limited (ignore).

## 2. What ranks for the local query (web search, NOT Google SERP - Google showed a robot check, not bypassed)
Results are dominated by DIRECTORIES: Cornell LII lawyer directory (+ Oyez mirror), Lawinfo, Lawyers.com, Avvo, Martindale, BBB, Justia, UpCounsel, MyVisaJobs. Individual firm sites barely appear. => For this query the realistic route is: complete, consistent, claimed directory profiles (they rank) + GBP/map pack, not only on-site pages.
BBI presence: Justia (Sirui Zhang, mirrored to Cornell/Oyez) yes; Avvo unclaimed; Martindale listed (address unverified); BBB listed (phone = secondary number).

## 3. On-site local signals (live crawl)
GOOD: home title "Immigration Attorney in Herndon, VA | BBI Law Group"; Herndon in titles of contact/about/bio/service pages; address 12901 Worldgate Dr on all checked pages; Google map embed; LegalService schema with correct address, phone +1-703-677-2491, legalName "BBI Law Group, P.C.", areaServed (Herndon, Reston, Chantilly, Sterling, Ashburn, Fairfax, Northern Virginia, DC metro, US), geo coordinates, hasMap, priceRange.
DATA ERRORS found in schema (fixable by me, tiny):
  a) geo longitude is " -77.398022" (leading space) - Rank Math splits "lat, long" on the comma.
  b) hasMap URL contains a literal "&amp;" and a space: https://www.google.com/maps/search/?api=1&amp;query=38.9632006, -77.398022  (should be ...&query=38.9632006,-77.398022).
MISSING in schema: openingHoursSpecification (GBP + site say Mon-Fri 9:00-18:00, closed Sat/Sun - confirmed facts), contactPoint.
sameAs: Facebook, X, LinkedIn company 145359014, Instagram, Google Maps. Not present: Avvo, Justia, BBB, AILA, YouTube (earlier audit mentioned Avvo/Justia - not in live output now).
Observation: "Northern Virginia" appears 0 times in the homepage text though it is in areaServed/GBP (copy change; owner/attorney decision).

## 4. Prioritised actions
Owner/attorney (logins): (1) claim Avvo and complete it; (2) Justia/BBB: phone order + name "BBI Law Group, P.C."; (3) AILA website -> ilindralawgroup.net; (4) check Martindale + naicslist/Vienna stale addresses; (5) answer GBP questions, add photos, send review link to REAL past clients (no incentives); (6) LinkedIn duplicate pages.
Me (needs OK, ~1 snippet, schema only): fix the longitude/hasMap errors; add openingHoursSpecification Mon-Fri 09:00-18:00; (optional) add verified directory URLs (BBB, Justia, Avvo once claimed) to sameAs.
Not doable by me: any Google SERP/local-pack rank check (CAPTCHA); a local rank tracker (Local Falcon/BrightLocal) needs an owner account.

## DONE 2026-12-23 (owner: "Add the snippet") - snippet 13 "BBI - local schema tidy (map coordinates + opening hours)"
rank_math/json_ld priority 150, ACTIVE. Trims latitude/longitude (leading space gone), rewrites hasMap to https://www.google.com/maps/search/<lat>,<lng> (the earlier ?api=1&query= form was re-escaped to &amp; by Rank Math after the filter, so an ampersand-free URL is used), adds openingHoursSpecification Mon-Fri 09:00-18:00 to the firm LegalService node (same hours as GBP/site). VERIFIED live after Breeze purge: valid JSON-LD, 1 H1, nodes present on home, service pages, newsroom. Rollback: deactivate snippet 13.
