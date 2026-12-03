# SEO Audit: bolfellowship.org

**Audit date:** 2 December 2026 · **Tool:** claude-seo v2.7.1 (AgriciDaniel/claude-seo) · **SEO Health Score: 56 / 100** (updated 2 Dec 2026 after the www fix; originally 55)

> **Update 3 Dec 2026:** Google Analytics data shows about 80% of the site's 2026 traffic is bots. See `ANALYTICS-INSIGHTS.md` for the real audience, and the revised `ACTION-PLAN.md`.

## 1. Executive verdict

Bread of Life Fellowship's site is technically sound at the core. HTTPS, the sitemap, canonicals and status codes are all healthy, and a 1,667-sermon library is an asset few local churches have. Search engines still struggle to tell who the church is. The homepage has 77 words and never names the church in body text, there's no structured data at all, and for the church's own name SermonAudio outranks the website.

**The biggest lever:** make the church a clear entity. That means Church schema, a homepage intro and a single H1, consistent name, address and phone everywhere. (The Google Business Profile was claimed and verified on 2 Dec 2026.)

**Top 3 blockers**
1. ~~**`www.bolfellowship.org` is broken.**~~ **Fixed 2 Dec 2026.** It used to return Cloudflare *error 1014*. It now 301-redirects to the apex, but in two hops (via `http://`). Pointing the redirect straight at `https://` is a small follow-up.
2. **No structured data on any page.** 0 of 66 sampled pages have JSON-LD.
3. **Thin, ambiguous homepage plus index bloat.** 782 thin taxonomy archives and leftover `-copy` pages are in the sitemap.

**Business type:** local church (Reformed Baptist) that also publishes a large sermon library.

## 2. Coverage and data limitations

| Item | Value |
|---|---|
| Sitemap URLs | 3,007 (436 posts, 36 pages, 1,667 sermons, 81 BOLD course, 6 events, 782 taxonomy archives) |
| Pages analysed | 66: all 36 pages plus a stratified sample of posts, sermons, courses, events and taxonomies (all returned 200) |
| Tools used | claude-seo `page_checks.py` (45 checks per page), `content_quality.py`, `seo_updates.py`, `validate_audit_data.py`; curl; web search |
| Not available | Google Search Console, GA4, CrUX/PageSpeed, DataForSEO, backlink data, Playwright rendering and screenshots |

**Why some parts are limited.** This cloud container reaches the web only through an HTTPS proxy and has no local DNS. claude-seo's own crawler and renderer resolve DNS locally as an SSRF safety check, so they refused to run. I didn't disable that check. I fetched pages with curl at the site's `Crawl-delay: 10` and ran the tool's file-based analyzers on the saved HTML. Site-wide counts are extrapolated from the sample, the search checks used a general web search engine rather than Google, and `http://` redirects couldn't be tested.

## 3. Weighted score breakdown

| Category | Weight | Score | Weighted | Takeaway |
|---|---|---|---|---|
| Technical SEO | 22% | 70 | 15.4 | `www` fixed (2-hop redirect); 782 thin archives and `-copy` pages are indexable |
| Content Quality | 23% | 58 | 13.3 | Strong doctrinal pages and devotionals; thin homepage, sermons and contact page |
| On-Page SEO | 20% | 60 | 12.0 | 30% of pages lack a meta description; up to 12 H1s per page |
| Schema / Structured Data | 10% | 10 | 1.0 | None anywhere |
| Performance (CWV) | 10% | 70 | 7.0 | Cached TTFB 0.2 s, uncached median 0.56 s; Core Web Vitals not measured |
| AI Search Readiness | 10% | 45 | 4.5 | AI crawlers allowed, but the entity is unclear and SermonAudio is cited instead |
| Images | 5% | 65 | 3.3 | Alt text is good (129 of 130); 92 of 130 have no dimensions |
| **Total** | | | **56** | |

## 4. Keyword opportunities and visitor questions

Volumes and rankings are **unmeasured** because there was no Search Console or paid keyword tool. Difficulty is inferred from search results.

