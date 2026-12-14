# Patient Portal Refill Guide

A fast, responsive, SEO-ready static article explaining what information to include when requesting a prescription refill through a patient portal.

## Repo description (for GitHub "About")

> Static, Netlify-ready article on what to include in a patient portal prescription refill request: medication details, pharmacy info, timing tips, and FAQ. Responsive, dark-mode friendly, with schema markup.

Suggested topics: `patient-portal` `prescription-refill` `health-guide` `static-site` `netlify` `seo`

## Structure

```
index.html        Main article (inline CSS/JS, JSON-LD schema)
404.html          Custom not-found page
robots.txt        Crawler rules + sitemap pointer
sitemap.xml       Sitemap with image entries
llms.txt          Summary for AI crawlers
netlify.toml      Publish settings, redirects, security and cache headers
favicon.svg       Site icon
images/           Article illustrations (SVG)
```

## Deploy to Netlify

1. Push this folder to a GitHub repo.
2. In Netlify: Add new site, Import an existing project, pick the repo.
3. Build command: leave empty. Publish directory: `.`
4. After deploy, replace every `https://YOUR-SITE.netlify.app` in `index.html`, `robots.txt`, and `sitemap.xml` with your real domain.

## Notes

- Content is general information, not medical advice.
- For best social previews, convert `images/hero.svg` to a 1200x630 PNG and update the `og:image` and `twitter:image` tags.
