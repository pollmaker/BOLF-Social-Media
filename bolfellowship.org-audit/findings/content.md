# Content Quality: 58/100 (weight 23%)

## What works
- Substantive pages: Statement of Faith (1,028 words), The Gospel (463), Bible study (421), BOLD Class (458)
- Blog devotionals run about 485-657 words with Scripture references in titles
- 1,667 sermons published with audio, a strong topical-authority asset
- Clear doctrinal identity on /who-we-are/ (Reformed Baptist)

## Findings
### [High] Homepage is thin and doesn't say who the church is
**Evidence:** The homepage has 77 words of body text. The H1s are a blog post title, 'Our Lord's Day sermon is online!' and 'Worship Service'. 'Bread of Life', 'church' and 'Reformed Baptist' don't appear in the body copy (title-relevance 0.2).  
**Fix:** Add an intro block of about 100-150 words (fixes/05-copy-and-offsite.md section 1) with a single H1 naming the church.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** page_checks shows word_count > 150 and title_relevance >= 0.5

### [Medium] Over half the sampled pages are thin
**Evidence:** 36 of 66 sampled pages have fewer than 200 words; the median is 182. Several sermon pages are 92-118 words of summary around a SermonAudio embed, and BOLD course pages are 27-32 words.  
**Fix:** For sermons, add the scripture passage, a 150-300-word summary and the series/speaker context. Long term, consider transcripts (SermonAudio can export them). For BOLD course pages, add a 2-3 sentence class summary.  
**Effort:** High · **Surface:** Codebase/CMS · **Verify:** Median sampled word count > 250 on re-audit

### [Medium] Church plant page is out of date
**Evidence:** /kearny/ is titled 'Church Plant'. It leads with 'Risen Savior Church, North Arlington' but the body still says 'Bread of Life Kearny ... almost 4 years into our church plant'. The 'Christmas Hymn Sing – Kearny' event and Kearny prayer events keep the old name.  
**Fix:** Rewrite the page for Risen Savior Church (fixes/05 section 3) and update event names.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Page title and H1 name Risen Savior Church

### [Medium] Contact page has no crawlable content
**Evidence:** /contact-us/ has about 2 words of crawlable text in its main area. The form or widget isn't readable.  
**Fix:** Add address, phone and service time as plain text (fixes/05 section 2).  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** View-source shows the address on /contact-us/
