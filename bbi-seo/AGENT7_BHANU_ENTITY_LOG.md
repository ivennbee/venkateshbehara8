# Agent 7 - Bhanu Personal Entity & Knowledge Panel Specialist - Log
Started 2026-12-21. Scope: eligibility/entity recognition only. Google alone creates Knowledge Panels; nothing here is a guarantee.
Note: the owner's reference panel screenshots did not reach the session; the model used is a standard person panel (photo, name+descriptor, about, profiles, related items).

## Task queue status
| # | Task | Status |
|---|---|---|
| 1 | Identity audit / verified-facts table | DONE (registry check blocked, see table) |
| 2 | Baseline + gap analysis | DONE (partial: no Google SERP, no GSC name query, no AI assistants) |
| 3a | Attorney page | DONE as DRAFT (post 3128), NOT published |
| 3b | Person schema | DONE on draft (Rank Math Person). ProfilePage not possible in Rank Math free (see below) |
| 3c | Org -> founder/employee link | NOT DONE (founder title unverified on firm site) |
| 3d | Internal links | PENDING publish (a link to a draft = 404) |
| 3f | Image SEO | PARTIAL: authentic photo exists (media 3042, 220x220). Higher-res needed |
| 4 | Third-party drafts | DONE (below) |
| 5 | AEO/GEO | DONE: entity statement on draft; robots OK; llms.txt already exists (Rank Math generated); test script below |
| 6 | Tracker | DONE: KNOWLEDGE_PANEL_TRACKER.md |
| 7 | Logs | DONE |

## 1. Verified-facts table
| Fact | Source | Status |
|---|---|---|
| Name "Bhanu B. Ilindra" ("MR. BHANU B. ILINDRA") | https://www.ilindralawgroup.net/about/ | Verified (firm's own site) |
| Variant "Bhanu Babu Ilindra" | Avvo URL avvo.com/attorneys/20170-va-bhanu-ilindra-1003697.html (name shown by earlier audit) | Third-party; needs owner confirmation of full middle name. Used only as schema alternateName draft; REMOVED from live-bound schema pending confirmation |
| Variant "Bhanu Ilindra" | LinkedIn search result, about.me, Avvo | Verified as used by third parties |
| Attorney at BBI Law Group, P.C., Herndon VA | /about/, contact page | Verified |
| Title "Founder" (founded 2008) | siliconindia.com/bbi-law-group ("Founder"); about.me/bhanu.ilindra ("founded 2008") | Needs owner confirmation; NOT on site/schema |
| Corporate counsel + associate at immigration firms in VA and NJ | /about/ | Verified (firm text) |
| LL.M., University of Iowa | /about/; SiliconIndia; about.me; Avvo (Iowa College of Law) | Verified (4 consistent sources). LL.M. year 2004 only on about.me: needs confirmation, not used |
| Admitted in New York | /about/; Avvo shows NY license 2004; SiliconIndia | Firm-stated + corroborated. NY registry (iapps.courts.state.ny.us) returned HTTP 403 to automated fetch, so NOT registry-verified. Owner/attorney: give registration number or confirm |
| Virginia bar admission | none found | Unknown; do not state. Needs owner confirmation (Virginia State Bar lookup is manual) |
| Active AILA member | /about/; SiliconIndia | Verified (firm text); AILA directory page itself not retrievable |
| Pendekanti Law College, India practice, top 5 percent | about.me only | Needs owner confirmation; not used |
| SiliconIndia "Top 10 Immigration Attorney Firms - 2022" | SiliconIndia (firm-level, third-party) | Not used; verify wording with owner before any mention |
| Practice areas: business, family immigration, immigration litigation | /about/ | Verified |
| Office 12901 Worldgate Dr Ste 540, Herndon VA 20170; phone (703) 677-2491 | site schema / GBP | Verified. Note about.me and a web summary say "Vienna, VA": stale, owner to fix |
| (319) 400-0053 mobile | owner | Private; NOT published |
| Personal LinkedIn owner supplied: linkedin.com/in/bhanu-b-ilindra-5a20618 | read in owner's logged-in Chrome | CONFLICTING: returns "This page doesn't exist" (404), with and without trailing slash. Possible typo in slug or profile URL changed. NOT usable as sameAs |
| LinkedIn candidate found by name search: linkedin.com/in/bhanu-ilindra-6a407aab/ | people search | UNCONFIRMED identity: headline empty, no company/role/education shown, "United States", 77 connections, 76 followers, 2nd-degree. Read-only; not edited. Do not add to sameAs until owner confirms it is his. Likely action: owner opens own profile and sends the exact URL |
| Avvo profile | avvo.com/attorneys/20170-va-bhanu-ilindra-1003697.html (403 to automated fetch now; earlier audit read it) | Unclaimed; not controlled; not in schema |
| about.me/bhanu.ilindra | read | Content consistent with firm site except "Vienna, VA" and unverified extras; control not yet confirmed |

