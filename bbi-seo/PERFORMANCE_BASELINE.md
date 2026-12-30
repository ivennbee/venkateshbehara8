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

## Core Web Vitals / speed check - 2026-12-22 (read-only; nothing changed)
- GSC Core Web Vitals (real visitors): DESKTOP 27 good URLs, 0 need improvement, 0 poor. MOBILE: not enough Chrome usage data in the last 90 days (low traffic), so no field verdict.
- PageSpeed Insights lab test, homepage, MOBILE (emulated Moto G Power, slow 4G, Lighthouse 13.8): Performance 66, Accessibility 87, Best Practices 96, SEO 92. FCP 2.7 s, LCP 11.4 s (POOR; target <= 2.5 s), TBT 110 ms (good), CLS 0.002 (good), Speed Index 5.3 s.
- PSI findings: render-blocking requests est. 1,530 ms savings; improve image delivery est. 1,945 KiB; reduce unused CSS 143 KiB; font-display 140 ms; legacy JS 15 KiB; image elements lack explicit width/height.
- Homepage image audit (curl): 14 <img>, six service-card JPEGs 252-495 KB each (~2.1 MB total: usa-family-visa 495 KB, fiancee 420, law-enforcement 357, naturalization 293, work-visa 260, education 252), all loading="eager", no srcset, no WebP/AVIF anywhere, no <link rel=preload> for the hero. Attorney photos are lazy-loaded (CSS backgrounds).
- Not tested: desktop lab score, service pages, attorney page (the free PSI API returned HTTP 429; no API key was used).
- Candidate fixes (all need owner approval; production config): (1) Breeze: enable lazy-load for images/iframes and exclude only the true hero; enable minify/combine/defer JS and CSS carefully (test after each); (2) compress/resize the six service-card JPEGs (needs an image tool or a vetted optimizer plugin - do not install unverified plugins) and serve WebP; (3) add explicit width/height; (4) preload the real LCP element once identified (PSI's LCP element detail was not captured).

## Breeze change 1 - 2026-12-22 (owner-approved "Start with Breeze")
Settings > Breeze > Basic: (a) "Lazy Load Images" OFF -> ON (name bz-lazy-load); saved; cache purged. Result: Breeze lazy script loads but only affects post-content images; Elementor service-card images still eager. (b) "Enable native browser lazy load" OFF -> ON (bz-lazy-load-nat); saved. Result: loading="lazy" now on the 4 attorney-photo images (home) and 2 images on service pages; the six homepage service-card JPEGs and logos remain eager (Breeze skips them). Untouched: Cache System ON, Gzip ON, Browser Cache OFF, iframe/video lazy OFF.
Before/after PSI mobile homepage (single lab runs; some run-to-run noise): Performance 66 -> 70; LCP 11.4 s -> 6.3 s; TBT 110 ms -> 20 ms; FCP 2.7 s -> 3.2 s; CLS 0.002 -> 0.002; Speed Index 5.3 s -> 4.0 s. LCP still POOR (target <= 2.5 s).
Rollback: Breeze > Basic > turn off "Lazy Load Images" and "Enable native browser lazy load", Save, Purge All Cache.
Next candidates: Browser Cache ON (static file expiry headers), compress/resize the six service-card JPEGs (biggest lever; needs a vetted tool), CSS/JS defer/minify (test per setting), identify and preload the real LCP element.

## Breeze change 2 - 2026-12-22 (owner-approved "Turn it on")
Breeze > Basic: "Browser Cache" OFF -> ON (browser-cache); saved. Other settings unchanged (Cache System ON, Gzip ON, both lazy-load options ON). Verified: static images/logo return `cache-control: public, max-age=31536000`; HTML pages unchanged (`max-age=0, s-maxage=2592000`); /, /about/, /contact/, /family-sponsored-visas/, /bhanu-b-ilindra/ all HTTP 200. Note: I did not capture the image cache headers BEFORE the change, so the header may partly come from the host/CDN; the benefit is for repeat visitors only, so lab (first-visit) PageSpeed scores are not expected to move. Rollback: Breeze > Basic > turn off Browser Cache, Save, Purge All Cache.

## Deferral attempt - 2026-12-22 (owner: "Try deferral")
- NOT enabled: Breeze "Delay JS Inline Scripts" / "Delay All JavaScript". Reason: they hold back ALL scripts (incl. the GA4 tag G-BD6HEJN184 loaded by Site Kit as gtag.js + inline config) until the visitor interacts, which can lose visits/events; the project rule is not to change analytics tracking without validating the impact. JS is also not the bottleneck: mobile TBT is only 20 ms.
- Real bottleneck: 38 render-blocking <link rel=stylesheet> in the homepage <head> (home 38, about 31, contact 32, service 30, attorney page 26) from theme (bootstrap, animate, meanmenu, etc.), plugins and Elementor, plus ~2.1 MB of eager service-card JPEGs.
- Tried Breeze > File Optimization > "Combine CSS" (group-css) ON, saved, Purge All Cache: NO EFFECT (pages still emit the same 38/31/32/30/26 separate stylesheets; no Breeze-combined file). Reverted to OFF and saved. Before-screenshot of the homepage (hero slider/nav) was taken for comparison; no visual change was introduced.
- Verified after revert (Breeze > Basic): Cache System ON, Gzip ON, Browser Cache ON, Lazy Load Images ON, native lazy load ON, iframe/video lazy OFF. File Optimization: HTML minify ON, CSS minify ON, font-display ON (all pre-existing), Combine CSS OFF, JS minify/combine/delay all OFF.
- Available but not used: Breeze "JS Files With Deferred Loading" and "Move JS Files to Footer" accept specific script URLs (targeted deferral that leaves GA untouched). JS gain would be small because TBT is already good.
- Still the best lever: shrink/convert the six homepage service-card JPEGs (and serve smaller sizes), then identify/preload the true LCP element. Needs a vetted tool or smaller image files from the owner; do not install unverified plugins.

## Image optimization plugin research - 2026-12-22 (read-only; nothing installed)
Site constraints: PHP 7.4.33 (all candidates need PHP >= 7.4: OK), WordPress 6.7.12 (core update to 7.2 is available) [corrected 2026-12-22: earlier notes wrongly said 7.1], Breeze + Object Cache Pro, Cloudflare in front, Elementor + custom bdevs-element widget that prints bare <img src> (no srcset). No image optimizer currently installed (active plugins listed: ACF, Akismet, bdevs-element/toolkit, Breeze, Classic Editor, Code Snippets, CF7, Elementor, ikva-dev, Kirki, Migrate Guru, Object Cache Pro, Permalink Manager, Rank Math, Really Simple SSL, Site Kit, Tawk.to, WP Job Openings).
WordPress.org data (checked 2026-12-22): EWWW Image Optimizer v8.9.4, 1M+ installs, 4.8/5 (1,849), updated 2026-12-04, WP>=6.8, PHP>=7.4 | Smush v4.4.1, 900k+, 4.8/5 (6,054), updated 2026-12-09 | Imagify v2.3.6, 900k+, 4.3/5 (1,661), updated 2026-12-21 | ShortPixel v6.6.3, 300k+, 4.5/5 (838), updated 2026-12-10 | Optimole v4.2.21, 200k+, 4.7/5 (642) | Converter for Media v6.7.5, 500k+, 4.9/5 (1,115) | Performance Lab v4.2.0 (WordPress core team).
Trade-offs (from vendor/review pages; verify current plan limits before installing): EWWW = free local compression, no per-month image quota, images stay on our server; weaker lossy ratios than cloud; WebP conversion availability on free tier is reported inconsistently - verify. ShortPixel = cloud, free ~100 credits/month with free API key, stronger compression, images sent to ShortPixel servers. Imagify = cloud, small free monthly quota. Optimole = rewrites image URLs to their CDN (third party hosts the images). Converter for Media = WebP/AVIF conversion focus.
RECOMMENDATION: EWWW Image Optimizer (local, no quota, no third party, best rating/installs). Only 6 key images matter now, so quota is irrelevant either way; ShortPixel free key is the alternative if stronger compression is wanted.
Caveat: the six homepage service-card JPEGs are full-size "-scaled" files (up to ~2560 px) shown small. Compression alone will not fix oversize dimensions; the plugin's resize-to-max-dimension setting (overwrites the original files in place, so URLs stay the same) is what shrinks them, and it is NOT reversible without a backup. Plan: take a backup of the six originals first (download from our own site, needs owner OK), install/activate plugin (owner OK), optimize ONLY those six (not a library-wide bulk run), verify visually, then re-test PageSpeed.

## EWWW install attempt - 2026-12-22 (owner approved install)
Install via WordPress plugin installer (REST) FAILED with `incompatible_wp_required_version`: EWWW 8.9.4 requires WordPress >= 6.8; the site runs WordPress 6.7.12 (my earlier note "7.1" was wrong; corrected above). NOTHING was installed or changed. Options: (A) update WordPress core 6.7.12 -> newer (high risk on a live site with Elementor + custom theme plugins + PHP 7.4; needs backup/staging, owner decision); (B) install an older EWWW release manually (not recommended: old version, manual zip); (C) choose a plugin that supports WP 6.7: ShortPixel (WP>=5.9), Imagify (WP>=5.3), Smush (WP>=6.4), Optimole (WP>=5.5), Converter for Media (WP>=4.9) - each has the cloud/quota trade-offs noted above; (D) skip plugins: resize/compress the six backed-up images locally and re-upload them (needs owner OK to upload to the Media Library and repoint the homepage widgets).

## ShortPixel install - 2026-12-22 (owner: "Use ShortPixel")
Installed + activated ShortPixel Image Optimizer v6.6.3 from WordPress.org (plugin slug shortpixel-image-optimiser; WP>=5.9, PHP>=7.4, OK on WP 6.7.12 / PHP 7.4.33) via the WordPress plugin installer. Verified after install: /, /about/, /contact/, /family-sponsored-visas/, /bhanu-b-ilindra/, /jobs/ all HTTP 200, 1 H1 each, no PHP errors, no front-end ShortPixel output yet. NOT configured: the plugin shows a "Welcome Onboard" screen asking for a ShortPixel API key (free account; ~100 credits/month). Creating the account and entering the key are left to the owner (account creation + API key entry are not something I do for the user). No images have been sent or optimized yet; ShortPixel does nothing until a key is added.
Rollback: Plugins > deactivate and delete "ShortPixel Image Optimizer" (no settings/data created yet).
Next (after the owner adds the key): configure resize-to-max-width (suggest 1200 px) and lossy/glossy level for NEW uploads, then bulk-optimize ONLY the six backed-up homepage images (originals backed up in backups/images-20261222/), verify visually, re-test PageSpeed.

## ShortPixel configured + first image optimized - 2026-12-22 (owner: "API key added")
- API key validated ("Your API key is valid"). Settings changed (Settings > ShortPixel > Image Optimization): Resize large images OFF->ON, max 1600 x 1600, type "Contain" (was Cover); compression Lossy (default, unchanged); ShortPixel's own originals backup ON (unchanged); WebP/AVIF creation + delivery OFF (unchanged); optimize-on-upload ON (default). Not bulk-run: only chosen images are optimized manually.
- Optimized ONE image as a test: usa-work-visa (attachment 2058) via Media Library "Optimize Now": reduced 85.94% (Lossy), +9 thumbnails. File on origin now 41,086 bytes, 1600 x 1067 (was 265,793 bytes, 2560 x 1707; local backup in backups/images-20261222/).
- FINDING: the public URL still serves the OLD 2560 px file (265,793 bytes) because Cloudflare has it cached (cf-cache-status HIT, age ~135 days, max-age 1 year). A cache-busting query string returns the new file. So visitors will not see the gain until Cloudflare's cache is purged for that URL. I have no Cloudflare access (and do not change hosting/CDN settings).
- The other five service-card images (attachments 2053-2057) are NOT optimized yet.
- Rollback for image 2058: Media Library > usa-work-visa > ShortPixel "Restore original" (or re-upload backup file).

## All six homepage service-card images optimized - 2026-12-22 (owner: "Optimize the five")
ShortPixel Lossy, resize to max 1600 (Contain), triggered ONLY for attachments 2053-2057 (+ 2058 earlier). Origin files (checked with cache-busting query):
usa-family-visa 507,132 -> 84,976 B | fiancee 430,256 -> 64,977 | law-enforcement 365,487 -> 72,246 | naturalization 299,620 -> 56,092 | work-visa 265,793 -> 41,086 | education 258,055 -> 44,711. TOTAL 2,126,343 -> 364,088 B (-83%). All now ~1600x1067. Visual spot-check of the family image: clean. Reports: -81% to -86% each, +9 thumbnails each. Pages /, /family-sponsored-visas/, /bhanu-b-ilindra/ still HTTP 200.
STILL PENDING: Cloudflare edge cache serves the old originals (cf-cache-status HIT) until the owner purges Cloudflare for these six URLs (/wp-content/uploads/2022/10/usa-*-scaled.jpg) - then re-test PageSpeed (expect LCP well below 6.3 s).
Rollback: Media Library > each image > ShortPixel "Restore original", or re-upload from backups/images-20261222/.

## Cloudflare workaround - IN PROGRESS 2026-12-22 (owner: "Use workaround")
Cloudflare dashboard is not signed in on the owner's Chrome (login screen); I do not enter passwords, so no purge was done.
Done: (1) ShortPixel "Optimize media on upload" TEMPORARILY switched OFF (to avoid burning free credits re-optimizing already-optimized files) - MUST BE SWITCHED BACK ON. (2) Uploaded the six optimized files as NEW media items (no existing file touched): 3132 usa-family-visa-1600.jpg (84,976 B), 3133 usa-fiancee-visa-1600 (64,977), 3134 usa-law-enforcement-visas-1600 (72,246), 3135 usa-naturalization-1600 (56,092), 3136 usa-work-visa-1600 (41,086), 3137 usa-education-visa-1600 (44,711); all ~1600 px wide, under /wp-content/uploads/2026/12/.
NOT yet done (blocked by the auto-mode classifier, awaiting explicit owner approval): editing homepage (page 2039) content to swap its 7 <img src> references from /uploads/2022/10/usa-*-scaled.jpg to the new /uploads/2026/12/usa-*-1600.jpg files (family 1, work-visa 2, naturalization 1, education 1, fiancee 1, law-enforcement 1). Rollback = restore the page revision (WordPress Revisions) or reverse the same URL swap.

## Workaround update - 2026-12-22 (owner: "Approve edit")
- DONE: homepage (page 2039) post_content: 7 <img> addresses swapped to /uploads/2026/12/usa-*-1600.jpg (saved, 44+ revisions exist; latest revision id 3138 is the pre/post point - restore via Revisions). Effect: Rank Math primary image of the homepage is now usa-family-visa-1600.jpg, BUT the visible cards did NOT change - the page is Elementor (template elementor_header_footer) and the cards are rendered from each SERVICE POST'S FEATURED IMAGE (post_list widget), not from post_content. So this edit is harmless but not the fix.
- DONE: ShortPixel "Optimize media on upload" restored to ON (verified). Resize 1600/Contain, Lossy, backup ON unchanged.
- REAL SOURCE of the 7 homepage cards (bdevs-services posts, featured image = old attachment): 2308 Family Sponsored (2054), 2309 Employment Based (2058), 2310 Naturalization (2057), 2349 Labor (2058), 2362 Learning (2053), 2373 Life (2055), 2379 Law Enforcement (2056). Another 19 service posts (2435-2558) also use 2058; 2312 Immigrant Visas uses 2051 (not touched).
- PROPOSED (blocked by auto-mode classifier, awaiting approval): set featured image of those 7 posts to the new media: 2308->3132, 2309->3136, 2310->3135, 2349->3136, 2362->3137, 2373->3133, 2379->3134 (via the WordPress set-post-thumbnail admin action). Rollback: set them back to the old IDs listed above.

## Service-card images live + re-test - 2026-12-22 (owner: "Approve change")
- DONE: featured image of 7 service posts switched to the new optimized media (verified by re-reading each post's _thumbnail_id): 2308 Family 2054->3132, 2309 Employment 2058->3136, 2310 Naturalization 2057->3135, 2349 Labor 2058->3136, 2362 Learning 2053->3137, 2373 Life 2055->3133, 2379 Law Enforcement 2056->3134. (Method: core set-post-thumbnail action with json=1 + the post's update nonce; guarded to only change posts still on the expected old ID. Two earlier attempts changed nothing.) Breeze "Purge All Cache" run. Rollback: set each back to the old ID.
- VERIFIED LIVE: homepage references only /uploads/2026/12/usa-*-1600.jpg (no old -scaled refs); /family-sponsored-visas/, /employment-based-visas/, /labor-visas/, /naturalization-immigration/ also use the new files (HTTP 200); 7 cards on the homepage render from 1600x1067 files at 425x210 / 311x210, visually identical and sharp. New files are Cloudflare cf-cache-status MISS (not stale).
- PSI mobile homepage (single run): Performance 70 (unchanged), FCP 2.9 s, LCP 6.2 s (was 6.3), TBT 110 ms, CLS 0.002, SI 4.1 s. "Improve image delivery" estimate fell from 1,945 KiB to 204 KiB. Total page weight 3,602 KiB per PSI.
- LCP ELEMENT IDENTIFIED: the hero slider's first slide background `div.slide-bg` (data-background=/uploads/2022/10/bbi-law-immigration-liberty-scaled.jpg, 237 KB) - the image is applied by JavaScript from a data attribute, so the browser discovers it late; plus render-blocking CSS (PSI est. 1,700 ms) and 38 stylesheets. Hero slide images: slider1-scaled 349 KB, slider2-scaled 244 KB, bbi-law-immigration-liberty-scaled 237 KB.
- NEXT LEVERS: (1) preload / earlier discovery of the first hero image (needs a small code snippet or Elementor setting); (2) optimize the 3 hero images (same Cloudflare stale-cache issue => new upload + repoint in the Elementor slider widget); (3) reduce render-blocking/unused CSS (143 KiB unused; 38 stylesheets) - risky.

## Hero slider images - 2026-12-22 (owner: "Do hero images")
- Made locally (macOS sips, NO ShortPixel credits): resized to 1600 px wide, JPEG quality 50 (hero sits under a dark overlay; visual check OK). Sizes: slider1 349->157 KB, slider2 244->126 KB, bbi-law-immigration-liberty 237->97 KB (total ~830 -> ~380 KB). Originals backed up locally (backups/hero-20261222/, MANIFEST.md).
- Uploaded as NEW media (no existing file touched): 3139 slider1-1600.jpg, 3140 slider2-1600.jpg, 3141 bbi-law-immigration-liberty-1600.jpg (all 1600x1067, /uploads/2026/12/). ShortPixel optimize-on-upload is ON so it may also process these (small credit use).
- Edited homepage (page 2039) Elementor data `_elementor_data` (exact string match, 4 expected/4 found, saved 200): slider slide images [url + attachment id]: 2022/10/slider1-scaled.jpg id 2050 -> 2026/12/slider1-1600.jpg id 3139; slider2-scaled id 2051 -> slider2-1600 id 3140; bbi-law-immigration-liberty-scaled id 2042 -> bbi-law-immigration-liberty-1600 id 3141; plus the CSS url(...) of the same liberty image in the page's html widget. Length 68,124 -> 68,116. No WP/Elementor revision of this meta exists; ROLLBACK = reverse the same four replacements (new->old values above).
- Verified live (after Breeze Purge All): homepage references only the 3 new hero files; /about/, /contact/, /family-sponsored-visas/ HTTP 200; 1 H1; slider renders with headline, button and background identical in look (checked after animation).
- PSI mobile homepage: Performance 71 (was 70), FCP 3.0 s, LCP 5.7 s (was 6.2 s), TBT 110 ms, CLS 0.002, SI 4.2 s.
- Cumulative since baseline (mobile lab, homepage): LCP 11.4 s -> 5.7 s, perf 66 -> 71. Still POOR on LCP (target <= 2.5 s). Remaining causes: first hero image is applied by JS (late discovery) + ~1.7 s render-blocking CSS from 38 stylesheets + 143 KiB unused CSS.
- NEXT: preload the first hero image (small code snippet, owner approval needed) and/or reduce render-blocking CSS (risky).

## Hero preload snippet - 2026-12-22 (owner: "Add preload snippet")
- Created + activated Code Snippets snippet id 8 "BBI - preload first hero image (homepage)", PHP, run everywhere, priority 1 on wp_head: on is_front_page() only, prints `<link rel="preload" as="image" href=".../uploads/2026/12/bbi-law-immigration-liberty-1600.jpg" fetchpriority="high">`. (First attempt aborted at the "no title" prompt; title then typed and saved.)
- Verified live: tag present exactly once on the homepage, 0 on /about/, /family-sponsored-visas/, /bhanu-b-ilindra/, /jobs/; all HTTP 200, 1 H1, no PHP errors, JSON-LD counts unchanged.
- RESULT (PSI mobile homepage, single run, noisy +/-0.5 s): Performance 71 (same), FCP 3.2 s, LCP 5.9 s (was 5.7 s), TBT 20 ms, CLS 0.002, SI 3.9 s. NO measurable LCP gain: the hero image is no longer the bottleneck; LCP is bounded by the render-blocking CSS (38 stylesheets, ~1.7 s) and late JS initialisation of the slider.
- Rollback / removal: Snippets > deactivate or trash snippet 8 (harmless to leave on; it just adds one hint tag).
- Remaining lever with real upside: reduce render-blocking CSS (143 KiB unused; 38 files). Risky (Breeze Combine CSS had no effect earlier; per-plugin dequeuing or critical-CSS tooling would be needed).

## Remove unused CSS - PREPARED, NOT ACTIVATED (2026-12-22, owner: "Try removing CSS"; activation blocked by auto-mode classifier - production deploy)
Homepage markup audit (class usage in the rendered body) found zero use of: awsm-jobs-general-css (37 KB) + awsm-jobs-style-css (18 KB) [WP Job Openings plugin], venobox (18 KB), magnific-popup (6 KB), nice-select (3 KB), slick (1 KB), owl-carousel (2 KB), flaticon (2 KB) = ~87 KB, 8 of the 38 homepage stylesheets. Deliberately KEPT: meanmenu (mobile menu is JS-built), swiper, animate.css (13 animation classes used), Font Awesome (72 uses), all Elementor files, Roboto Slab font file (unverified), bootstrap/visapass core.
Prepared snippet (typed into Code Snippets > Add New, NOT saved/activated), title "BBI - unload unused plugin/theme CSS on homepage", PHP, run everywhere:
add_action('wp_enqueue_scripts', function () { if (!is_front_page()) { return; } $unused = array('awsm-jobs-general','awsm-jobs-style','venobox','magnific-popup','nice-select','slick','owl-carousel','flaticon'); foreach ($unused as $handle) { wp_dequeue_style($handle); } }, 9999);
Plan after approval: activate, purge Breeze, confirm 30 stylesheets on / (38 before) and other pages untouched, compare the homepage against the earlier before screenshot, re-run PSI. Rollback: deactivate the snippet.

## Unused-CSS unload ACTIVATED - 2026-12-22 (owner: "Approve CSS snippet")
- Snippet 10 "BBI - unload unused plugin/theme CSS on homepage" (PHP, wp_enqueue_scripts prio 9999, is_front_page only) wp_dequeue_style on: awsm-jobs-general, awsm-jobs-style, venobox, magnific-popup, nice-select, slick, owl-carousel, flaticon. Created + activated, Breeze Purge All run.
- VERIFIED: homepage stylesheets 38 -> 30 (none of the 8 handles present); /about/ 31, /family-sponsored-visas/ 30, /jobs/ 26, /contact/ 32, /careers/ 30, /bhanu-b-ilindra/ 26 - all still carry the 8 handles (unchanged), all HTTP 200, 1 H1 each. Visual check of homepage (hero, attorney cards, service cards, nonimmigrant section): layout intact; faded parts were scroll-reveal animations mid-fade.
- PSI mobile homepage (note: includes the new holiday popup, added after the previous 71): run 1 perf 57 / TBT 510 ms (noise spike); run 2 perf 72, FCP 2.7 s, LCP 5.6 s, TBT 80 ms, CLS 0.002, SI 4.9 s. Net vs 71/5.9 s: LCP -0.3 s, perf +1. PSI run-to-run variance is large (TBT 20-510 ms observed).
- Cumulative since baseline (homepage mobile lab): perf 66 -> ~72, LCP 11.4 s -> ~5.6 s. Still rated poor on LCP (<= 2.5 s target): remaining ~1.5 s render-blocking CSS (30 stylesheets incl. bootstrap 201 KB, visapass-core 171 KB, Font Awesome 169 KB) is theme-level; further cuts need a critical-CSS approach (risky, not attempted).
- Rollback: deactivate snippet 10.
