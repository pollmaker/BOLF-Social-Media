# On-Page SEO: 60/100 (weight 20%)

## What works
- Every sampled page has a unique title (0 duplicate titles)
- Homepage title and description are well formed (43 and 155 characters)
- Language (en-US), viewport, charset and Open Graph tags present

## Findings
### [Medium] 30% of sampled pages have no meta description
**Evidence:** 20 of 66 sampled pages have no meta description, including all sampled series, scripture, speaker and topic archives and several event and course pages.  
**Fix:** Add descriptions through the SEO plugin. Set a template for taxonomy archives (fixes/04-titles-and-descriptions.csv).  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Re-run page_checks: missing-meta-description = 0 on the sample

### [Low] Multiple H1s on archives, posts and the homepage
**Evidence:** 28 of 66 pages have more than one H1. Archives have 8-12 (one per sermon card) and the homepage has 3.  
**Fix:** Change the theme's card titles from H1 to H2 or H3, keeping one H1 per page.  
**Effort:** Medium · **Surface:** Codebase/CMS · **Verify:** h1_count == 1 on the homepage and archives

### [Low] Inconsistent title suffix and a few overlong titles
**Evidence:** Titles end with either '| Bread of Life Fellowship Church' or '| BOLFC'. Three titles exceed 60 characters (max 82).  
**Fix:** Pick one suffix site-wide ('| Bread of Life Fellowship') in the SEO plugin. Shorten long sermon titles.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Title length <= 60 across the sample

### [Medium] Icon-only social links lack accessible names
**Evidence:** All 66 pages have 10 links with no text or label (Facebook, YouTube, SermonAudio and Twitter icons in the header and footer).  
**Fix:** Add aria-label (e.g. 'Bread of Life Fellowship on YouTube') to icon links.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** links-without-text = 0
