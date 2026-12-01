# shamharri.github.io

My portfolio site: projects and write-ups on quantitative research, machine learning, AI engineering and scalable computing.

Built with [Quarto](https://quarto.org/) and published to GitHub Pages at **https://shamharri.github.io**. Full file-by-file reference: [REPO_GUIDE.md](REPO_GUIDE.md). The design and build scripts are adapted from [steveya.github.io](https://github.com/steveya/steveya.github.io) (MIT licence, see `LICENSE`). The site is **undated**: posts have no `date:` and no dates are shown anywhere.

---

## Quick start

```bash
quarto preview          # live local preview, updates on save (shows drafts too)
git add -A
git commit -m "New post: <name>"
git push                # GitHub builds and publishes the site in ~1–2 min
```

You don't need to run `quarto render` before pushing. GitHub Actions builds the site for you.

---

## One-off setup

1. **Install Quarto** from quarto.org (if `quarto` isn't found in Git Bash, add it to your PATH):
   ```bash
   echo 'export PATH="$PATH:$LOCALAPPDATA/Programs/Quarto/bin"' >> ~/.bashrc
   ```
2. **Python + PyYAML** (used by the index script):
   ```bash
   pip install PyYAML
   ```
3. **GitHub Pages:** repo **Settings → Pages → Source: GitHub Actions**.

---

## Files you'll actually touch

| What you're doing | File |
|---|---|
| Writing a post | `posts/<slug>/index.qmd` or `posts/<slug>/index.ipynb` (plus its images) |
| Starting a new project | `data/projects.yml` |
| Citing a paper | `references.bib` |
| Updating your bio or CV | `pages/about.qmd` and `assets/cv.pdf` |
| Changing the home page intro | `index.qmd` (the text under the front matter) |
| Changing category order | `CATEGORY_ORDER` at the top of `scripts/generate_indexes.py` |

**Never edit** `pages/series.qmd`, `notes.qmd`, `projects.qmd` or `categories.qmd`. They're rebuilt automatically on every preview or render.

For what every file in the repo does (Quarto, PyYAML, `.nojekyll`, `.gitattributes`, the workflow and so on), see **[REPO_GUIDE.md](REPO_GUIDE.md)**.

---

## Post front matter

Every post starts with a block like this. **Never add `date:`.**

```yaml
---
title: "Crypto Signal Engine"
description: "One sentence shown under the title in lists."
categories: [Machine Learning, Quantitative Research]
content-type: note            # note = standalone post, series = part of a series
project-ids: [crypto-signal-engine]   # optional: show under a project on the Projects page
order: 10                     # optional: lower = higher on the home page (default 999)
draft: true                   # optional: hide from the live site
---
```

**Series posts** need three extra fields:

```yaml
content-type: series
series-id: crypto-trend-research      # same for every part; slug-style
series-title: "Crypto Trend Research" # heading on the Series page
series-part: 2                        # must be unique within the series
```

If `series-id` matches a project `id` in `data/projects.yml`, the series is listed under that project automatically.

**Categories:** keep a small fixed set so the Categories page stays tidy, for example *Quantitative Research, Machine Learning, AI Engineering, PySpark*. To control their order, edit `CATEGORY_ORDER` at the top of `scripts/generate_indexes.py`.

---

## Workflow: adding a post

### A. Write-up in Markdown (`.qmd`), best for explanations, guides and PySpark posts

1. Create `posts/<slug>/index.qmd`, e.g. `posts/pyspark-skew-joins/index.qmd`.
2. Add the front matter and write. A good structure is **Problem → Approach → Results → What I'd do next**.
3. Put charts in the same folder and reference them: `![Equity curve](equity.png)`.
4. `quarto preview` to check it.
5. Commit and push.

Code blocks in `.qmd` posts are **shown, not run** (`execute: enabled: false`), so paste in results or images.

### B. Research notebook (`.ipynb`), best for backtests and model work

1. Create a starter notebook (it goes in `drafts/`, which is never published):
   ```bash
   python scripts/new_post_from_notebook.py --slug crypto-trend-research-3 \
     --title "Crypto Trend Research (Part 3: Costs)" \
     --categories "Quantitative Research" \
     --description "Does the edge survive fees and slippage?"
   ```
2. Do the research in `drafts/<slug>.ipynb`. The first cell holds the front matter, so add `content-type`, `series-*` etc. there.
3. When it's ready: **run all cells and save**, so the outputs (tables, charts) are stored in the notebook.
4. Copy it to `posts/<slug>/index.ipynb`. The site shows the **saved outputs** and doesn't re-run your code, so data files and API keys never need to be in the repo.
5. `quarto preview` to check, then commit and push.

To make charts and tables match the site, add this at the top of the notebook:

```python
import sys; sys.path.insert(0, "../..")   # lets the notebook find blog_styles from posts/<slug>/
from blog_styles import apply_blog_plot_style, inject_blog_table_css, style_results_table
apply_blog_plot_style()
inject_blog_table_css()
# display(style_results_table(results_df, precision=4))
```

(Alternative: `scripts/preview_notebook_post.sh drafts/<slug>.ipynb <slug>` converts the notebook into `posts/<slug>/index.qmd` instead. This keeps your text and code but drops outputs, so it suits notebooks without results.)

### C. A new multi-part series

1. Optional: add the series as a project in `data/projects.yml`, with `id` equal to the `series-id`.
2. Name the folders `<series-id>-1`, `<series-id>-2`, … and give each post the series fields above.
3. The Series page updates itself.

### D. A new long-running project

Add an entry to `data/projects.yml` (`id`, `title`, `order`, `status: active|wip`, `summary`, optional `repo_links`), then tag posts with `project-ids: [<id>]`.

---

## Keeping things private

| Situation | What to do |
|---|---|
| Nearly ready, fine for the text to sit in the public repo | `draft: true` in front matter. It shows in `quarto preview` and is never published or listed. |
| Work in progress notebook | Keep it in `drafts/`. Quarto ignores it, but it **is** pushed to GitHub. |
| Genuinely private (employer-related, personal notes) | Put it in `private/`, which is in `.gitignore` and **never pushed**. Back it up elsewhere. |
| API keys, credentials | `.env` file, also git-ignored. Never in a notebook cell. |

The repo is public. Anything committed, drafts included, can be read on GitHub. Keep employer code, client names and data out of it entirely.

---

## Publishing and troubleshooting

- **Publish:** push to `main`. Watch progress in the repo's **Actions** tab. A green tick means it's live.
- **Build failed (red cross):** open the run and look for lines starting `WARN`. The build deliberately fails on any warning. Common causes:
  - a series post missing `series-id`, `series-title` or `series-part`, or two parts with the same number
  - a post with no `categories`
  - a `project-ids` value that isn't in `data/projects.yml`
  - a broken link or missing image
- **Same errors locally:** run `quarto render` and read the output before pushing.
- **Site not updating:** hard refresh with `Ctrl + F5`.

---

## Changing the look

- Colours, fonts and spacing: `styles.css` (main colours: accent `#8B4513`, hover `#A55233`, background `#FDFCF9`, text `#292524`).
- Menu items: `_includes/nav.html`.
- Site title, footer and URL: `_quarto.yml`.
- Turn off numbered headings in posts: set `number-sections: false` in `_quarto.yml`.