## 2. Baseline (2026-12-21)
- Dedicated attorney page: none existed (404 on /bhanu-ilindra/, /attorney/, /team/). Now a draft (3128).
- Person/ProfilePage schema anywhere on the site: none. /about/ has no JSON-LD at all.
- Photo: authentic headshot already on /about/ (media 3042 "Attorney Bhanu B. Ilindra", 220x220, alt present, filename bbi-attorney-bhanu-ilindra.jpg). Too small for Knowledge Panel use.
- WebSearch (not Google SERP; Google CAPTCHAs automation, not bypassed): for "Bhanu B. Ilindra BBI Law Group founder" results surfaced siliconindia.com/bbi-law-group, about.me/bhanu.ilindra, Avvo profile, village.ai company page. The firm's own /about/ did not appear in those results. Third-party profiles currently drive the name, and they disagree on location (Herndon vs Vienna).
- Not performed: GSC name query check, Google SERP, AI assistants. Manual scripts below.
- Gap vs target panel: photo (low-res), descriptor (no consistent one), about/bio page (draft only), BBI association (weak on-site, no schema), verified profiles for sameAs (none confirmed), publications/videos (Maha TV USA interview exists on YouTube, URL not yet captured), related entities.

## 3. Changes made
All on the live site but invisible to the public (draft).
1. Created WP page "Bhanu B. Ilindra", ID 3128, status DRAFT, slug bhanu-b-ilindra, featured image 3042. Content: only facts from /about/ plus firm address and primary phone. No legal explanations. Rollback: trash page 3128 (Pages > Trash). Never deleted anything else.
2. Rank Math meta on 3128: title "Bhanu B. Ilindra | Attorney at BBI Law Group, P.C. in Herndon, VA"; description (verified-facts only).
3. Rank Math Person schema on 3128 (meta schema-9827): name, alternateName "Bhanu Ilindra", jobTitle Attorney, url, image, worksFor -> #organization, alumniOf University of Iowa, memberOf AILA. Verified in the draft's preview HTML: Person node present, linked to the page's WebPage, 1 H1, title correct. Rollback: Rank Math Schema tab > delete, or trash the page.
   - Incident: my first attempt used a Rank Math "custom JSON-LD" type, which is not supported in the free version; it emitted a malformed node {"@type":"JsonLD"} on the draft only. I overwrote that schema with the Person type (verified: malformed node gone). No public page was affected.
   - ProfilePage: needs Rank Math Pro or a Code Snippets snippet. Deferred (request below).
4. Not touched: /about/, Organization schema, sitemap, sameAs, robots.

## 4. Why not published
Every sentence on the page is copied in substance from the live /about/ page, but New York admission is not registry-verified and the owner has not confirmed the page. Rule: publish only if every fact is verified. To publish: owner/attorney confirms NY admission (registration number or lookup), then set page 3128 to Publish. After publishing the orchestrator/I should: (a) add a link from /about/ "Mr. Bhanu B. Ilindra" section to /bhanu-b-ilindra/ (back up /about/ content first), (b) verify live JSON-LD and canonical, (c) request indexing in GSC, (d) add the page to the sitemap check (Rank Math does automatically).

