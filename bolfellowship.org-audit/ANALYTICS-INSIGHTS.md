# Google Analytics insights: bolfellowship.org (1 Jan – 3 Dec 2026)

Source: GA4 exports in `raw/ga4-2026/` (reports snapshot, landing pages, pages and screens, tech overview).

## 1. The headline: about 80% of the traffic is bots, not people

GA4 reports **32,348 users and 39,589 page views** this year. Nearly all of that is automated traffic:

| Signal | Bot-like share | Why it points to bots |
|---|---|---|
| Country | **Singapore 20,249 + China 6,865 = 27,114** of 32,348 users (84%) | A Wayne, NJ church has no real audience there |
| Screen size | **1280×1200: 26,236 users** | Not a real monitor size; a classic headless-browser default |
| Device | 95% Windows desktop, Chrome | Real church visitors are mostly on phones |
| Channel | **Direct: 30,818** of 32,303 new users | Bots arrive with no referrer |
| Behaviour | Sermon, scripture, series and speaker pages: **~20,000 landings at 0–1 second** engagement, one page each | Crawling every URL, reading nothing |
| Return visits | Week-1 retention is about 1% | People who find a church come back; bots don't |

The spikes in the chart are bots too. Late January (week 3) and early May (weeks 18–19, about 2,600 users a week) show 2 seconds of engagement. Since **September (week 35)**, weekly users dropped from about 840 to about 290, while engagement jumped from about 5 seconds to **30–50 seconds**. Most bots stopped then, and what remains looks like the real audience.

**Real audience estimate: roughly 250–300 people a week**, with US visitors around 3,900 for the year. Every number in GA4 should be read with that in mind until the bots are filtered (see the action plan, items A1–A2).

The spam landing pages in the report (`/writing-service`, `/help-writing-a-narrative-essay`, `/kearny/wp-login.php`, essay URLs) all return **404**. The site isn't hacked; bots are probing for pages that don't exist.

## 2. What real people do (high-engagement pages)

| What | Evidence | Meaning |
|---|---|---|
| **Homepage is the front door** | 3,707 landing sessions, 27 s average | Most real visitors type the address or come from a link. Homepage copy (fixes/05) matters a lot |
| **"Am I welcome here?" pages are read** | Who We Are 556 views (40 s), Leadership 462 (41 s), Visit 331 (22 s), Statement of Faith 244 (**59 s**), The Gospel 190 | Prospective visitors check beliefs and leaders before coming. These pages work; make sure each ends with a clear "Visit us Sunday 12 PM" link |
| **Sermon devotionals (/posts/) are the best content** | Daniel 5 post 136 s, Mark 7 post 167 s, Daniel 2 post 125 s, 1 Samuel post 103 s | People read them in full. This is the content that can grow search traffic, more than the sermon pages |
| **Members use the site as a hub** | Wayne Calendar 1,000 views (29 s, about 2.5 views per person), 741 file downloads, conference registration 310 views (87 s) | The site serves the congregation weekly. Keep the calendar and registration easy to find on mobile |
| **Sermon pages get almost no human reading** | 1,667 sermon pages draw about 13,000 views, but at **1.5 s** average | People listen on SermonAudio and YouTube, not on the site. Expanding all sermon pages is a poor use of time |
| Give page | 149 views, 9 s | Fine as a utility page |
| Contact page | **2 views** | Nobody uses it, so the fix is low priority |

## 3. How people find the site

| Channel | Sessions | Note |
|---|---|---|
| Direct | 32,692 | Mostly bots (see above) |
| **Organic Search** | **2,120** | Likely the largest *human* channel after direct. This is what SEO grows |
| Referral | 521 | Probably SermonAudio, Facebook and directories; worth checking which |
| Organic Video (YouTube) | 46 | Low. YouTube viewers aren't being sent to the site |
| AI Assistant | 17 | Small but present: ChatGPT, Perplexity and others already cite the site occasionally |
| Organic Social | 23 | Facebook drives almost no site visits |

## 4. Measurement gaps

