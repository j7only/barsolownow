# barsolownow.com

Coming-soon page for Bar So Low Now, an over-40 coed soccer team.

## Files
- `index.html` – the page
- `favicon.svg` – browser tab icon
- `logo-mark.svg` – logo icon (bar + ball)
- `CNAME` – tells GitHub Pages to serve the site at barsolownow.com

## Before publishing
Edit `index.html` and replace `[SEASON START DATE]`, `[FIELD, CITY]` and `[YOUR EMAIL]`.

## Hosting on GitHub Pages
1. Upload all these files to the root of a GitHub repository.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. At your domain registrar, add the DNS records GitHub shows on that page
   (A records for the bare domain, CNAME for `www` pointing to `<your-username>.github.io`).
4. Once the domain is verified, tick "Enforce HTTPS".
