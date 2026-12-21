# Pending
DECIDED: primary domain = www.ilindralawgroup.net
BLOCKED (need owner/host):
1. bbilawgroup.com -> 301 path-preserving redirect to www.ilindralawgroup.net (host/DNS level; I won't change hosting). Until then it serves duplicate content.
2. Access: WordPress admin (Application Password), GSC, GA4, prior tickets.
3. DONE: brand = BBI Law Group, P.C. -> sweep site and profiles for "Ilindra" mentions (needs WP access).
READY once WP access exists:
4. DONE (descriptions). DONE: duplicate H1s via snippet. news-updates COVID article: owner chose to KEEP (no action).
5. /news-updates/ vs /newsroom/ overlap review.
6. GSC/GA4 baseline before edits.

## Status update - 2026-12-22 (speed work CLOSED by owner)
Speed work finished: homepage mobile lab perf 66 -> ~72, LCP 11.4 s -> ~5.6 s (still "poor"; remaining cause = theme CSS, deliberately not pursued). Live changes: Breeze lazy-load + native lazy-load + browser cache; ShortPixel (key valid, resize 1600, lossy; ~99 of 100 free credits likely used this month - check before uploading more); 6 service-card + 3 hero images replaced by optimized copies (media 3132-3137, 3139-3141); snippets 8 (hero preload), 10 (unload 8 unused CSS files). Rollbacks logged in PERFORMANCE_BASELINE.md.
Other live items: snippet 9 = Happy Holidays POPUP (homepage, auto-expires after Jan 2, 2027) - remove/deactivate after the holidays.
OPEN, owner-only: (1) larger original headshot (>=1200 px) for Bhanu; (2) confirm personal LinkedIn URL opens logged-out; (3) GSC "Request indexing" for /bhanu-b-ilindra/; (4) attorney-login directory fixes: claim Avvo, update AILA (old domain/phone), Justia, Martindale, about.me; request removal of the 2 duplicate LinkedIn company pages; stale aggregator addresses; (5) 301 bbilawgroup.com -> www.ilindralawgroup.net (host access); (6) PHP 7.4 and WordPress 6.7.12 updates (host/owner, high risk, need backup); (7) optional Cloudflare cache purge not needed any more.
OPEN, can do next (no legal copy): internal links between service pages, blog WebPage schema, local rank tracking from GSC, weekly KNOWLEDGE_PANEL_TRACKER check, GA4 referral-spam review.