- **No key events (conversions) are set up**, so GA4 can't tell you whether the site gets people to visit, register or give. The events already exist: `form_submit` (98), `form_start` (115), `file_download` (741), `contact_link_click` (3). They just aren't marked as key events.
- **Page titles use three suffixes** ("| BOL Fellowship", "| BOLFC", "| Bread of Life Fellowship"), and some changed during the year. This splits the "Page title" report into duplicates; one suffix fixes the SEO issue and the reporting issue.
- `/sermons/christ-died-2` (52 landings) returns **404**. Some link or bot still uses it, so redirect it to the right sermon.

## 5. Search Console and speed (Site Kit dashboard, 5 Nov – 2 Dec 2026)

Search Console is **already connected through Site Kit**. Last 28 days:

| Metric | Value | Reading |
|---|---|---|
| Search impressions | **8,700** (+115% vs. previous 28 days) | Google is showing the site much more often |
| Search clicks | **85** (−20%) | …but people aren't clicking: about **1% CTR** |
| Visitors from search | 104 | Organic search is the **most engaged** source (37% of engaged sessions) |
| Key events | 0 | Nothing is tracked yet (plan item A3) |
| **Mobile Largest Contentful Paint** | **8.0 s, Poor** (desktop 0.8 s) | Phones wait 8 seconds for the main content. Google's "good" threshold is 2.5 s |

**Top search queries (clicks / impressions):**

| Query | Clicks | Impr. | What it tells us |
|---|---|---|---|
| bread of life fellowship | 3 | 76 | **Only 4% of people searching your exact name click your site.** A brand query should get 30%+. Many churches share the name, and Google doesn't recognise this site as *the* Bread of Life Fellowship in Wayne |
| bread of life | 1 | 95 | Generic name shared by many churches and ministries |
| bread of life church / …fellowship church | 3 | 54 | Same brand-confusion problem |
| did caiaphas really receive a prophecy / did caiaphas receive a prophecy from god | 3 | **211** | **Bible-question searches find your devotional posts.** That's the top impression source, which confirms the devotional strategy |
| 1 samuel 4 21 22 | 0 | 6 | Passage searches surface posts too |
| christmas eve church services | 1 | 1 | Seasonal local intent: worth a Christmas service page |

**Top content (engaged reading):** homepage 374 views; Wayne Calendar 98 (1 min 39 s); Spiritual Blindness devotional 49 (**2 min 41 s**); Prayer, Planning and Executions devotional 45 (**3 min 10 s**); Leadership, Who We Are and Visit about 37–40 each (24–36 s); Kids' Cookie Bake 33 (4 min).

Visitor locations still show Singapore at 42% and the US at 32%. Ashburn, VA (9.7% of returning visitors) is a data-centre location, so that's bots too.

## 6. What changed in the plan because of this data

| Change | Why |
|---|---|
| **New first step: filter the bots** (Cloudflare rule plus a GA4 comparison or segment) | Without it, every metric is about 80% noise and no SEO change can be measured |
| **New: set up key events** (registrations, Visit-page clicks, Give clicks) | So "what's working" becomes measurable |
| **Up: noindex the scripture, series and speaker archives** | They take about 7,400 bot views at 0–1 s and no human reading. They waste crawl effort and bot traffic |
| **Up: devotional posts as the SEO engine** | They're the only content people read for 1–3 minutes. Add a "Join us Sunday" box and good titles and descriptions to each |
| **Up: homepage intro, plus visit CTAs on Who We Are, Leadership and Statement of Faith** | That's the real visitor path |
| **Down: "expand all 1,667 sermon pages"** | Humans don't read sermon pages; listening happens on SermonAudio and YouTube. Use sermon schema and a short summary only |
| **Down: contact page** | 2 views all year |
| **Corrected: "-copy" pages** | `/constitution-copy-copy/` (154 views) and `/mens-conference-copy-2-copy/` (the live 2026 conference) are **in use**. Give them clean URLs with 301 redirects; don't delete them. Only `/mens-conference-copy/` and `/mens-conference-2023-copy/` (1 view each) can be removed |
