# Adobe Transformation Roadmap

ISM 6346, Module 6 group project. A Crawl, Walk, Run roadmap of Adobe's move from boxed Creative Suite to Creative Cloud (2011 to 2019), with a RACI governance model and a QBR dashboard.

Team: Matthew Yu, Mbilu Mabilu, Molly Edwards

Independent student case study. Not affiliated with or endorsed by Adobe.

## Pages and owners

Every page gets its own branch and a pull request approved by its reviewer. Filenames are lowercase and fixed, so the nav links between pages keep working.

| File | Page | Owner (role) | Branch | Reviewer |
|---|---|---|---|---|
| `index.html` | About us | Matthew Yu (Site Editor) | `about-page` | Mbilu Mabilu |
| `roadmap.html` | Roadmap | Matthew Yu (Roadmap Sequencer) | `roadmap-page` | Mbilu Mabilu |
| `raci.html` | RACI | Mbilu Mabilu (Governance Designer) | `raci-page` | Molly Edwards |
| `dashboard.html` | QBR dashboard | Molly Edwards (Dashboard Designer) | `dashboard-page` | Matthew Yu |

## Shared conventions

- Nav links on every page, in this order: `index.html`, `roadmap.html`, `raci.html`, `dashboard.html`
- Initiative names and numbers match the team source log (Crawl: #1, #2 / Walk: #3, #6 / Run: #5, #7, #8)
- Fonts: Rethink Sans (headings), Source Sans 3 (body)
- No API keys or secrets in any file

## Workflow

1. `git pull` on `main`, then `git checkout -b <your-branch>`
2. Add only your page, commit, `git push -u origin <your-branch>`
3. Open a pull request into `main` and request your reviewer
4. `main` is protected: one approval required, no direct pushes

## Live site

GitHub Pages, deployed from `main` / root, once all four pull requests are merged.
