# Hosting and domain

The site is plain static files: `index.html`, `assets/`, plus the CV source in `cv/`.
Any static host works. Nothing needs building.

## Recommended: Netlify

1. Create an account at netlify.com (GitHub login is fastest).
2. **Add new site → Import an existing project → GitHub → `ok-oj/personal-site`.**
   Build command: leave empty. Publish directory: `.` (already set in `netlify.toml`).
3. Netlify gives you `<name>.netlify.app` immediately, with HTTPS.
4. **Domain management → Add a domain →** enter the domain you bought, then follow the
   DNS records Netlify shows (usually a CNAME to `<site>.netlify.app` for `www`, and
   either Netlify DNS or four A records for the apex).
5. Once DNS resolves, enable **HTTPS → Verify DNS configuration** and let it issue the
   Let's Encrypt certificate. Turn on "Force HTTPS".

## Alternative: Vercel

Same idea: import the repo, framework preset "Other", no build command, output
directory `.`. `vercel.json` already sets the security headers.

## Alternative: Cloudflare Pages

Connect the repo, no build command, output directory `/`. Cheapest option if the
domain is registered through Cloudflare Registrar (sold at wholesale cost).

## DNS records (apex + www)

Most hosts want these two things:

| Type | Name | Value |
| --- | --- | --- |
| CNAME | `www` | the host's target, e.g. `<site>.netlify.app` |
| A / ALIAS | `@` | the host's apex IPs, or an ALIAS to the same target |

`www` should redirect to the apex (or the other way round — pick one and keep it
consistent with the canonical URL in `index.html`).

## After the domain is live

- Update `<link rel="canonical">` and the `og:url` tags in `index.html` to the real domain.
- Replace the redirect host in `netlify.toml` if the domain is not `owentsebe.com`.
- Add a `CNAME` file only if you go back to GitHub Pages.
- Keep the GitHub Pages deployment or delete it — two live copies of the same page
  split search signals. One host, one canonical URL.
