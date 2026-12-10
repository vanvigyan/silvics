# Silvics of syllabus species (SFB 111, Units 4–5)

A static website for GitHub Pages: a dashboard (`index.html`), four topic pages
(classification, taxonomy, silvics, references) and one page per species in `species/`.
Every page has a comment section.

## 1. Publish on GitHub Pages

1. Create a new public repository on GitHub, e.g. `silvics`.
2. Upload everything in this folder (keep the `assets/` and `species/` folders and the
   `.nojekyll` file) to the repository root.
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/silvics/`.
5. Open `assets/config.js` and set `siteUrl` to that address (no trailing slash).

## 2. Switch on comments (choose one)

### Option A — Disqus (Google, Facebook, X/Twitter or Disqus sign-in; guests optional)

1. Sign up at https://disqus.com and choose **"I want to install Disqus on my site"**.
2. Give the site a name; Disqus suggests a **shortname** (e.g. `iof-silvics`). Pick the free Basic plan.
3. Choose **Universal Code** as the platform (no further code needed; this site already contains it).
4. In `assets/config.js` set `provider: "disqus"` and `disqusShortname: "iof-silvics"`.
5. In the Disqus admin (**Settings → Community**) set moderation as you prefer, e.g. require
   approval of first comments, and decide whether guests may comment without signing in.
6. In **Settings → Advanced → Trusted Domains** add `<your-username>.github.io`.

Note: the free Disqus plan shows advertisements in the comment area; a paid plan removes them.

### Option B — giscus (GitHub sign-in only; no ads)

1. In the repository: **Settings → General → Features → Discussions** (tick it).
2. Install the giscus app on that repository: https://github.com/apps/giscus
3. Open https://giscus.app, enter `<your-username>/silvics`, pick a Discussion category
   (e.g. "Announcements" or a new "Comments" category) and copy the values shown for
   `data-repo`, `data-repo-id`, `data-category`, `data-category-id`.
4. In `assets/config.js` set `provider: "giscus"` and fill the `giscus` block.

Each page has a fixed comment-thread id (`home`, `classification`, `species-sal`, …),
so threads stay attached to the right page even if you move the site.

## 3. Editing content

The pages are generated from `src/data.py` with `src/build.py` (Python 3, no extra packages):

```
cd src
python3 build.py      # rewrites the pages in the repository root
```

To correct a species, edit its row in `src/data.py` and rebuild; or edit the HTML in `species/` directly
for a one-off change.