## 5. Requests / coordination
- To orchestrator (technical): after publish, include /bhanu-b-ilindra/ in the sitemap check; optional ProfilePage markup via Code Snippets (needs activation approval) or upgrade; add Organization->founder only after the owner confirms "Founder" title (the site's /about/ never says founder).
- To content agent: none (no legal text). Photo: the owner must supply a high-res headshot (below).
- To GEO/firm entity: stale "Vienna, VA" addresses (about.me, a web profile), naicslist address, Martindale address; two duplicate LinkedIn company pages.

## 6. Image spec (needed from owner)
Authentic headshot, at least 1200x1200 (square, face centered), JPEG; filename bhanu-b-ilindra-immigration-attorney-herndon-va.jpg. Alt: "Bhanu B. Ilindra, attorney at BBI Law Group, P.C. in Herndon, Virginia". Caption: "Bhanu B. Ilindra, BBI Law Group, P.C." Use the same photo on LinkedIn, Avvo, AILA, about.me for consistency.

## 7. Ready-to-paste third-party drafts (facts verified only; owner edits their own profiles)
Consistent descriptor: "Bhanu B. Ilindra, attorney at BBI Law Group, P.C., Herndon, Virginia".
- LinkedIn personal. Headline: "Attorney at BBI Law Group, P.C. | Immigration law | Herndon, VA". Location: Herndon, Virginia. Current position: Attorney, BBI Law Group, P.C. (select company page 145359014 so the logo links; the owner should also pick the right page among the duplicates). Website: https://www.ilindralawgroup.net/bhanu-b-ilindra/ (after publish; else /about/). About: "Bhanu B. Ilindra is an attorney at BBI Law Group, P.C. in Herndon, Virginia. His experience in immigration law, especially business immigration, includes work as corporate counsel and as an associate at immigration law firms in Virginia and New Jersey. He holds an LL.M. from the University of Iowa, is admitted to practice in New York, and is an active member of AILA." Education: University of Iowa, LL.M. (add year only if confirmed). Same photo as the website. Also confirm the correct profile URL, because the supplied slug 404s.
- Avvo (claim at avvo.com, attorney verifies): name Bhanu B. Ilindra; firm BBI Law Group, P.C.; phone (703) 677-2491; website https://www.ilindralawgroup.net/; address 12901 Worldgate Dr, Suite 540, Herndon, VA 20170; same About paragraph; same photo; do not add claims not above.
- AILA directory: website https://www.ilindralawgroup.net/ (currently bbilawgroup.com), phone (703) 677-2491 (or the number the owner prefers; keep consistent), same firm name.
- Justia: the firm's profile uses "BBI LAW GROUP PC" and phone 703-496-7722 (Sirui Zhang listing). Create/claim a Bhanu profile; firm name "BBI Law Group, P.C.".
- Martindale: verify and correct the address to Worldgate Dr (another address, 505 Huntmar Park Dr, was seen).
- about.me/bhanu.ilindra: change "Vienna, Virginia" to Herndon, Virginia; link the website to https://www.ilindralawgroup.net/ ; remove nothing else without owner review of the unverified extras (founding year, Indian law college).
- Legitimate citation opportunities (no purchased links): AILA chapter/member pages, Virginia and New York bar association profile pages (owner-controlled), local chamber of commerce (Herndon/Dulles), speaker pages for community or university events, interviews (the Maha TV USA YouTube interview: capture URL and link it from the bio page with owner OK), SiliconIndia profile correction, local news/Press mentions pitched honestly.

## 8. AEO/GEO
- Draft contains a concise factual entity statement in its first paragraph: who he is, firm, location.
- robots.txt: Googlebot, Google-Extended, GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Applebot etc. all allowed. llms.txt already exists (generated by Rank Math); its Pages list does not mention the attorney page. It will pick it up after publish; no manual llms.txt published by me.
- Manual AI test script (owner or tester, logged-out, record verbatim answer and cited URLs; repeat monthly):
  1. "Who is Bhanu B. Ilindra?"
  2. "Is Bhanu Ilindra an immigration attorney in Herndon, Virginia?"
  3. "Who founded BBI Law Group, P.C.?" (watch for founder claims; truth must be confirmed by owner)
  4. "What law firm is Bhanu Ilindra associated with?"
  5. "Where did Bhanu B. Ilindra go to law school?"
  6. "BBI Law Group Herndon VA attorneys"
  Run in ChatGPT (search on), Gemini, Perplexity, Claude (web), Google AI Overviews/AI Mode, Bing Copilot. Baseline for these: NOT obtained (no safe automated access).

## 9. Blockers needing owner/attorney action
1. Send correct personal LinkedIn URL (supplied slug 404s) or confirm candidate /in/bhanu-ilindra-6a407aab/ is him.
2. Confirm: NY registration (number or consent to cite), whether to display "Founder", full middle name "Babu", LL.M. year, Virginia admission (if any).
3. Supply a high-res authentic headshot.
4. Claim/complete Avvo; update AILA, Justia, Martindale, about.me, LinkedIn with the drafts above.
5. Approve publishing page 3128 after items 2.

## 10. Next 3 priorities
1. Owner answers (blockers 1, 2) then publish 3128 and link from /about/.
2. Upload high-res headshot and apply drafts to third-party profiles (consistency).
3. Re-check per KNOWLEDGE_PANEL_TRACKER.md weekly; run AI test script.
