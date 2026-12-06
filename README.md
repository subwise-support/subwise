# Subwise website

Static marketing, support and legal pages for the Subwise iOS app. Plain HTML, CSS and JavaScript: no build step, no frameworks, no external fonts, CDNs or trackers.

## Structure

```
website/
├── index.html        Landing page (hero, problem, features, how it works, pricing, privacy, FAQ)
├── support.html      Support: contact, notifications, restore, refunds, data, FAQ
├── privacy.html      Privacy Policy
├── terms.html        Terms of Use (EULA-style, consistent with Apple's Standard EULA)
├── 404.html          Not-found page (GitHub Pages serves it automatically)
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/style.css Shared styles (dark theme, responsive, print styles for legal pages)
    ├── js/main.js    Progressive enhancement only (mobile nav, TOC highlight, smooth scroll, year)
    └── img/          app-icon-512.png, apple-touch-icon.png (180), favicon-32.png
```

All links are relative, so the site works from `file://`, from a domain root, or from a subfolder (for example `username.github.io/subwise/`).

## Preview locally

```sh
cd website
python3 -m http.server 8000
# open http://localhost:8000
```

## Placeholders to replace before publishing

Search for `TODO` in the folder to find each one.

| Placeholder | Where |
| --- | --- |
| App Store URL (`href="#"` on the "Download on the App Store" buttons) | `index.html` (hero and bottom call to action). Consider swapping the button for Apple's official badge artwork. |
| `support@example.com` | `privacy.html`, `terms.html`, `support.html` |
| `[Developer Name]` (developer or legal entity) | `privacy.html`, `terms.html` |
| `[Country]` (where you are based; governing law in the Terms) | `privacy.html`, `terms.html` |
| `https://example.com` (real domain) | `<link rel="canonical">` and `og:` tags in every page except `404.html`, `robots.txt`, `sitemap.xml` |

If you change what the app does with data (for example adding analytics, crash reporting, sync or a new network request), update `privacy.html`, its "Last updated" date, and the App Store privacy label.

## URLs to use

Replace `https://example.com` with your domain.

**In the app (paywall and Settings links)**
- Privacy Policy: `https://example.com/privacy.html`
- Terms of Use: `https://example.com/terms.html`

**In App Store Connect**
- Privacy Policy URL: `https://example.com/privacy.html`
- Support URL: `https://example.com/support.html`
- Marketing URL: `https://example.com/`
- Because the Terms page is a custom EULA-style page, you can either keep Apple's Standard EULA in App Store Connect and link `terms.html` from the app description, or add it as a custom license agreement. Either way, apps with in-app purchases should show a link to the Terms of Use on the paywall.

## Notes

- `404.html` uses relative links. On GitHub Pages it is served for any missing path; links work as expected for missing pages at the site root. For deeply nested missing paths, the stylesheet may not load. If that matters, change the asset and nav links in `404.html` to absolute paths once the final domain or subfolder is known.
- The site uses no cookies, so no cookie banner is needed.
