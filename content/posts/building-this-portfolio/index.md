---
title: "What I Learned Today: Building This Portfolio with Hugo and GitHub Pages"
date: 2026-12-03
description: "Static site generators, themes as Git submodules, a site in two languages, a privacy-friendly CV, and automatic deployment to GitHub Pages with GitHub Actions."
tags: ["hugo", "github pages", "github actions", "web development"]
---

## The task

My next assignment was personal: **build my own portfolio and blog**, put it in a public repository on my GitHub, and deploy it with **GitHub Pages**. It had to contain my information, my projects and my blog posts, the ones you can read on this site. The example I was given was built with **Hugo** and the **PaperMod** theme, and I was free to make mine more personal.

This site is the result. Here is how it works and what I learned building it.

## Static vs dynamic websites

The apps I work on during my internship are **dynamic**: when you open a page, a server runs code, reads a database, and builds the page for you, at that moment.

A portfolio doesn't need that. My projects and posts don't change between two visitors. So this site is **static**: all the pages are built **once**, in advance, as plain HTML files. The server only has to hand out files.

Why that is great:

- **Fast**: no code runs when you visit, files are just sent.
- **Safe**: no database and no login, so almost nothing to attack.
- **Free to host**: GitHub Pages hosts static files for free.

## What Hugo does

**Hugo** is a **static site generator**. I write my content in **Markdown** (simple text with `#` for titles and `**` for bold), and Hugo turns it into a complete website with menus, lists, tags, RSS and search.

Every page starts with a small block called **front matter**, the page's settings:

```yaml
---
title: "What I Learned Today: My First Pull Request"
date: 2026-11-30
description: "Branch, commit, push, pull request..."
tags: ["git", "github"]
---
```

Hugo reads it to know the title, sort posts by date, build the tag pages and fill the preview cards.

The project is organised in a few folders:

```
content/     my pages and blog posts (Markdown)
data/        my projects, as structured data (YAML)
layouts/     my own templates, which override the theme's
assets/      my CSS and my photo (Hugo processes them)
static/      files copied as they are (the CV, the favicon)
themes/      the PaperMod theme
hugo.yaml    the configuration of the whole site
```

## The theme as a Git submodule

The theme is not copied into my repository. It is added as a **Git submodule**: a link to another repository, pinned to **one exact commit**.

```bash
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

It is the same idea I learned when pinning GitHub Actions and libraries: if the theme changes tomorrow, my site does not change by surprise. I decide when to update.

To customise it, I **never edit the theme's files**. Hugo looks in my `layouts/` folder first, so if I create a file with the same name as a theme file, mine wins. That is how I built my own home page, with the hero, the cards and the latest posts, and my own colours and fonts in `assets/css/extended/`.

## Projects as data, not as pages

I didn't write my projects by hand in HTML. They are in one data file, `data/projects.yaml`, with a title, summary, key points and tech list, in both languages. A small template turns each entry into a card. To add a new project, I add a few lines of YAML, and it appears on the projects page (and on the home page, if I mark it as `featured`).

## Two languages

The site exists in **English** and **German**. In Hugo, a translation is just a second file with the language in its name:

```
about.md       →  /about/
about.de.md    →  /de/about/
```

Hugo links the two automatically and shows a language switch in the menu. The small texts of the interface, like button labels, live in `i18n/en.yaml` and `i18n/de.yaml`.

I'm still learning German (A1–A2), so building this was also good practice for me.

## Privacy: think before you publish

A portfolio is public, on purpose. That is exactly why I had to think about what **not** to publish:

- My **CV** on this site is a special public version. My phone number and my personal details are removed, and it uses a contact email I made for public use.
- My **diplomas and certificates** are not published. I mention my results, not the documents.
- My blog posts about the internship are **anonymous**: they explain what I learned, never what the company's project is.

Once something is online, it can be copied and archived forever. So the rule is simple: if in doubt, leave it out.

## Automatic deployment with GitHub Actions

This is where my internship knowledge came back. The site is deployed by a **GitHub Actions workflow**, a pipeline like the ones I worked with for the security scanner. On every push to `main`:

1. A runner (a fresh temporary computer) **installs Hugo**.
2. It **gets the code**, including the theme submodule (`submodules: recursive`).
3. It **builds** the site with `hugo --minify`, which creates a `public/` folder full of HTML.
4. It **uploads** that folder as an artifact.
5. A second job **deploys** it to GitHub Pages.

The key parts of the workflow:

```yaml
on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    steps:
      - uses: actions/checkout@<pinned-commit>   # v7.0.1
        with:
          submodules: recursive
      - run: hugo --gc --minify
      - uses: actions/upload-pages-artifact@<pinned-commit>   # v5.0.0
        with:
          path: ./public
  deploy:
    needs: build
    steps:
      - uses: actions/deploy-pages@<pinned-commit>   # v5.0.1
```

Two details I now understand thanks to the internship:

- **`permissions`**: the workflow only gets the rights it needs: read the code, write to Pages. Nothing more. This is called the **principle of least privilege**.
- **Pinned actions**: each ready-made action is pinned to an exact commit, so nobody can swap in different code behind the same name.

The repository is called **`ziadbensalim.github.io`**. That name is special: GitHub serves it at `https://ziadbensalim.github.io`, the address of this site.

## Check before you ship

Before the first push I ran the site on my own computer:

```bash
hugo server
```

It serves the site at `http://localhost:1313` and reloads the page every time I save a file. I checked every page in both languages, in light and dark mode, on a wide screen and a phone-sized screen. It's the same rule as with library upgrades: look at the real thing before calling it done.

## What I will remember

- A **static site** is built once and served as plain files: fast, safe and free to host.
- **Hugo** turns Markdown plus front matter into a full website.
- Override the theme from **your own `layouts/`**, never edit the theme itself. Pin it as a **submodule**.
- **Data files** keep repeated content (like projects) in one place.
- **Privacy first**: decide what not to publish before you publish.
- The same CI/CD ideas from work apply to a personal site: a workflow, least privilege, pinned actions, and a check before shipping.

Thanks for reading. If you have a question or an idea, my email is on the [about page](/about/).
