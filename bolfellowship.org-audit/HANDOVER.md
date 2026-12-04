# Handover: bolfellowship.org SEO work

**Last updated:** 4 December 2026
**Repository:** `pollmaker/BOLF-Social-Media`, branch `claude/seo-report-bolfellowship-uefe42`
**Folder:** `bolfellowship.org-audit/`

Start a new conversation by reading this file, then `ACTION-PLAN.md` and `ANALYTICS-INSIGHTS.md`.

---

## 1. The site in brief

- **Bread of Life Fellowship**, a Reformed Baptist church at 1559 Hamburg Turnpike, Wayne, NJ 07470 (GPS: 1413 Parkview Dr.), phone 201-907-0300, Sunday worship at 12:00 PM, streamed on YouTube (youtube.com/BOLFNJ).
- Church plant: **Risen Savior Church**, 153 Ridge Road, North Arlington, NJ (Sunday 11 AM), formerly "Bread of Life Kearny", led by Pastor Damien Garofalo.
- WordPress site **built and hosted by Sola Sites** (theme "deogloria"), served through WP Engine and Cloudflare. Plugins seen: Site Kit by Google, All-in-One Event Calendar. **No SEO plugin.**
- Content: 3,007 sitemap URLs. 1,667 sermons (audio embedded from SermonAudio), 435 posts (weekly sermon devotionals), 36 pages, 81 BOLD course pages, and 782 taxonomy archives (scripture, series, speaker, category).
- Social profiles: facebook.com/bolfellowship, youtube.com/BOLFNJ, twitter.com/bolfnj, sermonaudio.com/broadcasters/breadoflife.

## 2. What was done

1. Installed **claude-seo v2.7.1** (github.com/AgriciDaniel/claude-seo) into `~/.claude/skills/`. Its own Chromium download is blocked, so rendering and screenshots are unavailable.
2. Ran a full audit (2 Dec 2026). **Health score 55, later 56** after the www fix.
3. Analysed GA4 exports and the Site Kit dashboard (3 Dec 2026), then **rewrote the action plan around real data**.
4. Drafted a simple recommendation email to Sola Sites. The user sent it, and Sola Sites replied (see §4).

## 3. Key findings

**From the audit:**
- No structured data (JSON-LD) on any page.
- Homepage has 77 words and 3 H1s, and doesn't say who the church is in its body text.
- 30% of sampled pages lack meta descriptions. Title suffixes are inconsistent ("| BOLFC", "| BOL Fellowship", "| Bread of Life Fellowship").
- 782 thin taxonomy archives are indexable.
- `/sermons/christ-died-2` returns 404 but still gets traffic.
- robots.txt has `Crawl-delay: 10`. There are no security headers, and `/wp-json/wp/v2/users` is public.

