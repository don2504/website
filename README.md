# Bright

One-page site for Bright. Plain HTML and CSS, no build step. Published to GitHub Pages on every push to `main` (same set-up as emanuele.co: Settings → Pages → Source: GitHub Actions).

## Preview locally

Open `index.html` in a browser, or:

```sh
python3 -m http.server 8090   # http://localhost:8090
```

## Where things are

| | |
|---|---|
| `index.html` | all the content |
| `style.css` | all the styling; brand colours and fonts are variables at the top |
| `assets/` | photos, textures, logo and mascot |

## Assets

Logo, turtle faces and poses, colours and grain textures come from the Bright branding folder (kept out of git, see `.gitignore`).

Still to replace: `assets/photo-*.jpg` and `assets/team-*.jpg` were cropped from the mockup video, so swap in the original photos under the same file names when you have them.

Headings use Fredoka from Google Fonts, the freely available sibling of the brand typeface Freude (which is not on Google Fonts). If a licensed Freude web font is added later, load it with `@font-face`; it is already first in `--display` in `style.css`.
