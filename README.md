# Data Poisoning Attacks and Defenses: A Literature Survey

CSE 6324 (Trustworthy AI) project. Topic: **AI Security, data poisoning attacks and defenses.**
Team: Jordan Taylor, Alan Mach

## Site link
- Public site URL: [Github Pages Site](https://jordantaylorgit.github.io/Trustworthy-AI---Data-Poisoning-Survey/)

## Repo map

| Path | What it is |
|---|---|
| `docs/` | The website (GitHub Pages serves this folder). This is what gets zipped for Canvas. |
| `docs/data/papers.json` | One entry per paper. The site renders from this file. |
| `docs/data/resources.json` | Software, datasets, benchmarks. |
| `planning/` | Team plan, taxonomy, comparison table, AI disclosure log, contributions. Not part of the site. |
| `notes/` | One markdown note per paper, copied from `planning/PAPER_NOTE_TEMPLATE.md`. |
| `slides/` | Final slide presentation. |

## Working agreement

- Work on a branch, open a pull request, the other person reviews. Do not push straight to `main` near deadlines.
- Every paper starts with `"verified": false` in `papers.json`. Flip it to `true` only after you checked title, authors, venue, year, and link against the publisher or arXiv page. Remove the "unverified" badge logic before submission once everything is true.
- Log AI use in `planning/AI disclosure and contributions.md` the same day you do it. The final disclosure on the site and slides is built from that log.
- Keep paper claims and our own interpretation separate in notes (see the template). The same rule applies on the slides.

## Submission checklist (one person submits on Canvas)

- [x] Public site URL works in a private browser window
- [x] ZIP of `docs/` (run `./make_zip.sh`)
- [x] Slides (.pptx or Google Slides link, sharing set to "anyone with the link can view")
- [x] Contribution slide names both members
- [x] AI disclosure on the site (footer section) and on a slide
- [x] All paper links open, all `verified` flags true
