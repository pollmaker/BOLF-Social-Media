# Images: 65/100 (weight 5%)

## What works
- Only 1 of 130 sampled images is missing alt text
- Images served from a dedicated media subdomain

## Findings
### [Medium] Images lack width/height attributes
**Evidence:** 92 of 130 sampled images (all 7 on the homepage) have no width/height attributes, which risks layout shift (CLS).  
**Fix:** Make the theme output width/height (WordPress does this for images inserted through the editor; the theme's hard-coded images need it added).  
**Effort:** Low · **Surface:** Codebase/CMS · **Verify:** images-missing-dimensions count drops
