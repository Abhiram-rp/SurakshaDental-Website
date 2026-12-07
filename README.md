# Suraksha Dental Clinic Website

A static website for Suraksha Dental Clinic in Bengaluru. The project uses plain HTML, CSS, and JavaScript; it has no package manager, build step, or server-side application.

## Preview the site

Open `index.html` in a browser, or serve this folder with any static web server. Keep the `assets/` and `images/` folders alongside the HTML files so their styles, scripts, and photos load correctly. Google Fonts and the embedded Google Map require an internet connection.

## Pages

- `index.html` — Home page. Its `SITE_CONFIG` object contains clinic details and most home page content; inline JavaScript renders the sections, header, and footer.
- `service-*.html` — Eight individual service pages. Their content is written in each HTML file.
- `assets/site.css` — Shared styles for service pages.
- `assets/site.js` — Shared header, footer, interactions, and structured data for service pages.
- `images/` — Clinic, staff, and service photos.

## Interactions and links

The site includes a responsive navigation menu, scroll progress indicator, reveal animations, expandable FAQs, and photo lightboxes. Phone links use `tel:`. The home page embeds a Google Map and links to Google reviews and Instagram.

Some shared clinic details are maintained in both `index.html` and `assets/site.js`. When updating these details, check both locations so the home page and service pages stay consistent. External links left unset are intentionally disabled by the site scripts.

## Visual system

The site uses Lora for headings and Nunito Sans for body text, with colors and layout rules defined in the home page's inline stylesheet and in `assets/site.css` for service pages.

## SEO domain migration

Current live hostname: https://surakshadental.netlify.app/. When you buy a custom domain, search the project for SEO DOMAIN MIGRATION and replace the hostname in each page canonical and og:url tags, robots.txt, and every sitemap URL. Then submit the updated sitemap in Google Search Console.
