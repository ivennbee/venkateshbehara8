# Non-indexed pages audit - GSC Page indexing, 2026-12-21 (read-only; nothing changed)
GSC: 44 indexed, 8 not indexed (4 reasons).
| Reason | URL(s) | Verdict | Action |
|---|---|---|---|
| Crawled - currently not indexed (5) | /service-categories/nonimmigrant-visa/feed/, /news-updates/feed/, /author/bilindra/feed/, /ourservices/feed/, /jobs/feed/ | RSS feed URLs. Normal; not meant to rank | None |
| Excluded by noindex (1) | /author/bilindra/ | Author archive, robots "follow, noindex" (Rank Math default). Intentional and good: thin duplicate page | None |
| Page with redirect (1) | /crewmen-d-visa.html | 301 -> /crewmen-d-visa/ (200). Correct redirect from an old .html URL | None |
| Not found 404 (1) | /index.html | 301 -> /index/ -> 404. Redirect chain ends in a 404 (WordPress guesses /index/). Real pages are fine | Add 301 /index.html -> / (Rank Math Redirections). NEEDS APPROVAL |
Conclusion: none of the 8 are real content pages; all 44 pages that matter are indexed. Only fix worth doing: /index.html redirect.
Other checks: robots.txt allows Googlebot and AI crawlers; sitemap_index.xml lists post, page, jobs, services, service-categories sitemaps.

## Fix applied 2026-12-21 (owner-approved): /index.html 404 chain
Cause: pre-existing Rank Math regex rule `^(.*)\.html$` -> `https://www.ilindralawgroup.net/$1/` (17k+ hits, left untouched) sends /index.html to /index/, which was a 404.
Fix: new Rank Math redirection (id 3) source `index` (Exact) -> https://www.ilindralawgroup.net/ , 301, active. (First saved as `index.html`, which never fired because the regex rule matches first; edited to `index`.)
Verified live: /index.html -> /index/ -> / (200); /index/ and /index -> / (200); homepage 200; /crewmen-d-visa.html still -> /crewmen-d-visa/ (200).
Rollback: Rank Math > Redirections > trash the `index` rule.
