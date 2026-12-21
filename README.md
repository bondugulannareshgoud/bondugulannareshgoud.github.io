# Naresh Goud Bondugula | Portfolio

Personal portfolio website (static HTML/CSS/JS, no build step).

## Before you deploy

Everything is already set up: the LinkedIn and email buttons are linked, and your resume is included as `Naresh_Goud_Resume.pdf` (the "Download résumé" button points to it). Your photo is `photo.jpg`.

The share-preview tags in `index.html` (`og:url`, `og:image`, `canonical`) assume your site is `https://bondugulannareshgoud.github.io/`. If your repo or URL is different, search for that address in `index.html` and replace it. `og-image.jpg` is the preview card shown when you share the link on LinkedIn or WhatsApp.

Optional: remove the "Open to new opportunities" badge in the hero of `index.html` if it doesn't apply.

To update your resume later, replace `Naresh_Goud_Resume.pdf` with the new file (keep the same name).

## Deploy to GitHub Pages

### Option A: your main site at `https://<username>.github.io`

1. On GitHub, create a **public** repository named exactly `<username>.github.io`.
2. Upload `index.html`, `photo.jpg`, `og-image.jpg`, `Naresh_Goud_Resume.pdf` and `README.md` (or push them with git, see below).
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. Wait a minute or two. Your site will be live at `https://<username>.github.io`.

### Option B: a project site at `https://<username>.github.io/portfolio`

Same steps, but name the repository `portfolio` (or anything you like).

### Using git from the command line

```bash
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

## Visitor analytics (optional, free)

1. Sign up at goatcounter.com and choose a site code (for example `naresh`).
2. In `index.html`, find `const GOATCOUNTER_CODE=''` and put your code between the quotes: `const GOATCOUNTER_CODE='naresh'`.
3. Commit and push. Visits will show on your GoatCounter dashboard. It uses no cookies.

## Updating

Edit `index.html`, commit and push. GitHub Pages redeploys automatically.

## Custom domain (optional)

In **Settings → Pages → Custom domain**, enter your domain and add the DNS records GitHub shows you.
