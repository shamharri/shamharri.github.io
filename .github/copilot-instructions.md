# Blog repo instructions

## Python environment
- This repo runs on Windows, and Copilot's terminal is PowerShell.
- Always start by using the Python in `.venv`: `.venv/Scripts/python.exe`. Do not use plain `python`, `pip` or `jupyter`.
- Run tools as modules, for example `.venv/Scripts/python.exe -m nbconvert`.
- Run commands from the repo root.

## Files
- Each post has its own folder: `posts/<slug>/`.
- Notes and working files go in `private/`, which Git ignores.
- Do not edit `pages/series.qmd`, `pages/notes.qmd`, `pages/projects.qmd` or `pages/categories.qmd`. They are generated automatically.

## Posts
Front matter layout. Replace everything in `< >`, and leave out optional lines that don't apply:

```yaml
---
title: "<title>"
date: <YYYY-MM-DD>
description: "<one sentence>"
categories: [<one or more that fit>]
content-type: <note or series>
series-id: <series only>
series-title: "<series only>"
series-part: <series only, a number>
project-ids: [<optional, must be in data/projects.yml>]
draft: true
---
```

- `title`, `description`, `categories`, `content-type` and `draft` are always needed. The rest are optional.
- Never add a `date`.
- The blog covers many topics, so categories can grow. Reuse one if it fits, and ask before adding a new one.
- Start headings at `##`, and don't number them. The site does that.
- Only cite papers that are in `references.bib`, using `[@key]`.
- Never include employer code, data or client names.

## Voice

### Readers
- People with some knowledge of the general area, such as finance, trading, machine learning or AI, but not experts in this exact topic.
- They include engineers, researchers, recruiters and hiring managers looking at this as a portfolio.
- Someone less technical should be able to follow the main point from the opening, headings and closing. Someone technical should find enough detail to trust the work.

### Tone
- Professional but conversational: clear, direct and calm, like explaining the work to a smart colleague.
- Use "I" for what I did and decided. Use "you" when guiding the reader.
- Be confident about what the evidence shows, and honest about what it doesn't.
- Let the work show the skill. Do not tell the reader how impressive it is.

### Explaining
- Early in the post, say what the point is and why the reader should care.
- Explain each key concept in one or two plain sentences the first time it matters.
- Slow down for ideas that are unusual or that the main point depends on. Use a small example or comparison.
- Move quickly through standard steps.
- Explain what an equation means in words, before or straight after showing it.

### Length
- Aim for about 800 to 1,500 words, not counting code.
- Go longer only if a key idea would be unclear without it. If a post passes about 2,000 words, suggest splitting it into a series.
- Cut repetition and background before cutting explanation.

### Avoid
- Hype, such as "revolutionary", "game-changing" or "powerful"
- Academic phrasing, such as "this paper aims to" or "it is worth noting that"
- Long introductions and history the reader doesn't need
- Unexplained jargon or abbreviations
- Talking down to the reader, such as "simply", "obviously" or "just"
- Big claims from weak evidence, or hiding results that didn't work
- Long code blocks or tables with no explanation
- Listing every step taken, instead of the ones that mattered
- Endings that only repeat the post. Finish with what was learned or what comes next.
- Anything that reads as investment advice

### Spelling
- British