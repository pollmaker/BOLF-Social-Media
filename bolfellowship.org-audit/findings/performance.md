# Performance (CWV): 70/100 (weight 10%)

## What works
- Cloudflare CDN with WP Engine page cache (x-cache HIT); homepage TTFB about 0.2 s
- Lightweight homepage DOM (291 nodes, 61 KB HTML)

## Findings
### [Low] Uncached pages are slow to first byte
**Evidence:** Sampled TTFB median 0.56 s, max 1.49 s. Archive and sermon pages appear to miss the cache.  
**Fix:** Turn on Cloudflare APO (Automatic Platform Optimization) for WordPress, or increase WP Engine cache TTL for sermon pages.  
**Effort:** Medium · **Surface:** Hosting/DNS · **Verify:** Median TTFB < 0.4 s on a re-fetch

### [Low] Render-blocking third-party jQuery and 8 stylesheets
**Evidence:** The homepage loads jquery-3.3.1 from code.jquery.com plus theme scripts and 8 stylesheet links. No lab or field Core Web Vitals were measured in this audit.  
**Fix:** Measure in PageSpeed Insights first. Then self-host or defer jQuery and combine CSS.  
**Effort:** Medium · **Surface:** Codebase/CMS · **Verify:** PSI mobile LCP < 2.5 s
