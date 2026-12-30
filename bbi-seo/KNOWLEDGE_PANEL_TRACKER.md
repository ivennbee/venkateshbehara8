# Knowledge Panel / Personal Entity Tracker - Bhanu B. Ilindra
Google alone decides whether a Knowledge Panel appears. This tracks eligibility signals only. Baseline 2026-12-21. Re-check weekly (same day each week).

| Check | Baseline 2026-12-21 | Re-check method |
|---|---|---|
| Name indexed (official page ranks for "Bhanu B. Ilindra") | NO. No attorney page exists; draft 3128 unpublished. Third-party pages (SiliconIndia, about.me, Avvo) surface instead (WebSearch, not Google SERP) | Google "Bhanu B. Ilindra" logged-out; GSC Performance, query contains "ilindra" |
| Official bio in search | No | site:ilindralawgroup.net "Ilindra"; URL Inspection on /bhanu-b-ilindra/ after publish |
| Google associates him with BBI Law Group | Not observed / not tested | Search "Bhanu Ilindra BBI Law Group"; look for firm panel/GBP mention |
| Profiles discoverable | Avvo (unclaimed), about.me, SiliconIndia; personal LinkedIn URL unconfirmed (supplied URL 404) | Search name + each platform |
| Consistent entity info (name, title, firm, city, photo) | NO: Herndon vs Vienna VA; phone variants; no common descriptor/photo | Compare drafts in AGENT7 log section 7 against each profile |
| Schema live (Person) | Draft only | Rich Results Test / view-source after publish |
| Photo | 220x220 only | Replace with >=1200px |
| Knowledge Panel for name present | NOT observed (Google SERP not checkable by automation; CAPTCHA) | Manual logged-out search by owner; record screenshot |
| Referenced in AI results | NOT tested | Run AI test script (AGENT7 log section 8); log answers |

## Weekly log
| Date | Name indexed | Bio page indexed | BBI association | Profiles consistent | Panel | AI mentions | Notes |
|---|---|---|---|---|---|---|---|
| 2026-12-21 | no | n/a (draft) | unknown | no | not observed | untested | baseline |

## Update 2026-12-22
- Attorney page published: https://www.ilindralawgroup.net/bhanu-b-ilindra/ (live, indexable, Person schema, linked from /about/, now in page-sitemap.xml).
- Person.sameAs: LinkedIn https://www.linkedin.com/in/bhanu-b-ilindra-5a20618 (owner-approved, NOT yet verified as publicly reachable).
- Owner-confirmed fact: Bhanu is the FOUNDER of BBI Law Group, P.C. (not yet shown on the page / Organization schema).
- Still open: >=1200px headshot, NY registry verification, third-party profile updates (Avvo, AILA, Justia, Martindale, about.me), GSC "Request indexing".

## Weekly check 2026-12-23 (WebSearch + direct fetch; NOT a Google SERP - Google blocks automation)
| Date | Name indexed | Bio page indexed | BBI association | Profiles consistent | Panel | AI mentions | Notes |
|---|---|---|---|---|---|---|---|
| 2026-12-23 | NO (official page absent from results for "Bhanu B. Ilindra" attorney; about.me, Avvo, Justia, SiliconIndia surface) | not found in results (site: query returned nothing from the domain; likely not indexed yet - 1 day after publish) | YES on third parties: about.me, SiliconIndia ("Founder"), Justia, NAICS list link him to BBI Law Group | NO: Vienna (about.me) vs Herndon 1037 Sterling Rd (Justia) vs Herndon 12901 Worldgate Dr (Avvo/Cornell) | not observed (cannot check Google SERP; owner to check logged-out) | untested | see below |
Live-site checks (all OK): /bhanu-b-ilindra/ HTTP 200, index/follow, title "Bhanu B. Ilindra | Attorney at BBI Law Group, P.C. in Herndon, VA"; Person schema @id /#bhanu-ilindra with jobTitle "Founder and Immigration Attorney", image present, sameAs = personal LinkedIn; listed in page-sitemap.xml; linked from /about/; blog post author now points to the same Person (snippet 12).
Profile URLs: personal LinkedIn, company LinkedIn and about.me all return HTTP 200 to a logged-out fetch (LinkedIn often serves 200 to bots, so this is NOT proof the profile exists - owner to confirm in a private window).
Other signals: Avvo shows "licensed in New York 21 yrs, no misconduct"; no Virginia bar status found in sources (do not claim VA admission on any profile until the owner verifies).
Next actions: (1) GSC "Request indexing" for /bhanu-b-ilindra/ (owner login); (2) claim Avvo + fix Justia/about.me address and city (one consistent address: owner to decide Herndon vs Vienna); (3) >=1200px headshot; (4) re-check next week (2026-12-30).

## 2026-12-26
- Bio page not yet known to Google; indexing requested and sitemap resubmitted today. No Knowledge Panel claim can be made until it indexes and shows for the name query. Re-check 12/30.

## Weekly check 2026-12-30 (GSC + WebSearch + direct fetch; NOT a Google SERP - Google blocks automation with a CAPTCHA, not attempted)
| Date | Name indexed | Bio page indexed | BBI association | Profiles consistent | Panel | AI mentions | Notes |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | YES in GSC ("bhanu b ilindra" 3 imp @1.0, 1 click; query rows do not say which page); official page still absent from WebSearch, where about.me, Avvo, Justia, SiliconIndia surface | YES - 28 impressions, 2 clicks, avg position 4.6 in Dec 24-28 (0 on 12/26) | YES on third parties (Justia, SiliconIndia "Founder", about.me, NAICS list) | NO: Justia 1037 Sterling Rd Herndon + Vienna; about.me Vienna; Avvo 12901 Worldgate Dr | not observed (owner to check logged-out) | untested | Page HTTP 200, follow/index, self-canonical, Person schema "Founder and Immigration Attorney", in page-sitemap.xml |
- The "Request indexing" item is done (submitted 12/26) and the page now gets impressions; no need to repeat it.
- Next check 2027-01-06.
