# Making Your Site Crawlable by Cloudflare Browser Rendering

This guide is for site owners who want their content to be effectively crawled by the Cloudflare Browser Rendering `/crawl` endpoint — whether by their own account or by others using the API.

## robots.txt Configuration

The Cloudflare crawler respects `robots.txt` directives. URLs blocked by robots.txt appear with `"status": "disallowed"` in crawl results.

### Allow the crawler

The crawler identifies itself as a bot regardless of any custom `userAgent` parameter. To ensure access, your `robots.txt` should not block it:

```txt
# Allow all crawlers (default if no robots.txt exists)
User-agent: *
Allow: /

# If you block most bots but want to allow Cloudflare's crawler,
# add a specific rule. The crawler currently uses a Chrome-based
# user-agent since it runs headless Chromium.
User-agent: *
Disallow: /private/
```

### Set a crawl-delay

The crawler respects `Crawl-delay` directives. Use this to throttle crawl speed:

```txt
User-agent: *
Crawl-delay: 2
```

This adds a 2-second pause between page fetches, reducing load on your server.

## XML Sitemaps

Sitemaps are critical when the crawl uses `source: "sitemaps"` or `source: "all"`. The crawler checks sitemaps before following page links.

### Basic sitemap

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/page-1</loc>
    <lastmod>2026-03-10</lastmod>
  </url>
  <url>
    <loc>https://example.com/page-2</loc>
    <lastmod>2026-03-08</lastmod>
  </url>
</urlset>
```

### Best practices

- **Reference your sitemap in robots.txt:**
  ```txt
  Sitemap: https://example.com/sitemap.xml
  ```
- **Include `<lastmod>` dates** — accurate timestamps enable the `modifiedSince` parameter to skip unchanged pages, making incremental crawls efficient.
- **Use sitemap indexes** for large sites (50,000+ URLs):
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <sitemap>
      <loc>https://example.com/sitemap-blog.xml</loc>
      <lastmod>2026-03-10</lastmod>
    </sitemap>
    <sitemap>
      <loc>https://example.com/sitemap-docs.xml</loc>
      <lastmod>2026-03-09</lastmod>
    </sitemap>
  </sitemapindex>
  ```
- **Keep sitemaps current** — stale sitemaps with dead URLs waste crawl budget.

## Cloudflare WAF / Bot Management Skip Rules

If your site uses Cloudflare and has Bot Management, WAF, or Turnstile enabled, these protections apply to the Browser Rendering crawler too. The crawler is always identified as a bot — the `userAgent` parameter does not bypass bot protection.

To allow the crawler through while keeping protection against malicious bots, create a **WAF skip rule**:

1. Go to **Cloudflare Dashboard > Security > WAF > Custom rules**
2. Create a new rule with these settings:
   - **Rule name:** `Allow Browser Rendering Crawler`
   - **Field:** `IP Source Address` or `AS Num`
   - **Operator:** `is in`
   - **Value:** Cloudflare's IP ranges (the crawler originates from Cloudflare's network)
   - **Action:** `Skip` — select the security features to bypass (Bot Management, WAF managed rules, etc.)
3. Alternatively, match on the specific request header patterns from Browser Rendering

### Notes on WAF skip rules

- Be as specific as possible — don't create overly broad skip rules
- Consider scoping the skip rule to specific URL paths if you only want certain sections crawled
- Test the rule by initiating a small crawl and checking for `"disallowed"` or `"errored"` statuses
- If you use **Turnstile** on specific pages, the crawler cannot solve those challenges — consider excluding those pages or creating a bypass

## Cloudflare AI Crawl Control

Cloudflare offers **AI Crawl Control** as a separate feature for monitoring and managing AI crawler access to your site. Available on all Cloudflare plans.

### Key features

- **Monitor crawler activity** — see which AI services access your content
- **Set access policies** — allow or block individual crawlers
- **Track robots.txt compliance** — identify crawlers that ignore your directives
- **Pay-per-crawl** (private beta) — monetize AI crawler access to your content

### Configuration

1. Go to **Cloudflare Dashboard > Security > Bots > AI Crawlers**
2. Review detected AI crawler activity
3. Set per-crawler policies (allow/block)

This is separate from the Browser Rendering `/crawl` endpoint but relevant if you want to control who crawls your site.

## Semantic HTML for Better Extraction

The `/crawl` endpoint can return content as markdown or structured JSON. Clean HTML structure directly improves extraction quality.

### Do

- Use semantic elements: `<article>`, `<section>`, `<nav>`, `<header>`, `<footer>`, `<main>`, `<aside>`
- Use heading hierarchy properly: `<h1>` through `<h6>` in order
- Use `<table>` with `<thead>` and `<tbody>` for tabular data
- Use `<ul>`/`<ol>` for lists
- Add `alt` text to images (included in markdown output)
- Use `<code>` and `<pre>` for code blocks

### Don't

- Render text content inside `<canvas>` or as images — the crawler can't extract it
- Rely solely on JavaScript to render critical content (use `render: true` if you must, but it's slower and costs browser time)
- Hide content behind infinite scroll without also having paginated URLs or sitemap entries
- Use deeply nested `<div>` structures where semantic elements would work

## Meta Tags and Page Metadata

The crawler returns metadata including `title` and `status` for each page. Help it by having clean metadata:

```html
<head>
  <title>Clear, Descriptive Page Title</title>
  <meta name="description" content="Page summary for context">
  <link rel="canonical" href="https://example.com/page">
</head>
```

- **Canonical URLs** help avoid duplicate content in crawl results
- **Descriptive titles** appear in the `metadata.title` field of crawl results

## Optimizing for JSON Extraction

When crawlers use `formats: ["json"]` with `jsonOptions`, the AI extracts structured data from your page content. To improve extraction accuracy:

- Use consistent page layouts across similar content (e.g., all product pages share the same structure)
- Put key data in visible text, not in data attributes or hidden elements
- Use schema.org markup (`<script type="application/ld+json">`) — while the crawler doesn't parse it directly, consistent structured data in the page helps AI extraction
- Label data clearly (e.g., "Price: $29.99" rather than just "$29.99" in a random `<span>`)

## Checklist

For site owners wanting to maximize crawlability:

- [ ] `robots.txt` allows the crawler (not blocking with broad `Disallow` rules)
- [ ] `Sitemap:` directive in `robots.txt` pointing to a valid sitemap
- [ ] XML sitemap with accurate `<lastmod>` dates
- [ ] WAF skip rule created if using Bot Management/WAF/Turnstile
- [ ] Semantic HTML structure for clean markdown conversion
- [ ] Key content is in the HTML (not only rendered client-side via JS)
- [ ] No critical content behind Turnstile challenges or login walls (unless using `authenticate` parameter)
- [ ] Consistent page layouts for AI JSON extraction
