# Action Plan: bolfellowship.org (revised 3 Dec 2026 with Google Analytics data)

This version uses the GA4 data in `ANALYTICS-INSIGHTS.md`. The big change: **about 80% of recorded traffic is bots**, the real audience is roughly 250–300 people a week, and real visitors read the homepage, the "who we are" pages and the sermon devotionals, not the sermon pages.

Surfaces: **CMS** = WordPress admin or theme · **DNS** = Cloudflare/WP Engine · **GA** = Google Analytics · **Off-site** = external profiles

## Done

| Task | Date |
|---|---|
| Canonical tags added to the homepage, Sermons and Posts pages by Sola Sites (verified: each page has one correct self-canonical) | 4 Dec 2026 |
| `www` error 1014 fixed. Follow-up: point the redirect straight at `https://bolfellowship.org/${path}` (it currently goes via `http://`, 2 hops) | 2 Dec 2026 |
| Google Business Profile claimed and verified (reported by the church). Keep name, address and phone identical to the website | 2 Dec 2026 |

## A. Measure first (days 1–7)
Without this, none of the SEO changes below can be measured.

| # | Task | Priority | Surface | Effort | Verify | Leading indicator |
|---|---|---|---|---|---|---|
| A1 | **Block or challenge the bot traffic.** In Cloudflare → Security → WAF, add a custom rule: *Country is Singapore or China* → **Managed Challenge**. Also turn on **Bot Fight Mode** (Security → Bots) | High | DNS | Low | GA4 Realtime / Country shows SG and CN near zero within a week | Weekly users settle at the real level (about 250–300) |
| A2 | **Make GA4 show humans only.** Save a comparison or segment that excludes Singapore, China and screen size 1280×1200; use it for every report going forward | High | GA | Low | The comparison's numbers match the September–November baseline | — |
| A3 | **Mark key events** in GA4 (Admin → Events → mark as key event): `form_submit` (registrations), `contact_link_click`, plus new click events for the **Visit page "plan your visit"/directions** link and the **Give** button | High | GA | Low | Key events report is no longer empty | Key events per week |
| A4 | ✅ **Search Console is already connected via Site Kit** (8,700 impressions in the last 28 days). Remaining: (a) confirm the church's Google account is an **Owner** in Search Console and add a second owner; (b) **Sitemaps → submit `wp-sitemap.xml`**; (c) link it to GA4 (Admin → Product links); (d) set up **Bing Webmaster Tools** (it can import from Search Console in one click) | Medium | Off-site | Low | Sitemap status "Success" | — |
| A5 | **Fix mobile speed: Largest Contentful Paint is 8.0 s on mobile (Poor; desktop 0.8 s).** For Sola Sites, likely causes seen in the homepage code: (1) the homepage hero image has an **empty `srcset`**, so phones download the full 1024 px image. Serve a mobile-sized version and add `fetchpriority="high"`; (2) theme CSS is loaded with **`?t=<timestamp>`**, which changes every time the page cache refreshes, so browsers can't cache it. Use a fixed version number; (3) **9 render-blocking stylesheets**, including two Google Fonts calls and the All-in-One Event Calendar CSS on every page; (4) jQuery loaded from a third-party CDN | **High** | CMS (Sola Sites) | Medium | PageSpeed Insights mobile LCP < 2.5 s | Site Kit Speed card turns "Good" |

## B. Quick wins on the pages real visitors use (week 1–2)

