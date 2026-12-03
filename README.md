# ziadbensalim.github.io

My personal portfolio and blog: **https://ziadbensalim.github.io**

- Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (as a Git submodule), with my own home page, project cards and styling.
- Available in English and German.
- Deployed automatically to GitHub Pages by a GitHub Actions workflow on every push to `main`.

## Run it locally

```bash
git clone --recurse-submodules https://github.com/ziadbensalim/ziadbensalim.github.io.git
cd ziadbensalim.github.io
hugo server
```

Then open http://localhost:1313.

## Where things are

| Path | What it holds |
| --- | --- |
| `content/` | Pages and blog posts (`.md` = English, `.de.md` = German) |
| `data/projects.yaml` | My projects, in both languages |
| `layouts/` | Templates that override the theme (home page, project cards) |
| `assets/css/extended/custom.css` | Colours, fonts and layout |
| `i18n/` | Interface texts in English and German |
| `static/cv/` | The public version of my CV |
| `.github/workflows/deploy.yml` | Build and deploy to GitHub Pages |
