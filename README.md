# x7wv e-Portfolio

My school e-portfolio: schoolwork, reflections, skills and goals. One self-contained `index.html`, no build step.

## Deploy to Cloudflare Pages

**Direct upload (easiest)**
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Upload assets.
2. Name the project, then drag in this folder (or just `index.html`).
3. Deploy. Your site is live at `your-project.pages.dev`.

**From a Git repo**
1. Push this folder to a GitHub repo.
2. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Framework preset: None. Build command: leave empty. Build output directory: `/`.
4. Save and deploy. Every push redeploys.

## Editing the site

1. Open your live site with `#edit` on the end, e.g. `https://your-project.pages.dev/#edit`.
2. Click **Edit portfolio**, change whatever you want, add pieces, upload images.
3. Click **Download index.html**.
4. Replace the old `index.html` with the new one (upload a new deployment, or commit it to the repo).

Visitors without `#edit` never see the editor. Your unsaved edits are kept in your browser until you download.

Images you upload in the editor are shrunk and stored inside `index.html`, so keep them to a handful. For lots of images, put them in an `images/` folder next to `index.html`.
