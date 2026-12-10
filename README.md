# MARLIN — project website

Website of **MARLIN**, a research project at Wageningen University & Research on the winners and losers of marine conservation in the Coral Triangle.

Built with [Hugo](https://gohugo.io) and [HugoBlox](https://hugoblox.com); deployed to GitHub Pages on every push to `main`.

## Editing

| What | Where |
| --- | --- |
| Home page text | `content/_index.md` (front matter) |
| Research, Team, Contact pages | `content/research.md`, `content/team.md`, `content/contact.md` |
| Project name, funder switch | `config/_default/params.yaml` → `project:` |
| Navigation menu, site title | `config/_default/hugo.yaml` |
| Styles | `assets/css/custom.css` |
| Templates | `layouts/home.html`, `layouts/marlin/single.html`, `layouts/_partials/marlin/` |
| Images and funder logo | `static/images/`, navbar logo in `assets/media/logo.png` |

In page text, write `{{</* project */>}}` instead of the project name so a rename only needs a config change.

## Run locally

```bash
pnpm install
hugo server
```
