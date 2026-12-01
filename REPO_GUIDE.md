# Repo Guide: what everything is and why it's here

This is the detailed reference for the repo. For the day-to-day "how do I add a post" steps, see `README.md`. This guide explains **what each tool is, what each file does, and how they fit together**, in plain language.

---

## Contents

1. [The big picture](#1-the-big-picture)
2. [The tools](#2-the-tools)
3. [Every file and folder](#3-every-file-and-folder)
4. [Folders that appear on your machine but aren't committed](#4-folders-that-appear-on-your-machine-but-arent-committed)
5. [What happens when you run `quarto preview`](#5-what-happens-when-you-run-quarto-preview)
6. [What happens when you `git push`](#6-what-happens-when-you-git-push)
7. [Front matter fields reference](#7-front-matter-fields-reference)
8. [Glossary](#8-glossary)

---

## 1. The big picture

You write posts as **Markdown files** (`.qmd`) or **Jupyter notebooks** (`.ipynb`). **Quarto** turns them into a website of plain HTML pages. **GitHub Actions** runs Quarto for you every time you push, and **GitHub Pages** hosts the result at `https://shamharri.github.io`.

```
  You write                Quarto builds               GitHub hosts
 ─────────────            ───────────────             ──────────────
 posts/*.qmd     ──►   python script makes   ──►   docs/ (HTML site)  ──►  shamharri.github.io
 posts/*.ipynb         the index pages, then
 pages/*.qmd           Quarto converts every
                       page to HTML
```

There's no server, database or login. The finished site is just a folder of static files (HTML, CSS, JavaScript and images) that any browser can open.

---

## 2. The tools

### Quarto
An open-source publishing tool. It reads Markdown and notebooks and outputs HTML (or PDF, Word, slides…). Under the hood it uses **Pandoc** to do the conversion and adds website features on top: navigation, listings (auto-generated lists of posts), search, contents sidebars, code highlighting, maths and citations.

Commands you'll use:

| Command | What it does |
|---|---|
| `quarto preview` | Builds the site and opens it in your browser. Rebuilds automatically every time you save a file. Shows drafts. |
| `quarto render` | Builds the whole site once into `docs/`. Doesn't open a browser. Leaves drafts out. |
| `quarto render posts/<slug>/index.qmd` | Builds just one post. Quicker when checking a single page. |
| `quarto convert x.ipynb --output y.qmd` | Converts a notebook to a `.qmd` file (used by `preview_notebook_post.sh`). |
| `quarto --version` | Checks Quarto is installed. |

### Pandoc
The document converter Quarto runs underneath. You never call it directly. It's what turns `## Heading` into `<h2>Heading</h2>`, handles citations, and so on.

### Markdown / `.qmd`
Markdown is plain text with simple formatting (`## heading`, `**bold**`, `- bullet`, `` `code` ``). A `.qmd` ("Quarto Markdown") file is Markdown plus a YAML front matter block at the top and optional code blocks.

### YAML
A simple settings format made of `key: value` pairs, with indentation for nesting and `- item` for lists. Used for `_quarto.yml`, `data/projects.yml`, the workflow file, and the **front matter** block (between `---` lines) at the top of every post.

```yaml
title: "My Post"            # text
categories: [ML, PySpark]   # a list
draft: true                 # true/false
```

Indentation matters in YAML, and tabs aren't allowed, only spaces.

### Python and PyYAML
- **Python** runs `scripts/generate_indexes.py` before every build.
- **PyYAML** is a Python library for reading YAML. The script uses it to read each post's front matter and `data/projects.yml`. If PyYAML isn't installed, the script falls back to a basic built-in YAML reader, but PyYAML is more reliable, so install it (`pip install PyYAML`).

### Jupyter notebooks (`.ipynb`)
A notebook stores code cells, Markdown cells and the **saved outputs** of each cell (printed text, tables, charts). Quarto can publish a notebook directly as a post. This site is set to **not run code** (`execute: enabled: false`), so it shows whatever outputs were saved in the notebook when you last ran it.

### Git and GitHub
- **Git** tracks changes to the files on your machine (`git add`, `git commit`).
- **GitHub** stores a copy online (`git push`).
- **GitHub Pages** is GitHub's free static web hosting. A repo named `<username>.github.io` is served at `https://<username>.github.io`.
- **GitHub Actions** is GitHub's automation. A workflow file in `.github/workflows/` tells GitHub to start a fresh Linux machine on every push, install Quarto and Python, build the site, and hand the result to Pages.

### Jekyll
GitHub Pages' **own** built-in site builder (written in Ruby). This repo doesn't use it, because Quarto does the building. See `.nojekyll` below for why that matters.

### KaTeX
A JavaScript library that draws maths written in LaTeX. Write `$\sigma^2$` inline or `$$ E[r] = \mu $$` as a block, and KaTeX renders it in the browser.

### BibTeX
A standard format for references. Entries live in `references.bib`, and you cite them in a post with `[@key]`. Pandoc formats the citation and adds a References list at the bottom of the post.

---

## 3. Every file and folder

### Root files

#### `_quarto.yml`: the main site settings
Quarto reads this first. It applies to every page unless a page overrides a setting.

```yaml
project:
  type: website              # build a multi-page website (not a single document)
  output-dir: docs           # put the built HTML in docs/
  render:                    # ONLY these files become pages (an allowlist):
    - index.qmd              #   home page
    - pages/*.qmd            #   about, search, and the generated index pages
    - posts/*/index.qmd      #   each Markdown post
    - posts/*/index.ipynb    #   each notebook post
  resources:
    - assets/                # copy assets/ into the site as-is (e.g. your CV PDF)
  pre-render:
    - python scripts/generate_indexes.py   # run this BEFORE building

website:
  title: "Shamari Harrison"  # site name, used in browser tabs
  site-url: "https://shamharri.github.io"  # full address; used for the sitemap and links
  description: "..."         # summary for search engines and link previews
  page-navigation: true      # "previous / next" links; only takes effect if a sidebar is added
  page-footer:
    center: "© Shamari Harrison"

format:
  html:
    theme: none              # NO built-in theme; styles.css controls the whole look
    css: styles.css          # the stylesheet
    include-before-body: _includes/nav.html   # inserts the top menu on every page
    mainfont / fontsize / fontcolor / linkcolor / backgroundcolor   # base typography
    toc: true                # "On this page" contents list
    toc-location: right
    toc-title: "On this page"
    number-sections: true    # numbers headings 1, 1.1, 2…
    code-copy: true          # copy button on code blocks
    code-fold: show          # code blocks can be collapsed (start open)
    anchor-sections: true    # hover a heading to get a link to it
    smooth-scroll: true      # smooth scrolling when clicking contents links
    html-math-method: katex  # draw maths with KaTeX

execute:
  enabled: false             # never run code when building; show saved outputs
  freeze: auto               # (only matters if execution is ever turned on)
```

The `render:` allowlist is why drafts, workflow notes and the README never end up on the site. Only files matching those patterns are built.

#### `index.qmd`: the home page
Front matter sets the title and a **listing**: Quarto's feature for automatically listing pages. It lists every `posts/*/index.qmd` and `posts/*/index.ipynb`, sorted by `order` then `title`, shows title, description, categories and reading time, and shows 10 per page. The text under the front matter is the welcome line.

#### `styles.css`: the look of the site
Plain CSS (the styling language of the web). Because `theme: none` is set, this file defines everything: the 800px centred column, the serif Charter font, the warm off-white background, brown links, the uppercase menu, how each post appears in lists (title, `#category` tags, description, reading time), code block colour, image sizing and the search box. Section comments in the file label each part.

#### `references.bib`: shared bibliography
BibTeX entries for papers and books you cite. Every post can cite from it because `posts/_metadata.yml` points to it.

#### `requirements-ci.txt`: Python packages for the build server
The list of Python packages GitHub Actions installs before building. It only contains `PyYAML`, the one thing `generate_indexes.py` needs. (CI means "continuous integration": automated builds on every push.)

#### `README.md`
The practical how-to: adding posts, publishing, keeping things private, troubleshooting. Shown on the repo's GitHub page.

#### `REPO_GUIDE.md`
This file. It isn't part of the website.

#### `LICENSE`
The MIT licence the original design and scripts came under. It lets you use, change and publish them freely, on the condition that this licence text stays in the repo. It doesn't appear on the website.

---

### Dotfiles (names starting with `.`)

Files starting with a dot are hidden by default in most file browsers. They configure tools rather than hold content.

#### `.nojekyll`
An **empty file** whose presence tells GitHub Pages: *don't run Jekyll on this site.* Jekyll would otherwise try to process the files, and it ignores files and folders starting with `_` (like Quarto's `site_libs/_...` assets), which can break pages. The site is already built by Quarto, so Jekyll isn't needed. It's harmless and a safety net even with the Actions deploy.

#### `.gitignore`
Lists files Git should **never track or push**:

| Entry | Why |
|---|---|
| `/.quarto/` | Quarto's internal cache, rebuilt automatically. |
| `**/*.quarto_ipynb` | Temporary files Quarto makes while processing notebooks. |
| `/docs/` | The built site. GitHub Actions builds it, so committing it would just add noise. |
| `venv/`, `.venv/` | Your Python virtual environment: thousands of library files, specific to your machine. |
| `**/__pycache__/`, `*.pyc` | Python's compiled-code cache. |
| `.ipynb_checkpoints/` | Jupyter's autosave copies. |
| `.env` | Where API keys and secrets go. **Never pushed.** |
| `private/` | Your truly private notes and work. **Never pushed.** |
| `.DS_Store`, `Thumbs.db` | Junk files Mac and Windows create. |
| `.idea`, `.vscode` (except two settings files) | Editor settings. |

#### `.quartoignore`
Lists files **Quarto** should skip when building (separate from Git). It covers `drafts/`, `posts/**/draft.ipynb`, `posts/**/_draft.ipynb`, notebook checkpoints and `_checks/` folders. It's a second layer of protection, together with the `render:` allowlist, so unfinished work never becomes a page. **These files are still pushed to GitHub** unless they're also in `.gitignore`.

#### `.gitattributes`
Tells Git how to handle **line endings** and **binary files**.
- Windows ends lines with two characters (CRLF), Mac and Linux with one (LF). `* text=auto` lets Git convert automatically so files stay consistent. This is what caused the harmless "LF will be replaced by CRLF" warnings you saw.
- `*.sh text eol=lf`: shell scripts always use LF, otherwise they fail on Linux (e.g. on GitHub Actions).
- `*.bat`/`*.cmd` always use CRLF for Windows.
- `*.png`, `*.jpg`, `*.ico` are marked binary so Git never tries to "fix" line endings inside images, which would corrupt them.

#### `.editorconfig`
Formatting rules that editors such as VS Code (with the EditorConfig extension) follow automatically: UTF-8 text, 2-space indentation, trimming trailing spaces, LF line endings and a newline at the end of each file. Markdown files keep trailing spaces, because two trailing spaces mean a line break in Markdown. It keeps files tidy and consistent.

#### `.github/workflows/deploy.yml`: the automatic build and publish
A **GitHub Actions workflow**. On every push to `main` (except changes to only the README, LICENSE or `.gitignore`), and when started manually from the Actions tab, it:

1. **Checks out** the repo onto a fresh Ubuntu machine.
2. **Installs Python 3.12** and the packages in `requirements-ci.txt`.
3. **Configures Pages.**
4. **Installs Quarto.**
5. **Runs `quarto render`.** This also runs the pre-render script. **If Quarto prints any `WARN` line, the build fails on purpose**, so a broken link or bad front matter never goes live.
6. **Uploads `docs/`** as the site.
7. **Deploys** it to GitHub Pages.

`permissions` gives the workflow just enough access to publish. `concurrency` cancels an older build if you push again before it finishes. This needs **Settings → Pages → Source: GitHub Actions**.

---

### `_includes/`

#### `_includes/nav.html`
The menu at the top of every page: Home, Series, Projects, Categories, About, and Search on the right. It's plain HTML that `_quarto.yml` inserts at the top of each page body. The `site-nav-spacer` element pushes Search to the right. The links start with `/` (site root), which works because the site is served at the root of `shamharri.github.io`.

---

### `pages/`

| File | What it is | Edit it? |
|---|---|---|
| `about.qmd` | Your bio and links (CV, GitHub, LinkedIn). | **Yes** |
| `search.qmd` | Lists every post plus a search box. A small JavaScript snippet filters the list as you type, matching title, description and categories. Pressing Esc clears it. `?q=word` in the URL prefills it. | No |
| `series.qmd` | **Generated.** Each series with its parts in order, plus the project summary if the series is also a project. | **No, it's overwritten** |
| `notes.qmd` | **Generated.** All standalone (`content-type: note`) posts. Not in the menu, but reachable at `/pages/notes.html`. | **No** |
| `projects.qmd` | **Generated.** Each project from `data/projects.yml`, with its links, its series and its related notes. | **No** |
| `categories.qmd` | **Generated.** Every post grouped by category. | **No** |

---

### `posts/`

#### `posts/<slug>/`: one folder per post
The folder name (the "slug") becomes the URL: `posts/crypto-signal-engine/` is published at `/posts/crypto-signal-engine/`. Use lowercase with hyphens. Inside:

- `index.qmd` **or** `index.ipynb`: the post itself (only `index.*` files are published)
- any images or files the post uses, referenced by plain filename: `![Chart](chart.png)`
- optionally `draft.ipynb`: a working notebook that's never published

#### `posts/_metadata.yml`
Settings applied to **every** post (Quarto applies `_metadata.yml` to everything in its folder): the "On this page" contents list on the right, code copy and fold buttons, heading anchors, and `bibliography: ../../references.bib` so all posts can cite from the shared bibliography.

#### Example posts
`crypto-signal-engine` (note, linked to a project, with a citation), `crypto-trend-research-1` and `-2` (a series), `pyspark-skew-joins` (a draft). They're there to copy from. Delete or replace them.

---

### `data/`

#### `data/projects.yml`
Your long-running projects, shown on the Projects page. Each project has:

| Field | Meaning |
|---|---|
| `id` | Unique slug. Posts link to it with `project-ids: [id]`. A series whose `series-id` equals this `id` is linked automatically. |
| `title` | Heading on the Projects page. |
| `order` | Lower numbers appear higher. |
| `status` | `active`, or `wip` (adds "(WIP)" to the heading). |
| `summary` | One or two sentences. |
| `repo_links` | Optional list of links, each with `label`, `text` and `url`. |

---

### `scripts/`

#### `scripts/generate_indexes.py`: builds the index pages
Runs automatically before every `quarto preview` and `quarto render`. Step by step:

1. Reads `data/projects.yml`.
2. Opens every `posts/*/index.qmd` and `posts/*/index.ipynb` (for a notebook, from its first cell) and reads the front matter.
3. Works out each post's type. If `content-type` is missing, a title containing "(Part N" or a slug ending in `-N` is treated as a series post.
4. **Checks for mistakes** and stops the build with a clear error if:
   - a published post has no `categories`
   - a post uses a `project-ids` value that isn't in `projects.yml`
   - a series post is missing `series-id`, `series-title` or `series-part`, or two posts share the same part number
5. Leaves out `draft: true` posts.
6. Writes `pages/series.qmd`, `notes.qmd`, `projects.qmd` and `categories.qmd`.

Things you might edit at the top of the file:
- `CATEGORY_ORDER`: categories listed here appear first on the Categories page, in that order. Others follow alphabetically.

Sorting everywhere is by `order` (default 999) and then title, since there are no dates.

#### `scripts/new_post_from_notebook.py`: starts a new notebook post
```bash
python scripts/new_post_from_notebook.py --slug my-post --title "My Title" \
  --categories "Machine Learning, Crypto" --description "One sentence"
```
Creates `drafts/my-post.ipynb` with front matter in the first cell, an outline (Motivation, Data, Method, Results, Notes) and a scratch code cell. Add `--in-posts` to create `posts/my-post/draft.ipynb` instead. Both locations are skipped by Quarto, so they're never published.

#### `scripts/preview_notebook_post.sh`: turns a notebook into a `.qmd` post
```bash
scripts/preview_notebook_post.sh drafts/my-post.ipynb my-post
```
A Bash script (run it in Git Bash) that converts the notebook to `posts/my-post/index.qmd` and renders that one page. Conversion **keeps text and code but drops saved outputs**, so use it for notebooks without results. For backtests with charts, publish the notebook itself as `index.ipynb` instead (see README).

---

### `blog_styles/`: matching charts and tables
A small Python package you import in notebooks so charts and tables match the site's colours and fonts.

| File | Contents |
|---|---|
| `__init__.py` | Makes the folder importable and lists what's available. |
| `plots.py` | `BLOG_PALETTE` (the site's colours), `apply_blog_plot_style()` (sets matplotlib defaults: off-white background, light grid, no top/right borders, site colours), and `blog_plot_context()` (applies the same style for one `with` block only). |
| `tables.py` | `style_results_table(df, precision=…)` formats a pandas DataFrame neatly. `inject_blog_table_css()` adds matching table CSS to the notebook output. |
| `utils.py` | Ready-made charts: `plot_labeled_heatmap`, `plot_method_comparison` and `plot_empirical_cdf`. |
| `README.md` | Short usage notes. |

From a notebook in `posts/<slug>/`, first add the repo root to Python's path: `import sys; sys.path.insert(0, "../..")`.

---

### `assets/`
Site-wide files, copied into the built site exactly as they are (because of `resources: - assets/`). Examples: `assets/cv.pdf` (linked from About) and `assets/img/` for images used on several pages. Images for a single post belong in that post's folder instead. `.gitkeep` is an empty placeholder, because Git doesn't track empty folders.

---

## 4. Folders that appear on your machine but aren't committed

| Folder | Made by | What it is |
|---|---|---|
| `docs/` | `quarto preview`/`render` | The built website (HTML, CSS, JS, `search.json`, `sitemap.xml`, `site_libs/`). Rebuilt on every build. Ignored by Git. |
| `.quarto/` | Quarto | Internal cache (cross-references, listings, search index). Safe to delete at any time. |
| `drafts/` | `new_post_from_notebook.py` | Your work-in-progress notebooks. **This one is pushed** (it isn't in `.gitignore`), but it's never published as a page. |
| `private/` | You | Genuinely private work. In `.gitignore`, never pushed. |
| `venv/` | You | Your Python environment. In `.gitignore`. |

Inside `docs/` you'll see:
- `site_libs/`: Quarto's JavaScript and CSS for listings, search, code copy and so on
- `listings.json` and `search.json`: data the listing and search features read in the browser
- `sitemap.xml` and `robots.txt`: help search engines find and index the site

---

## 5. What happens when you run `quarto preview`

1. Quarto reads `_quarto.yml`.
2. It runs the **pre-render** step: `python scripts/generate_indexes.py`, which rewrites the four index pages.
3. It builds every file on the `render:` list into HTML in `docs/`:
   - applies `_metadata.yml` settings to posts
   - inserts `_includes/nav.html` at the top of each page
   - links `styles.css`
   - builds listings (home and search pages) from post front matter
   - formats citations from `references.bib`
   - shows saved notebook outputs (no code is run)
   - includes drafts, since this is a preview
4. It starts a local web server, opens your browser, and watches for changes. Save a file and the page reloads.

## 6. What happens when you `git push`

1. GitHub receives your commits.
2. The **Build and Deploy** workflow starts (see the Actions tab).
3. A fresh Linux machine installs Python, PyYAML and Quarto, then runs `quarto render` (pre-render script included). Drafts are left out.
4. Any warning means a red cross and **nothing changes on the live site**, so a broken build can never replace a working one.
5. Otherwise `docs/` is published, and the live site updates within 1–2 minutes.

---

## 7. Front matter fields reference

| Field | Required? | Example | Effect |
|---|---|---|---|
| `title` | Yes | `"Crypto Signal Engine"` | Page heading and title in lists. |
| `description` | Recommended | `"One sentence."` | Shown under the title in lists and used for link previews. |
| `categories` | **Yes** (the build fails without it) | `[Machine Learning, PySpark]` | `#tags` in lists, and grouping on the Categories page. |
| `content-type` | Recommended | `note` / `series` | Which index page the post appears on. Guessed from the title or slug if missing. |
| `series-id` | Series only | `crypto-trend-research` | Groups the parts. Links to the project with the same id. |
| `series-title` | Series only | `"Crypto Trend Research"` | Heading on the Series page. |
| `series-part` | Series only | `2` | Order within the series. Must be unique. |
| `project-ids` | Optional | `[crypto-signal-engine]` | Lists the post under those projects. Each id must exist in `projects.yml`. |
| `order` | Optional | `10` | Position on home, search and category lists (lower = higher, default 999). |
| `draft` | Optional | `true` | Shown in preview, never published or listed. |
| `toc` | Optional | `false` | Hide the "On this page" box for this post. |
| `number-sections` | Optional | `false` | Turn off heading numbers for this post. |
| `bibliography` | Inherited | (set in `_metadata.yml`) | Where citations come from. |
| `date` | **Don't use** | n/a | The site is deliberately undated. |

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **Front matter** | The YAML block between `---` lines at the top of a post. |
| **Slug** | A post's folder name, which becomes part of its URL. |
| **Listing** | Quarto's auto-generated list of pages (the home and search pages). |
| **Pre-render** | A command Quarto runs before building (here, the index script). |
| **Render** | Converting source files into HTML. |
| **Static site** | A site made only of files, with no server code or database. |
| **CI / workflow** | Automated steps GitHub runs on each push. |
| **Artifact** | The bundle of files a workflow hands to the next step (here, the built site). |
| **Resource** | A file Quarto copies into the site unchanged (e.g. a PDF). |
| **LF / CRLF** | Line-ending styles: Linux/Mac versus Windows. |
| **Virtual environment (venv)** | A self-contained folder of Python packages for one project. |
