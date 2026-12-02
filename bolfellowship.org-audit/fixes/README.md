# Ready-to-Paste Fix Kit: bolfellowship.org

| File | Where it goes | Impact | Effort | Ready |
|---|---|---|---|---|
| `01-organization-schema.jsonld` | Wrap in `<script type="application/ld+json">` and place in the homepage `<head>` (or site-wide via a header-scripts plugin) | High | Low | Yes |
| `02-sermon-page-schema-template.jsonld` | Single-sermon template: fill each `{{field}}` from the post, omit empty properties, wrap in a ld+json script tag (the `sermon` post type) | Medium | Medium | Needs dev |
| `03-robots.txt` | Replace /robots.txt (WP Engine or SEO plugin) | Low | Low | Yes, after host check |
| `04-titles-and-descriptions.csv` | WordPress SEO plugin title/description fields | Medium | Low | Yes |
| `05-copy-and-offsite.md` | Homepage, /contact-us/, /kearny/, off-site listings | High | Low-Med | Partly (TO CONFIRM items) |

**www subdomain: fixed 2 Dec 2026.** `www.bolfellowship.org` used to return Cloudflare
error 1014. It now redirects. Remaining tweak: the redirect goes to `http://` first.
Set the Cloudflare redirect rule target to `https://bolfellowship.org/${path}`, then check:

```
curl -sI https://www.bolfellowship.org/   # expect: location: https://bolfellowship.org/
```

## Verification
- Schema: https://search.google.com/test/rich-results and https://validator.schema.org/ against the homepage
- Metadata: re-crawl or view source, then check `<title>` and `<meta name="description">`
- Search Console: URL Inspection on the homepage, /visit/ and one sermon

## TO CONFIRM before publishing
- ~~Google Business Profile ownership~~ Done 2 Dec 2026
- Whether Risen Savior Church has its own site
- Hosting approval to drop `Crawl-delay`
- No `openingHours` in the schema: worship times aren't business hours. Add an `Event` per service only if staff want it.
