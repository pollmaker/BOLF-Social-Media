# Technical SEO: 70/100 (weight 22%)

## What works
- www now 301-redirects to the apex with the path kept (fixed 2 Dec 2026)
- HTTPS apex responds 200 via Cloudflare + WP Engine
- XML sitemap index declared in robots.txt (9 child sitemaps, 3,007 URLs)
- All 66 sampled pages return 200 with self-referencing canonicals
- No noindex on any sampled page; real 404 returned for missing URLs
- Trailing-slash variants 301 to canonical

## Findings
### [Low] RESOLVED 2 Dec 2026: www.bolfellowship.org error 1014 fixed (redirect takes 2 hops)
**Evidence:** Originally https://www.bolfellowship.org/ returned Cloudflare error 1014 (CNAME Cross-User Banned). Fixed the same day: www now returns a 301 and keeps the path. Remaining: the redirect goes to http://bolfellowship.org/ first, then to https (2 hops).  
**Fix:** In the Cloudflare redirect rule, change the target to https://bolfellowship.org/${path} so www reaches the final URL in one hop.  
**Effort:** Low · **Surface:** Hosting/DNS · **Verify:** curl -sI https://www.bolfellowship.org/ shows location: https://bolfellowship.org/

### [Medium] Index bloat from thin taxonomy archives
**Evidence:** The sitemap lists 562 scripture, 137 series, 69 speaker and 14 category archive URLs (782 of 3,007). Sampled archives have no meta description, 93-186 words, and 8-12 H1s each (e.g. /scripture/genesis/1/, /topics/uncategorized/).  
**Fix:** Remove the scripture taxonomy from the sitemap and set it to noindex,follow (keep series and speakers, but give them intro text and descriptions). Delete or noindex /topics/uncategorized/.  
**Effort:** Medium · **Surface:** Codebase/CMS · **Verify:** After 4-8 weeks, GSC Pages report shows fewer 'Crawled - currently not indexed' URLs

### [Medium] Leftover duplicate and legacy pages are indexable
**Evidence:** These pages are in the page sitemap: /mens-conference-copy/, /mens-conference-2023-copy/, /constitution-copy-copy-copy/ (old constitution, 9,615 words), /2024-service-ministries/ (5 words), /mens-conference-2023/ (4 words), /mens-conference-2024/ (6 words).  
**Fix:** Unpublish the '-copy' pages. 301 old conference pages to the current one, or set them to noindex. Keep one constitution URL with a clean slug like /constitution/.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Page sitemap no longer lists '-copy' URLs

### [Low] Crawl-delay: 10 throttles Bing
**Evidence:** robots.txt sets Crawl-delay: 10. Google ignores it, but Bing (which feeds Copilot and ChatGPT search) honours it, which caps a full refresh of the 3,007 sitemap URLs at about 8 hours.  
**Fix:** Remove Crawl-delay, or lower it to 1-2 if the host requires one. Collapse the dozens of redundant action~ Disallow lines into the wildcard rules.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Bing Webmaster Tools crawl stats increase

### [Low] No security headers on HTML responses
**Evidence:** The homepage response has no Strict-Transport-Security, Content-Security-Policy, X-Content-Type-Options or Referrer-Policy header.  
**Fix:** Enable HSTS (Cloudflare SSL/TLS > Edge Certificates) and add basic headers through Cloudflare Transform Rules.  
**Effort:** Low · **Surface:** Hosting/DNS · **Verify:** curl -sI https://bolfellowship.org/ shows strict-transport-security

### [Low] WordPress user list is public via the REST API
**Evidence:** /wp-json/wp/v2/users returns account names and slugs (e.g. 'BOL Secretary'). This isn't an SEO factor, but it helps brute-force login attempts.  
**Fix:** Restrict the users endpoint with a security plugin or a WP Engine setting.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** The endpoint returns 401/403
