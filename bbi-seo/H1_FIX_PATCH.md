# Duplicate H1 fix – prepared, NOT applied (blocked)
Diagnosis (2026-12-21, live HTML):
| URL | H1 #1 (theme banner) | H1 #2 |
|---|---|---|
| /service-categories/immigrant-visa/ | `<h1 class="pb-100">Services Category: …` | `<h1 class="page-title">` same text (archive template) |
| /service-categories/nonimmigrant-visa/ | same pattern | same pattern |
| /ourservices/ | `<h1 class="pb-100">Archives: Services` | `<h1 class="page-title">` same |
| /newsroom/ | `<h1 class="pb-100">Newsroom` | `<h1 class="page-title screen-reader-text">Newsroom` |
| /news-updates/ | `<h1 class="pb-100">News Updates` | `<h1 class="page-title js-page-title" style=…>USCIS Extends COVID-19-related Flexibilities` (an old article body pasted/embedded in page content; also outdated) |
Cause: Visapass theme (active, no child theme) prints the banner H1 and then the archive/page template prints a second `h1.page-title`.
Fix: change the template's second `<h1 class="page-title">` to `<h2>` (or remove it), done in a CHILD theme so a theme update does not overwrite it. Banner H1 stays as the single H1.
Blockers:
1. Theme File Editor is disabled on the site (DISALLOW_FILE_EDIT) - a security control I will not bypass.
2. No child theme exists; Visapass has an update pending that would overwrite direct edits.
3. Installing a snippet/child-theme plugin counts as installing a plugin; not done without approval.
Options for the owner: (a) developer creates a Visapass child theme overriding archive.php/page title partial; (b) approve a vetted code-snippets plugin and I add a filter; (c) FTP/host access.
news-updates: remove the stray embedded article H1 from the page content in Elementor (content edit; can do next, after owner confirms the article is not wanted there).

## Prepared snippet (Code Snippets plugin, PHP, run everywhere)
```php
add_action('template_redirect', function () {
  if (is_admin() || is_feed() || is_embed() || wp_doing_ajax() || (defined('REST_REQUEST') && REST_REQUEST)) { return; }
  ob_start(function ($html) {
    if (strpos($html, '<h1 class="pb-100"') === false) { return $html; }
    $out = preg_replace('#<h1(\s[^>]*\bclass="[^"]*\bpage-title\b[^"]*"[^>]*)>(.*?)</h1>#is', '<h2$1>$2</h2>', $html);
    return $out === null ? $html : $out;
  });
});
```
Status: ACTIVE since 2026-12-21 (snippet id 5). Verified 1 H1 on all 5 URLs.

## Update 2026-12-22 - job page H1 (owner-approved "Fix job page H1")
Single job pages (CPT awsm_job_openings) had 2 H1s: theme banner `<h1 class="pb-100">` + plugin `<h1 class="entry-title awsm-jobs-single-title">`. Snippet 5 extended: on is_singular('awsm_job_openings') the FIRST `<h1 class="pb-100">` becomes `<h2 class="pb-100">`; the plugin's job title stays the single H1. All other pages still use the original rule (demote h1.page-title). Previous code (rollback) was the original single-line snippet: `template_redirect` + ob_start + if '<h1 class="pb-100"' present, preg_replace '#<h1(\s[^>]*\bclass="[^"]*\bpage-title\b[^"]*"[^>]*)>(.*?)</h1>#is' -> '<h2$1>$2</h2>'.
Verified live: job page = 1 H1 ("Market Research Analyst (Multiple Positions)"), JobPosting schema untouched; /jobs/, /ourservices/, /newsroom/, /news-updates/, both category pages, home, about, contact, careers, a service page and the attorney page all still exactly 1 H1.
