# Service Page Audit – 2026-12-21 (37 URLs, data in cache/audit.json)
## Findings
1. Heading structure: service pages have no content H2/H3 (only template widgets like "Talk to an immigration attorney"). Pages are text walls: family-sponsored (1,084 words), employment-based (939) and H1B (1,366) have 0-1 content H2.
2. Titles: all unique; too long (>60): /about/ 63, /contact/ 62, /life-spouse-children-v-visa/ 64, /news-updates/ 67. Too short: category pages 30-33, /careers/ 23. Descriptions 115-149 (fine), /newsroom/ 53 (short).
3. Schema: Only homepage has LegalService/Organization/Person/FAQPage. Service pages have none (no Service, no FAQPage). No Attorney/Person schema on /about/.
4. Internal links: ~68 identical links/page from mega-menu/footer; almost no contextual links between related pages (e.g. family -> naturalization, H-1B -> employment green card).
5. Authority: 0 USCIS references on family-sponsored page; statistics (e.g. 480,000 family cap, 226,000 floor) are stated without a cited source -> must be verified against current INA/USCIS/State Dept before keeping or updating.
6. Local: "Virginia/VA" mentioned ~1x on service pages; Herndon only in titles. No Fairfax/Loudoun/Northern Virginia context.
7. Coverage gaps vs target clusters: NO pages for deportation/removal defense, asylum, immigration appeals, adjustment of status/green card process, consultation page. (Confirm these are verified BBI practice areas before creating.)
8. Impression-heavy niche pages (law-enforcement, D, C, G, A visas) vs commercial pages with little visibility.
9. Conversion: CTA block present (10-minute phone consult with Attorney Bhanu B. Ilindra, phone number). Good; keep.
10. Images: alt text present except 1 each on /news-updates/ and /newsroom/.
## Prioritized queue (impact / risk)
A. Titles: DONE (6 URLs).
B. Add real H2s + short FAQ to the 4 commercial pages: family-sponsored, employment-based, naturalization, immigrant-visas (needs legal fact verification vs USCIS) – READY after verification.
C. Add contextual internal links among commercial pages (low risk) – READY.
D. FAQPage + Service schema on those pages only where visible FAQ content exists – after B.
E. Person/Attorney schema + bio improvements on /about/ – needs owner-confirmed credentials.
F. New pages (removal defense, asylum, appeals) – needs owner confirmation these are practice areas.

# Title changes applied 2026-12-21 (Rank Math rank_math_title via updateMeta; verified live)
| URL | Old title | New title | New len |
|---|---|---|---|
| /about/ (post 506) | About Us \| Immigration Attorneys in Herndon, VA \| BBI Law Group | About BBI Law Group \| Herndon, VA Immigration Attorneys | 55 |
| /contact/ (1385) | Contact Us \| Immigration Lawyer in Herndon, VA \| BBI Law Group | Contact BBI Law Group \| Immigration Lawyer in Herndon, VA | 57 |
| /careers/ (2796) | Careers \| BBI Law Group | Careers at BBI Law Group, P.C. \| Herndon, VA | 44 |
| /life-spouse-children-v-visa/ (2558) | V Visa: Spouses & Children of Green Card Holders \| BBI Law Group | V Visa for Family of Green Card Holders \| BBI Law Group | 55 |
| /service-categories/immigrant-visa/ (term 37) | Immigrant Visa \| BBI Law Group | Immigrant Visa Services \| BBI Law Group | 39 |
| /service-categories/nonimmigrant-visa/ (term 38) | Nonimmigrant Visa \| BBI Law Group | Temporary U.S. Visa Services \| BBI Law Group | 44 |
Rollback: re-set rank_math_title to the old value (Rank Math snippet editor) .
Not changed: /news-updates/ - it is a post titled "USCIS Extends COVID-19 Flexibilities (January 2023) | BBI Law Group" (67 chars); owner chose to keep the article, so left as is. /newsroom/ title 42 chars OK.
Note: the V-visa new title is shorter but less specific than the old one ("Spouses & Children" removed); revisit if CTR data says so.

## 2026-12-21 Service page title typography fix (owner-approved; spelling/case/punctuation only, no wording or legal changes)
Changed via WP quick edit (post_title only; slugs, status, categories, SEO titles/descriptions unchanged). Old -> new:
| ID | Old | New |
|---|---|---|
| 2435 | A VISA (FOREIGN GOVERNMENT OFFICALS) | A Visa (Foreign Government Officials) |
| 2442 | B VISA (VISITOR VISAS FOR BUSSINESS & PLEASURE) | B Visa (Visitor Visas for Business & Pleasure) |
| 2455 | C VISA ALIEN IN TRANSIT | C Visa: Alien in Transit |
| 2460 | D VISA CREWMEN | D Visa: Crewmen |
| 2466 | E VISA TRADERS INVESTORS | E Visa: Traders and Investors |
| 2473 | G VISA | G Visa |
| 2480 | H VISA TEMPORARY ALIEN WORKERS | H Visa: Temporary Alien Workers |
| 2487 | I VISA FOREIGN MEDIA REPRESENTATIVE | I Visa: Foreign Media Representative |
| 2494 | L VISA INTRA COMPANY WORKERS | L Visa: Intra-Company Workers |
| 2500 | O VISA | O Visa |
| 2506 | P VISA | P Visa |
| 2513 | Q VISA INTERNATIONAL CULTURAL EXCHANGE VISA | Q Visa: International Cultural Exchange |
| 2520 | R VISA RELIGIOUS WORKER | R Visa: Religious Worker |
| 2527 | TN VISA – MEXICAN AND CANADIAN NAFTA PROFESSIONAL WORKER | TN Visa – Mexican and Canadian NAFTA Professional Worker |
| 2532 | F VISA (STUDENTS ACADEMIC) | F Visa (Academic Students) |
| 2537 | M VISA (STUDENTS VOCATIONAL & LANGUAGE) | M Visa (Vocational & Language Students) |
| 2544 | J VISA (EXCHANGE VISITORS) | J Visa (Exchange Visitors) |
| 2551 | K VISA (FIANCEE OF US CITIZEN AND SPOUSE OF US CITIZEN OUTSIDE THE UNITED STATES) | K Visa (Fiancée of U.S. Citizen and Spouse of U.S. Citizen Outside the United States) |
| 2558 | V VISA (SECOND PREFERENCE BENEFICIARIES) | V Visa (Second Preference Beneficiaries) |
Verified live: all 19 URLs 200, H1 and Service schema name show new title. First 8 titles (family, employment, naturalization, immigrant, labor, learning, life, law enforcement, nonimmigrant) already fine, untouched.
Not changed (needs owner/attorney review): the TN page still says "NAFTA" and H visa wording ("Temporary Alien Workers") is legacy terminology; these are content/legal wording, outside SEO-only scope.
