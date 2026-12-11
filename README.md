# Bright website

One-page site for Bright. Plain HTML and CSS with no build step. It is published with GitHub Pages: every push to `main` runs `.github/workflows/deploy.yml`, which uploads `index.html`, `style.css` and `assets/` as the live site.

This README is written so that a person, or an AI agent working for them, can take the site from "code in a repo" to "live on Bright's domain". Follow the parts in order.

- Repo: `https://github.com/don2504/website`
- Address before a custom domain is set: `https://don2504.github.io/website/`

## Current status

- The code is on `main` and the deploy workflow is in place.
- GitHub Pages is **not enabled yet**, so the first deploy runs failed with "Ensure GitHub Pages has been enabled". Part 1 fixes that.
- No custom domain is connected yet. Parts 2 and 3 cover that.

## Part 1: Turn on GitHub Pages (one time, needs repo admin)

Only an admin of the repo can do this. Write access is not enough.

1. Open `https://github.com/don2504/website/settings/pages`.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**. Do not choose "Deploy from a branch".
3. Open the **Actions** tab, choose **Deploy to GitHub Pages**, and click **Run workflow** on `main` (or re-run the latest failed run).
4. When the run turns green, the site is live at `https://don2504.github.io/website/`. Open it and check the page loads with its images.

For an AI agent with the GitHub CLI (`gh`) signed in as a repo admin, the same thing is:

```sh
gh api -X POST repos/don2504/website/pages -f build_type=workflow
gh workflow run "Deploy to GitHub Pages" -R don2504/website --ref main
gh run watch -R don2504/website
```

## Part 2: Decide the address

Pick one before touching DNS:

| Option | Example | When to use it |
|---|---|---|
| A subdomain | `new.bright.edu.vn` | Safest. The existing site keeps running while this one is reviewed. |
| The main domain | `www.bright.edu.vn` and `bright.edu.vn` | When this site is ready to replace the existing one. |

**Important:** `bright.edu.vn` currently serves the existing Bright website from another host. Changing the DNS records for `bright.edu.vn` or `www` takes that site offline and puts this one in its place. Only do it when the team has decided to switch, and note the old record values first so the change can be undone.

## Part 3: Connect the domain

### 3a. Verify the domain with GitHub (recommended)

This stops anyone else from claiming the domain on GitHub Pages.

1. On GitHub, open **Settings** for the account that owns the repo, then **Pages**, then **Add a domain**.
2. Enter `bright.edu.vn`. GitHub shows a TXT record, with a name like `_github-pages-challenge-don2504` and a code as the value.
3. Add that TXT record at the DNS provider, wait a few minutes, then click **Verify**.

### 3b. Add the DNS records

Add these at whoever manages DNS for `bright.edu.vn` (the domain registrar or a DNS service). Use the block that matches the choice from Part 2.

**For a subdomain** such as `new.bright.edu.vn`:

| Type | Name (host) | Value |
|---|---|---|
| CNAME | `new` | `don2504.github.io` |

**For the main domain** (`www.bright.edu.vn` plus `bright.edu.vn`):

| Type | Name (host) | Value |
|---|---|---|
| CNAME | `www` | `don2504.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA (optional, IPv6) | `@` | `2606:50c0:8000::153` |
| AAAA (optional, IPv6) | `@` | `2606:50c0:8001::153` |
| AAAA (optional, IPv6) | `@` | `2606:50c0:8002::153` |
| AAAA (optional, IPv6) | `@` | `2606:50c0:8003::153` |

Notes for the DNS records:

- The CNAME value is always `don2504.github.io`, without `/website` and without `https://`.
- `@` means the bare domain, `bright.edu.vn`. Some providers want the field left empty instead.
- Remove any old A, AAAA or CNAME records on the same names, otherwise the old and new sites will conflict.
- Leave MX and other email records alone. They are not part of this change, and removing them breaks email.
- If the DNS provider has a proxy option (for example Cloudflare's orange cloud), switch it to "DNS only" until HTTPS is working.
- These IP addresses are GitHub's published Pages addresses. Check them against GitHub's "Managing a custom domain for your GitHub Pages site" help page before saving, in case they have changed.

### 3c. Tell GitHub Pages about the domain

1. Open `https://github.com/don2504/website/settings/pages`.
2. Under **Custom domain**, enter the address (for the main domain, enter `www.bright.edu.vn`) and click **Save**.
3. Wait for the DNS check to pass. It usually takes minutes, but can take up to 24 hours.
4. Tick **Enforce HTTPS** once it becomes available. The certificate can take up to an hour to be issued.

When `www.bright.edu.vn` is the custom domain and the A records are in place, GitHub redirects `bright.edu.vn` to `www.bright.edu.vn` automatically.

Because this site deploys through GitHub Actions, the custom domain is stored in the repo settings. A `CNAME` file in the repo is not needed.

### 3d. Check it worked

```sh
dig +short www.bright.edu.vn     # should end in don2504.github.io and GitHub's IPs
dig +short bright.edu.vn         # should list the four 185.199.x.153 addresses
curl -I https://www.bright.edu.vn   # should return HTTP 200
```

Then open the address in a browser and check for the padlock.

## Updating the site later

1. Edit `index.html` or `style.css`, or replace files in `assets/`.
2. Commit and push to `main`.
3. The **Deploy to GitHub Pages** workflow runs by itself. The change is live a minute or two after it turns green.

## If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Workflow fails with "Ensure GitHub Pages has been enabled" | Part 1 not done | Set Source to GitHub Actions, then re-run the workflow |
| 404 at the `github.io` address | No successful deploy yet | Check the Actions tab for a green run |
| "Domain's DNS record could not be retrieved" | DNS not saved or not spread yet | Re-check the records in 3b, then wait and click **Check again** |
| "Domain is already taken" | The domain is attached to another GitHub Pages site | Remove it there, or verify the domain (3a) |
| Browser warns "Not secure" | Certificate not issued yet | Wait up to an hour, then tick **Enforce HTTPS** |
| The old site still shows | Old DNS records remain, or DNS is cached | Remove the old records and wait for the old record's TTL to pass |

## Preview locally

Open `index.html` in a browser, or:

```sh
python3 -m http.server 8090   # http://localhost:8090
```

## Where things are

| | |
|---|---|
| `index.html` | all the content, plus the small scripts for the animations |
| `style.css` | all the styling; brand colours and fonts are variables at the top |
| `assets/` | photos, textures, logo and mascot |
| `.github/workflows/deploy.yml` | the publish step |

## Assets

Logo, turtle faces and poses, colours and grain textures come from the Bright branding folder (kept out of git, see `.gitignore`).

Still to replace: `assets/photo-*.jpg`, `assets/team-claire.jpg` and `assets/team-don.jpg` were cropped from the mockup video, so swap in the original photos under the same file names when you have them. `assets/team-sophie.jpg` comes from the team page on bright.edu.vn.

Headings use Fredoka from Google Fonts, the freely available sibling of the brand typeface Freude (which is not on Google Fonts). If a licensed Freude web font is added later, load it with `@font-face`; it is already first in `--display` in `style.css`.