**From GA4 (1 Jan – 3 Dec 2026):**
- **About 80% of traffic is bots**: Singapore and China, screen size 1280×1200, Direct channel, 0–2 seconds per page. The real audience is about **250–300 people a week**.
- Real visitors use the homepage, Who We Are, Leadership, Visit and Statement of Faith, and **devotional posts (read 1–3 minutes)**. Members use the Wayne Calendar weekly.
- **Sermon pages get almost no human reading** (1.5 seconds on average); people listen on SermonAudio and YouTube.
- **No key events (conversions) are configured.**
- Two "-copy" URLs are **live and in use**: `/constitution-copy-copy/` (the current constitution) and `/mens-conference-copy-2-copy/` (the 2026 men's conference). Redirect them; don't delete them.

**From the Site Kit / Search Console dashboard (5 Nov – 2 Dec 2026):**
- 8,700 impressions (+115%), 85 clicks (−20%), so about 1% click-through rate.
- **The brand query "bread of life fellowship" gets a 4% click-through rate** (3 of 76). Google confuses the church with other "Bread of Life" churches.
- **Bible-question queries** ("did Caiaphas receive a prophecy") are the largest impression source, with 211. This supports making devotionals the main way to grow search traffic.
- **Mobile LCP is 8.0 seconds (Poor)**; desktop is 0.8 seconds. Likely causes:
  - The hero image has an empty `srcset`, so phones download the full image.
  - Theme CSS loads with a changing `?t=<timestamp>`, so browsers can't cache it.
  - 9 render-blocking stylesheets.
  - jQuery is loaded from code.jquery.com.

## 4. Status of actions

| Item | Status |
|---|---|
| `www.bolfellowship.org` Cloudflare error 1014 | ✅ Fixed 2 Dec. It still redirects via `http://` (2 hops); a single hop to https was requested from Sola Sites |
| Google Business Profile claimed and verified | ✅ 2 Dec (reported by the user) |
| Search Console | ✅ Already connected via Site Kit. `wp-sitemap.xml` submitted 3 Dec. 3 of 9 sub-sitemaps read; the other 6 showed "Couldn't fetch" with no "Last read" date (queued, not failing). All 6 return 200 from here. **Recheck around 5–6 Dec** |
| Canonical tags on the homepage, Sermons and Posts | ✅ Added by Sola Sites 4 Dec. Verified: one correct self-canonical each |
| Church JSON-LD | ❌ **Sola Sites says JSON-LD isn't supported.** Now low priority because the Business Profile covers the entity. Only remaining idea: a Custom HTML block on the homepage |
| Cloudflare bot rule (challenge SG/CN, `not cf.client.bot`) | ⏳ Requested in the email to Sola Sites; no reply on this point yet |
| Mobile speed | ⏳ Requested from Sola Sites; no reply yet |
| GA4 key events, humans-only comparison, GA4–Search Console link | ⏳ The user needs to do these (ACTION-PLAN A2, A3, A4c) |
| Search Console owners and Bing Webmaster Tools | ⏳ Not confirmed |
| Homepage intro, title changes, missing meta descriptions, "Join us Sunday" box, Visit FAQ, `/kearny/` rewrite, taxonomy noindex, -copy redirects | ⏳ Not started. All are content or CMS edits, either by the user in WordPress or by Sola Sites |

## 5. Suggested next steps

1. **Ask the user for the Search Console exports**: Performance → Search results → **Queries** and **Pages**, maximum date range, CSV. Then rebuild the keyword plan from real queries; the current keyword table is inferred from web search.
2. Check that the 6 sub-sitemaps changed to "Success".
3. Follow up with Sola Sites on the bot rule, mobile speed and the single-hop www redirect.
4. Help the user write the **homepage intro** and **title and description changes**. Drafts are in `fixes/05-copy-and-offsite.md` and `fixes/04-titles-and-descriptions.csv`. Note the homepage title in GA is already changing ("Bread of Life Fellowship | Reformed Baptist · Wayne, NJ"), so someone is editing titles. Check the live title first.
5. **30-day recheck around 3 January 2027** (see the end of `ACTION-PLAN.md`).

## 6. Files

| File | What it is |
|---|---|
| `ACTION-PLAN.md` | **Current plan** (revised with GA4 and Search Console data): A measure → B quick wins → C grow → D housekeeping |
| `ANALYTICS-INSIGHTS.md` | GA4 and Site Kit analysis |
| `FULL-AUDIT-REPORT.md` | The original audit report (with update notes) |
| `audit-data.json` | Structured audit data; passes `validate_audit_data.py` |
| `SEO-Audit-Report-bolfellowship.org-full.pdf` / `.html` / `.xlsx` | Generated reports (rebuild with `google_report.py`, see §7) |
| `findings/*.md`, `findings/*.json` | Findings by category |
| `fixes/` | Ready-to-paste kit: Church JSON-LD, sermon schema template, robots.txt, titles and descriptions CSV, copy and off-site fixes, README |
| `raw/` | robots.txt, the 66-URL sample list, per-page checks (`sample-analysis.json`), fetch log, and `raw/ga4-2026/` (GA4 CSV exports plus the Site Kit dashboard PDF). Page HTML and sitemap XML are gitignored |

## 7. Environment notes for the next session

- **Network:** a cloud container behind an HTTPS proxy. `bolfellowship.org` and `www.bolfellowship.org` were added to the environment's allowed hosts. **`media.bolfellowship.org` and `web.archive.org` are not allowed.** The proxy carries HTTPS only, so `http://` can't be tested.
- **No local DNS**, so claude-seo's crawler and renderer (`crawl_site.py`, `render_page.py`, `sitemap_discovery.py`) refuse to run: their SSRF guard resolves DNS locally. **Don't disable that guard.** Workaround used: fetch with `curl` (respect the 10-second crawl delay), then run the file-based analyzers:
  - `~/.claude/skills/seo/scripts/claude-seo run page_checks.py --file <html> --base-url <url> --json`
  - `content_quality.py <file>`
  - `validate_audit_data.py audit-data.json --output-dir . --json`
  - `google_report.py --type full --data audit-data.json --domain bolfellowship.org --output-dir . --format all --client-name "Bread of Life Fellowship"`
- claude-seo may need reinstalling in a fresh container: clone the repo and run `bash install.sh` (the Chromium step fails; that's fine).
- The repo has a stop hook that asks for untracked files to be committed and pushed.

## 8. Working with the user

- They prefer **plain, simple explanations**, and they deal with Sola Sites directly.
- Emails to Sola Sites should be **recommendations, not step-by-step instructions**.
- Don't claim things are verified that weren't checked from here (the Business Profile status, for example, came from the user).
