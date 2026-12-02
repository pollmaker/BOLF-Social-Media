# AI Search Readiness: 45/100 (weight 10%)

## What works
- AI crawlers aren't blocked (no GPTBot/ClaudeBot/Google-Extended rules)
- Doctrinal pages are clearly written and quotable

## Findings
### [High] Search engines prefer SermonAudio over the church's own site
**Evidence:** A web search for 'Bread of Life Fellowship Wayne NJ' returned SermonAudio pages as the top results; bolfellowship.org wasn't a top result. Directory results showed an old Yahoo email and a mix of Kearny and North Arlington locations.  
**Fix:** Add Church schema with sameAs (fixes/01), link SermonAudio back to the site, and correct directory listings (fixes/05 section 4).  
**Effort:** Medium · **Surface:** Off-Site Accounts · **Verify:** Re-run the same query in 30 days; bolfellowship.org appears in the top 3

### [Info] No llms.txt
**Evidence:** /llms.txt returns 404. It's optional and Google ignores it.  
**Fix:** Optional: add a short llms.txt that links Visit, Statement of Faith, Sermons and The Gospel.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** /llms.txt returns 200
