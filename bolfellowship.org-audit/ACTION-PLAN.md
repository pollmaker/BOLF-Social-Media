# Action Plan: bolfellowship.org (revised 3 Dec 2026 with Google Analytics data)

This version uses the GA4 data in `ANALYTICS-INSIGHTS.md`. The big change: **about 80% of recorded traffic is bots**, the real audience is roughly 250–300 people a week, and real visitors read the homepage, the "who we are" pages and the sermon devotionals, not the sermon pages.

Surfaces: **CMS** = WordPress admin or theme · **DNS** = Cloudflare/WP Engine · **GA** = Google Analytics · **Off-site** = external profiles

## Done

| Task | Date |
|---|---|
| `www` error 1014 fixed. Follow-up: point the redirect straight at `https://bolfellowship.org/${path}` (it currently goes via `http://`, 2 hops) | 2 Dec 2026 |
| Google Business Profile claimed and verified (reported by the church). Keep name, address and phone identical to the website | 2 Dec 2026 |

## A. Measure first (days 1–7)
Without this, none of the SEO changes below can be measured.

| # | Task | Priority | Surface | Effort | Verify | Leading indicator |
|---|---|---|---|---|---|---|
| A1 | **Block or challenge the bot traffic.** In Cloudflare → Security → WAF, add a custom rule: *Country is Singapore or China* → **Managed Challenge**. Also turn on **Bot Fight Mode** (Security → Bots) | High | DNS | Low | GA4 Realtime / Country shows SG and CN near zero within a week | Weekly users settle at the real level (about 250–300) |
| A2 | **Make GA4 show humans only.** Save a comparison or segment that excludes Singapore, China and screen size 1280×1200; use it for every report going forward | High | GA | Low | The comparison's numbers match the September–November baseline | — |
| A3 | **Mark key events** in GA4 (Admin → Events → mark as key event): `form_submit` (registrations), `contact_link_click`, plus new click events for the **Visit page "plan your visit"/directions** link and the **Give** button | High | GA | Low | Key events report is no longer empty | Key events per week |
| A4 | **Set up Google Search Console** and link it to GA4 (Admin → Product links). Also set up **Bing Webmaster Tools**. Submit `wp-sitemap.xml` | High | Off-site | Low | Sitemap status "Success"; Search Console report appears in GA4 | Search queries and impressions become visible |

## B. Quick wins on the pages real visitors use (week 1–2)

| # | Task | Priority | Surface | Effort | Evidence from GA4 | Verify |
|---|---|---|---|---|---|---|
| B1 | **Homepage intro block** and a single H1 (`fixes/05` §1) | High | CMS | Low | The homepage is the #1 landing page for real visitors (3,707 sessions, 27 s) | page_checks: words > 150, h1_count = 1 |
| B2 | **Church JSON-LD** site-wide (`fixes/01`) so Google ties the site to the verified Business Profile | High | CMS | Low | Brand searches show SermonAudio, not the site | Rich Results Test detects Church |
| B3 | **"Join us Sunday" box** at the end of Who We Are, Leadership, Statement of Faith, The Gospel and every devotional post: time, address and a link to /visit/ | High | CMS | Low | These are the most-read human pages (40–60 s; posts 100–167 s) but have no clear next step | Clicks to /visit/ (key event from A3) |
| B4 | **One title suffix** site-wide ("\| Bread of Life Fellowship"), plus the missing meta descriptions (`fixes/04`) | Medium | CMS | Low | Three suffixes are in use and split the GA reports | No "BOLFC" or "BOL Fellowship" suffix left |
| B5 | **Fix broken and legacy URLs with 301 redirects** (don't delete pages in use): `/constitution-copy-copy/` → new `/constitution/`; `/mens-conference-copy-2-copy/` → `/mens-conference-2026/`; `/sermons/christ-died-2` (404, 52 landings) → the right sermon. Remove only `/mens-conference-copy/` and `/mens-conference-2023-copy/` | Medium | CMS | Low | Constitution 154 views; live 2026 conference page | Old URLs return 301 |

## C. Grow search traffic (weeks 2–8)

| # | Task | Priority | Surface | Effort | Evidence from GA4 | Verify / indicator |
|---|---|---|---|---|---|---|
| C1 | **Make devotional posts the SEO engine.** For each new weekly post: a passage-first title (e.g. "Daniel 6: Prayer, Planning and Executions"), a 150-character description, a link to the sermon audio, and the Sunday box (B3). Update the 10 most-read existing posts the same way | High | CMS | Low per post | Posts are read 1–3 minutes, the only deep-reading content on the site | Organic sessions to /posts/ in Search Console |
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
| D3 | Image width/height in the theme; check mobile Core Web Vitals in PageSpeed Insights | Human visitors are mostly on phones even though bots skew GA4 to desktop |
| D4 | `aria-label` on icon-only social links | |
| D5 | Contact page plain-text address (`fixes/05` §2) | Only 2 views all year, so low priority |

## 30-day recheck (target: 3 January 2027)

1. **GA4 (human-only comparison from A2):** weekly users from Singapore and China near zero; key events recorded each week (registrations, Visit clicks).
2. **Search Console:** sitemap "Success"; top 20 queries and pages exported. Send these and I'll rebuild the keyword plan from real queries.
3. **Organic sessions** (human comparison) vs. the September–November baseline. Expect about the same in month one and growth by month two or three.
4. Rich Results Test detects the Church entity; `curl -sI https://www.bolfellowship.org/` returns a single 301 to `https://`.
5. Re-run the 5 search checks; "Bread of Life Fellowship Wayne NJ" shows bolfellowship.org in the top 3.
