# owentsebe.com

Personal site for Owen Tsebe — credit-risk and quantitative modelling work.

Static HTML, CSS and a little JavaScript. No build step, no framework, no trackers.

## Structure

```
index.html               the whole site
assets/owen-tsebe-cv.pdf CV served from the site
```

## Local preview

```bash
python3 -m http.server 8811
# open http://127.0.0.1:8811/
```

## Deploy

GitHub Pages serves `main` from the repository root. To point a custom domain at
it, add the domain as a `CNAME` file and set the DNS records at the registrar.
