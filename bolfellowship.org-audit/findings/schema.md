# Schema / Structured Data: 10/100 (weight 10%)

## What works
- Open Graph tags present for social sharing

## Findings
### [High] No structured data anywhere
**Evidence:** 0 of 66 sampled pages contain JSON-LD, so there's no Church/Organization entity, no WebSite, no BreadcrumbList, and nothing on sermons or events.  
**Fix:** Deploy fixes/01-organization-schema.jsonld (Church) site-wide. Add the sermon template (fixes/02). Add Event schema to the events plugin output.  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** Rich Results Test detects Church/Organization on the homepage
