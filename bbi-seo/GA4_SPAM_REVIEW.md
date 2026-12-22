# GA4 referral spam review - 2026-12-23 (read-only, no GA settings changed)
Property: BBI LAW GROUP web stream (G-BD6HEJN184). Window: Nov 24 - Dec 21 2026 (28 days). Total 1,252 sessions, 38.8% engagement.

| Source / medium | Sessions | Engaged | Verdict |
|---|---|---|---|
| google / organic | 549 | 254 | real |
| (direct) / (none) | 472 | 156 | mostly real; low engagement (33%) normal for direct |
| ilindralawgroup.smartlawhub.com / referral | 115 | 28 | REAL - it is the firm's own "Immigration Portal" (SmartLawHub client portal, HTTP 200, title "Immigration Portal"). Keep; do NOT exclude. Consider tagging as an internal/client channel. |
| bing / yahoo organic | 35 / 15 | 12 / 9 | real |
| l.wl.co / referral | 32 | 18 | real - WhatsApp link redirector (people opening links shared in WhatsApp) |
| serpcraft.online / referral | 9 | 0 | SPAM - redirects to a paid "5,000 visitors for $39" traffic seller (dipuai.com). 0% engagement. |
| masteradmin.ihire.com / referral | 6 | 0 | Probably legit: iHire job-board admin (the firm has a Careers/jobs section); 0 engaged = recruiters previewing postings. Keep. |
| linkedin / facebook / x / birdeye / homeservicebase / chatgpt / gemini | 1-3 each | mixed | real, tiny |
| (not set) | 4 | 0 | unassigned, ignore |

Spam share: 9 of 1,252 sessions (0.7%). Impact on conclusions: negligible.
AI assistants already send traffic (chatgpt.com 1, gemini 1) - GEO signal worth tracking monthly.
Recommended (needs owner OK - changes GA configuration): GA4 Admin > Data streams > web stream > Configure tag settings > List unwanted referrals > add serpcraft.online. This only affects attribution going forward (those hits stop being credited as referral); it does not delete data. Do NOT add smartlawhub.com or ihire.com.
Not recommended: IP/bot filters, hostname filters (no evidence of ghost hits; not checked at hostname level - optional follow-up).

## DONE 2026-12-23 (owner: "Add it")
Added unwanted referral "referral domain contains serpcraft.online" via GA4 Admin > Data streams > web stream (2132742305) > Configure tag settings > Show more > List unwanted referrals; published as Google tag container Version 2 "Add referral exclusion setting" (1 setting added, 0 tags/triggers changed). VERIFIED: live gtag.js for G-BD6HEJN184 now contains serpcraft\.online and ignore_referrer. Effect: future serpcraft.online visits are no longer credited as referral sessions (they fall into direct); no historical data changed, nothing deleted. Not excluded on purpose: smartlawhub.com (client portal), ihire.com.
ROLLBACK: same screen, delete the condition and Submit (or restore Version 1 in the tag's Versions tab).
Watch: re-check Traffic acquisition in ~2 weeks; serpcraft.online should disappear from referrals.