| Keyword | Intent | Est. difficulty | Opportunity | Current (web search) | Target URL |
|---|---|---|---|---|---|
| church Wayne NJ | Local | High | High | Site not shown (SermonAudio listed) | / |
| reformed baptist church Wayne NJ | Local | Low | **High** | Not observed | /who-we-are/ |
| reformed baptist church Passaic County NJ | Local | Low | **High** | Not shown | /who-we-are/ |
| reformed baptist church near me | Local | Medium | High | Unmeasured | /visit/ |
| Bread of Life Fellowship Wayne NJ | Brand | Low | High | SermonAudio outranks the site | / |
| church service times Wayne NJ Sunday | Local | Medium | Medium | Unmeasured | /visit/ |
| expository preaching church NJ | Local | Medium | Medium | Unmeasured | / |
| biblical counseling Wayne NJ | Service | Medium | Medium | Not shown (therapist directories) | /bold-class/ |
| church North Arlington NJ | Plant | Medium | Medium | Unmeasured | /kearny/ |
| church Kearny NJ | Plant | Medium | Low | Unmeasured | /kearny/ |
| 1689 London Baptist Confession church New Jersey | Doctrine | Low | Medium | Unmeasured | /statement-of-faith/ |
| Daniel 6 sermon (and other passage-based queries) | Sermons | High | Medium | Unmeasured | /sermons/ |
| attributes of God study | Teaching | Medium | Medium | Unmeasured | Attributes of God page |
| what is the gospel | Gospel | High | Low | Unmeasured | /the-gospel/ |
| men's / ladies' conference NJ 2026 | Events | Low | Medium | Unmeasured | conference pages |
| iglesia bautista reformada NJ | Spanish | Low | Medium | Unmeasured | Spanish BOLD pages |

