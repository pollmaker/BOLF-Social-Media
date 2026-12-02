# Action Plan: bolfellowship.org

Surfaces: **CMS** = WordPress admin or theme · **DNS** = Cloudflare/WP Engine · **Off-site** = external profiles

## Quick wins (days 1–7)

| # | Task | Priority | Surface | Effort | Unblocks / depends on | Verify | Leading indicator |
|---|---|---|---|---|---|---|---|
| 1 | ✅ **DONE 2 Dec 2026:** `www` error 1014 fixed; it now 301-redirects to the apex and keeps the path. **Follow-up:** the redirect goes to `http://bolfellowship.org/` first, then to https (2 hops). Change the Cloudflare redirect target to `https://bolfellowship.org/${path}` | Low | DNS | Low | — | `curl -sI https://www.bolfellowship.org/` shows `location: https://bolfellowship.org/` | Single-hop redirect |
| 2 | Paste Church JSON-LD site-wide (`fixes/01`) | High | CMS | Low | Unblocks entity and knowledge-panel signals | Rich Results Test / validator.schema.org | GSC Enhancements shows the entity |
| 3 | Homepage: add the intro block and make "Bread of Life Fellowship" the only H1 (`fixes/05` §1) | High | CMS | Low | — | page_checks: words > 150, h1_count = 1 | Impressions for "church Wayne NJ" in GSC |
| 4 | `/contact-us/`: add address, phone and service time as plain text (`fixes/05` §2) | Medium | CMS | Low | — | View source shows the address | — |
| 5 | Unpublish `-copy` pages; 301 old conference pages to the current one | Medium | CMS | Low | — | The page sitemap has no `-copy` URLs | Fewer thin pages indexed |
| 6 | Add the 20 missing meta descriptions and one title suffix (`fixes/04`) | Medium | CMS | Low | — | page_checks shows 0 missing descriptions | CTR in GSC |
| 7 | Add `aria-label` to the icon-only social links | Medium | CMS (theme) | Low | — | links-without-text = 0 | — |
| 8 | Set up **Google Search Console** and **Bing Webmaster Tools**, and submit `wp-sitemap.xml` | High | Off-site | Low | Unblocks real ranking and indexing data | Sitemaps report shows "Success" | Indexed page count |

## Strategic investments (weeks 2–8)

| # | Task | Priority | Surface | Effort | Unblocks / depends on | Verify | Leading indicator |
|---|---|---|---|---|---|---|---|
| 9 | ✅ **DONE 2 Dec 2026 (reported by the church):** Google Business Profile claimed and verified. Keep the name, address and phone identical to the website and schema; add photos and the Sunday 12 PM service over time | — | Off-site | — | Pairs with #2 | GBP shows "Verified" | Map-pack views and calls in GBP Performance |
| 10 | Correct directory listings: reformedreader.org (old Yahoo email), SermonAudio linking to the site; add FaithStreet, 9Marks and Founders listings | Medium | Off-site | Low | Depends on #9 | Listings show the current details | Brand query shows bolfellowship.org in the top 3 |
| 11 | Noindex the scripture taxonomy (562 URLs) and `/topics/uncategorized/`; give series and speaker archives intro text and descriptions | Medium | CMS | Medium | — | Taxonomy URLs drop out of the sitemap | GSC "Crawled – not indexed" falls |
| 12 | Rewrite `/kearny/` for Risen Savior Church and rename the Kearny events | Medium | CMS | Low | TO CONFIRM: does the plant have its own site? | Title and H1 name Risen Savior Church | "church North Arlington NJ" impressions |
| 13 | Sermon JSON-LD template (`fixes/02`) | Medium | CMS (dev) | Medium | Depends on #2 | Rich Results Test on a sermon | — |
| 14 | Expand sermon pages: passage, a 150–300-word summary, and SermonAudio transcripts where available | High | CMS | High | — | Median sermon word count > 300 | Long-tail impressions (passage queries) |
| 15 | Add a visitor FAQ to `/visit/` (children, Spanish, dress, length, parking) | High | CMS | Low | — | FAQ is visible on the page | Clicks to /visit/ |
| 16 | Biblical counseling page, plus a "What is a Reformed Baptist church?" explainer | Medium | CMS | Medium | — | Pages are live and linked from the nav | New-query impressions |
| 17 | Remove `Crawl-delay` and simplify robots.txt (`fixes/03`) | Low | CMS/DNS | Low | TO CONFIRM with WP Engine | robots.txt updated | Bing crawl rate rises |
| 18 | Turn on HSTS and security headers; restrict `/wp-json/wp/v2/users`; consider Cloudflare APO | Low | DNS | Low | — | `curl -sI` shows the headers | Uncached TTFB < 0.4 s |
| 19 | Output image width/height in the theme; measure Core Web Vitals in PageSpeed Insights | Low | CMS (theme) | Low | — | PSI mobile CLS < 0.1, LCP < 2.5 s | — |

## 30-day recheck protocol (target: 1 January 2027)

1. `curl -sI https://www.bolfellowship.org/` returns a **single 301 to `https://`** on the apex. (The 1014 error was fixed on 2 Dec 2026.)
2. Rich Results Test on the homepage detects the **Church** entity with no errors.
3. Re-run `page_checks.py` on the same 66-URL sample (`raw/sample-urls.txt`). Success means 0 missing descriptions, homepage words > 150 and h1_count = 1, and no `-copy` URLs in the sitemap.
4. Re-run the 5 search checks:
   - "Bread of Life Fellowship Wayne NJ": **bolfellowship.org in the top 3**
   - "church Wayne NJ"
   - "reformed baptist church Passaic County NJ"
   - "biblical counseling Wayne NJ church"
   - "Louis Morales sermon Daniel"
5. In GSC (once connected), the homepage is indexed, the sitemap has no errors, and brand-query impressions are trending up.
