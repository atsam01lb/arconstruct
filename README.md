# Arconstruct: coming soon page

Static coming soon page for Arconstruct Building Contracting L.L.C.
Built by Colart Digital Marketing Agency. No build step, no dependencies.

## Structure

```
index.html          page
css/style.css       styles (brand colours are variables at the top)
assets/             logo, wordmark, favicons, social share image
CNAME               custom domain for GitHub Pages
robots.txt          blocks search engines while on the agency subdomain
404.html            sends unknown URLs back to the home page
.nojekyll           tells GitHub Pages to serve files as they are
```

## Deploy on GitHub Pages

1. Create a repository and push these files to the `main` branch.
2. Repository **Settings > Pages**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. At the DNS provider for `colartdigitalmarketingagency.com`, add a **CNAME** record:
   `arconstruct` -> `<github-username>.github.io`
4. Back in Pages settings, confirm the custom domain `arconstruct.colartdigitalmarketingagency.com` and tick **Enforce HTTPS**.

## Before going live on the final domain

- Update the domain in `CNAME` and in the `og:image` URL in `index.html`.
- Remove the `noindex` meta tag in `index.html` and replace `robots.txt` with `User-agent: *` / `Allow: /`.
- Add contact details: there is a commented block in `index.html` under the message.

## Brand colours (from the logo)

| Name     | Hex       |
|----------|-----------|
| Charcoal | `#3B3B3B` |
| Gold     | `#E2A900` |
| Off-white| `#F7F7F7` |