| # | Task | Priority | Surface | Effort | Evidence from GA4 | Verify |
|---|---|---|---|---|---|---|
| B1 | **Homepage intro block** and a single H1 (`fixes/05` §1) | High | CMS | Low | The homepage is the #1 landing page for real visitors (3,707 sessions, 27 s) | page_checks: words > 150, h1_count = 1 |
| B2 | **Church JSON-LD: not supported by Sola Sites (4 Dec 2026).** Lower priority now that the Google Business Profile is verified; it provides the same name, address and phone signal. Only option left: ask whether a **Custom HTML block** on the homepage may contain the `fixes/01` code (Google reads it anywhere on the page) | Low | CMS (Sola Sites) | Low | Brand searches show SermonAudio, not the site | Rich Results Test detects Church |
| B3 | **"Join us Sunday" box** at the end of Who We Are, Leadership, Statement of Faith, The Gospel and every devotional post: time, address and a link to /visit/ | High | CMS | Low | These are the most-read human pages (40–60 s; posts 100–167 s) but have no clear next step | Clicks to /visit/ (key event from A3) |
| B4 | **One title suffix** site-wide ("\| Bread of Life Fellowship"), plus the missing meta descriptions (`fixes/04`) | Medium | CMS | Low | Three suffixes are in use and split the GA reports | No "BOLFC" or "BOL Fellowship" suffix left |
| B5 | **Fix broken and legacy URLs with 301 redirects** (don't delete pages in use): `/constitution-copy-copy/` → new `/constitution/`; `/mens-conference-copy-2-copy/` → `/mens-conference-2026/`; `/sermons/christ-died-2` (404, 52 landings) → the right sermon. Remove only `/mens-conference-copy/` and `/mens-conference-2023-copy/` | Medium | CMS | Low | Constitution 154 views; live 2026 conference page | Old URLs return 301 |

## C. Grow search traffic (weeks 2–8)

| # | Task | Priority | Surface | Effort | Evidence from GA4 | Verify / indicator |
|---|---|---|---|---|---|---|
| C0 | **Fix brand click-through: only 4% of people searching "bread of life fellowship" click the site** (3 of 76). Combine B1 (homepage), B2 (Church schema) and the verified Business Profile; also change the homepage title to include "Wayne NJ" and "Reformed Baptist" (`fixes/04`) so searchers can tell this is the right Bread of Life | High | CMS + Off-site | Low | Brand CTR in Search Console > 25% |
| C1 | **Make devotional posts the SEO engine.** Search Console confirms it: "did Caiaphas receive a prophecy" queries brought **211 impressions**, the site's largest source. Write titles as the question people ask and answer it in the first paragraph. For each new weekly post: a passage-first title (e.g. "Daniel 6: Prayer, Planning and Executions"), a 150-character description, a link to the sermon audio, and the Sunday box (B3). Update the 10 most-read existing posts the same way | High | CMS | Low per post | Posts are read 1–3 minutes, the only deep-reading content on the site | Organic sessions to /posts/ in Search Console |
| C2 | **Noindex the scripture, series and speaker archives and `/topics/uncategorized/`**, and remove them from the sitemap (SEO plugin taxonomy settings) | High | CMS | Low | About 7,400 views at 0–1.6 s: bot fodder, no human reading | Taxonomy URLs drop out of the sitemap |
| C3 | **Visitor FAQ on /visit/**: children, Spanish, dress, service length, parking, GPS address | High | CMS | Low | /visit/ 331 views, 22 s. People check it before coming | Visit-click key event |
| C4 | **Sermon pages: schema and a short summary only** (`fixes/02`). *Not* full transcripts | Medium | CMS (dev) | Medium | Sermon pages average 1.5 s; listening happens on SermonAudio and YouTube | Rich Results Test on a sermon |
| C5 | **Point YouTube and SermonAudio listeners to the site.** Add "bolfellowship.org/visit" to every YouTube description and the SermonAudio profile | Medium | Off-site | Low | Organic video sends 46 sessions; referrals 521 | Referral sessions from youtube.com and sermonaudio.com |
| C6 | Correct directory listings (reformedreader.org's old Yahoo email); add FaithStreet, 9Marks and Founders listings | Medium | Off-site | Low | Organic search is the main human channel to grow | Brand query shows bolfellowship.org in the top 3 |
| C7 | Rewrite `/kearny/` for Risen Savior Church | Medium | CMS | Low | 108 views, 21 s. People look for it | "church North Arlington NJ" impressions |
| C8 | Biblical counseling page plus a "What is a Reformed Baptist church?" explainer | Low | CMS | Medium | No data yet; reconsider after Search Console shows queries | New-query impressions |

## D. Housekeeping (backlog)

| # | Task | Notes |
|---|---|---|
| D1 | Remove `Crawl-delay` and simplify robots.txt (`fixes/03`) | After the bot block (A1) is on, ask WP Engine first |
| D2 | HSTS and security headers; restrict `/wp-json/wp/v2/users`; consider Cloudflare APO | |
| D3 | Image width/height in the theme | Mobile speed moved up to A5 |
| D6 | Christmas service page (time, place, carols/hymn sing) published by early December each year | "christmas eve church services" already brings searchers |
| D4 | `aria-label` on icon-only social links | |
| D5 | Contact page plain-text address (`fixes/05` §2) | Only 2 views all year, so low priority |

## 30-day recheck (target: 3 January 2027)

1. **GA4 (human-only comparison from A2):** weekly users from Singapore and China near zero; key events recorded each week (registrations, Visit clicks).
2. **Search Console (via Site Kit):** sitemap "Success"; brand query "bread of life fellowship" CTR > 25% (now 4%); mobile LCP < 2.5 s (now 8.0 s). Export Performance → Queries and Pages (16 months) and send them so I can rebuild the keyword plan.
3. **Organic sessions** (human comparison) vs. the September–November baseline. Expect about the same in month one and growth by month two or three.
4. Rich Results Test detects the Church entity; `curl -sI https://www.bolfellowship.org/` returns a single 301 to `https://`.
5. Re-run the 5 search checks; "Bread of Life Fellowship Wayne NJ" shows bolfellowship.org in the top 3.