**Visitor questions** (inferred; the live "People also ask" box wasn't available):

| Question | Answered on site? | Where |
|---|---|---|
| What time is the Sunday service? | Yes | /visit/ |
| What will the service be like? | Yes | /visit/ |
| Which address do I use for GPS? | Yes (1413 Parkview Dr.) | /visit/ |
| Is there a nursery or children's ministry? | **No** | Add a FAQ to /visit/ |
| What does a Reformed Baptist church believe? | Yes | /statement-of-faith/ |
| Can I watch online? | Yes | /stream/ |
| Is biblical counseling offered? | Yes, but only in BOLD Class copy | /bold-class/ |
| Are there services in Spanish? | **No** (Spanish course material exists) | /visit/ |

## 5. Competitor snapshot and content gaps

For "church Wayne NJ", results were dominated by directories (FaithStreet, USA Churches, BBB, Christianity.com) listing Holy Cross, Wayne Presbyterian, Preakness Valley URC and others. Bread of Life showed up only through SermonAudio. The church's edge is its sermon depth, while others win on directory presence and entity clarity.

| Gap | Type | Priority | Effort |
|---|---|---|---|
| Visitor FAQ (children, Spanish, dress, service length, parking) | Thin coverage | High | Low |
| Sermon summaries or transcripts (1,667 audio pages, many under 250 words) | Thin coverage | High | High |
| "What is a Reformed Baptist church?" explainer | Missing page | Medium | Medium |
| Biblical counseling page | Thin coverage | Medium | Medium |
| Listings on church directories (FaithStreet, Christianity.com, 9Marks, Founders) | Off-site | Medium | Low |

## 6. AI search readiness, search grounding check and off-site consistency

- **AI crawlers:** GPTBot, ClaudeBot, Google-Extended and PerplexityBot are all allowed (no rules). `/llms.txt` returns 404, which is optional.
- **Bing throttling:** `Crawl-delay: 10` slows Bing, the index behind Copilot and ChatGPT search.

**Search and entity grounding check** (one web search engine, 2 Dec 2026, directional only):

| Query | Site cited? | What was cited | Problems |
|---|---|---|---|
| Bread of Life Fellowship Wayne NJ | No | SermonAudio, reformedreader.org | Old `bol_fellowship@yahoo.com`; Kearny and North Arlington mixed |
| church Wayne NJ | No | SermonAudio solo page | — |
| reformed baptist church Passaic County NJ | No | Other churches on SermonAudio | — |
| biblical counseling Wayne NJ church | No | Theravive, Psychology Today | — |
| Louis Morales sermon Daniel | No | Nothing relevant | Sermon/devotional pages aren't surfacing |

**Off-site entity:** the canonical name is "Bread of Life Fellowship". Variants in use are "Bread of Life Fellowship Church", "BOLFC" (in titles) and "Bread of Life Kearny". The site contradicts itself: `/kearny/` calls the plant both *Risen Savior Church, North Arlington* and *Bread of Life Kearny*.

## 7. Top copy-paste fixes (full files in `fixes/`)

1. ~~**Fix www.**~~ Done 2 Dec 2026. Remaining: set the Cloudflare redirect target to `https://bolfellowship.org/${path}` so it's one hop.
2. **Church JSON-LD** (`fixes/01-organization-schema.jsonld`):
   ```json
   {"@context":"https://schema.org","@type":"Church","name":"Bread of Life Fellowship",
    "url":"https://bolfellowship.org/","telephone":"+1-201-907-0300",
    "address":{"@type":"PostalAddress","streetAddress":"1559 Hamburg Turnpike",
     "addressLocality":"Wayne","addressRegion":"NJ","postalCode":"07470","addressCountry":"US"},
    "sameAs":["https://www.facebook.com/bolfellowship","https://www.youtube.com/BOLFNJ", "..."]}
   ```
3. **Homepage intro and single H1.** Use the "A Reformed Baptist church in Wayne, NJ" block in `fixes/05-copy-and-offsite.md`.
4. **Missing meta descriptions and a consistent title suffix** (`fixes/04-titles-and-descriptions.csv`).
5. **Cleaned robots.txt** without `Crawl-delay` (`fixes/03-robots.txt`).

## 8. Category findings

### Technical SEO (70)
- **[Resolved → Low] `www` subdomain.** It returned Cloudflare error 1014 at audit time. Fixed 2 Dec 2026: it now 301s to `http://bolfellowship.org/`, then to `https://` (2 hops). Point it straight at https.
- **[Medium] Index bloat.** The sitemap lists 562 scripture, 137 series, 69 speaker and 14 category archives. Samples have no description, 93–186 words, and 8–12 H1s. `/topics/uncategorized/` is indexable.
- **[Medium] Legacy and duplicate pages in the sitemap.** `/mens-conference-copy/`, `/mens-conference-2023-copy/`, `/constitution-copy-copy-copy/` (the old 9,615-word constitution), `/2024-service-ministries/` (5 words) and others. *Update 3 Dec (GA4):* `/constitution-copy-copy/` and `/mens-conference-copy-2-copy/` are live pages with real traffic. Move them to clean URLs with 301 redirects rather than deleting them.
- **[Low] `Crawl-delay: 10`,** plus about 100 redundant `action~` Disallow lines and leftover `/test-event-page/` rules.
- **[Low] No security headers** (HSTS, CSP, X-Content-Type-Options).
- **[Low] WordPress users are listed publicly** at `/wp-json/wp/v2/users`. This is a security issue, not an SEO one.
- *Works:* HTTPS, sitemap, self-canonicals, real 404s, and the trailing-slash 301.

### Content Quality (58)
- **[High] Homepage** has 77 words and three unrelated H1s. "Bread of Life", "church" and "Reformed Baptist" are missing from the body.
- **[Medium] Thin pages.** 36 of 66 have fewer than 200 words (median 182). Some sermon pages have about 100 words around a SermonAudio embed, and BOLD course pages have about 30.
- **[Medium] `/kearny/` is outdated and confusing** about the plant's name.
- **[Medium] `/contact-us/` has about 2 words of crawlable text.**
- *Works:* Statement of Faith (1,028 words), The Gospel, Bible study, BOLD Class, and devotionals of 485–657 words.

### On-Page SEO (60)
- **[Medium] 20 of 66 pages have no meta description,** including every taxonomy archive sampled.
- **[Medium] 10 icon-only social links on every page have no accessible name.**
- **[Low] 28 of 66 pages have multiple H1s.**
- **[Low] Title suffix is inconsistent** ("| BOLFC" vs "| Bread of Life Fellowship Church"), and 3 titles run over 60 characters (max 82).
- *Works:* unique titles throughout, a well-formed homepage title and description, and OG tags.

### Schema (10)
- **[High] No JSON-LD on any sampled page.** No Church, WebSite, BreadcrumbList, Event or sermon markup.

### Performance (70, estimated)
- Cloudflare plus WP Engine caching: homepage TTFB is 0.2 s. Uncached pages have a median of 0.56 s and a max of 1.49 s.
- jQuery 3.3.1 loads from a third-party CDN, plus 8 stylesheets. **Core Web Vitals were not measured;** run PageSpeed Insights to confirm.

### Images (65)
- 92 of 130 images (including all 7 on the homepage) have no width/height attributes, which risks layout shift. Alt text is excellent: only 1 is missing.

### AI Search Readiness (45)
- **[High]** SermonAudio and directories represent the church in search. The site isn't cited for its own name.
- **[Info]** No llms.txt (optional).

### Not covered
Backlinks, mobile screenshots and visual review, and GSC/GA4 traffic. Connecting Google Search Console and Bing Webmaster Tools would give real ranking and indexing data for the next audit.

### Google update context
Recent confirmed updates from the tool's ledger: the November 2026 core update (10 Nov), the December 2026 core update (pre-announced 24 Nov), and the September 2026 spam update. Any traffic change around those dates should be checked against them before it's blamed on site changes.
