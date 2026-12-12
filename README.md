# Bright website v1.9 (Webflow)

A saved copy of the Bright Consulting website as it was built in Webflow and served at
https://www.bright.edu.vn until 11 December 2026, when the domain moved to the GitHub Pages site (v2.0, on `main`).

Captured on 12 December 2026 straight from Webflow's servers (Webflow last published the site on 6 August 2026).
All images, stylesheets, scripts and the privacy policy PDF were downloaded into `assets/`,
and links were rewritten so the copy works on its own, without Webflow.

| Page | File |
|---|---|
| Home | `index.html` |
| Our services | `our-services.html` |
| Our work | `our-work.html` |
| Our team | `our-team.html` |
| Contact | `contact.html` |
| Not found | `404.html` |

Not kept: Webflow-only features such as its contact form handling and Google Analytics,
which need Webflow's servers. Fonts still load from Google Fonts.

## View it

Open `index.html` in a browser, or run `python3 -m http.server 8090` here and open http://localhost:8090.

## Put it back live

This branch has no deploy workflow. To serve it again, copy these files onto `main`
in place of `index.html`, `style.css` and `assets/` (keep `.github/`) and push, or point the DNS back
to Webflow using the old records in the v1.9 release notes.
