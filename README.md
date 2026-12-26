# SEAT-Lab @ Purdue — Website

Official website for the **Sensor, Electro-Acoustics Technology Laboratory (SEAT-Lab)** at Purdue University.

**Live site:** [https://seat-lab.github.io/](https://seat-lab.github.io/)

## About

This repository hosts a static lab website built with HTML, CSS, and JavaScript. It is deployed through GitHub Pages.

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Lab overview, news, team, collaborators, research, projects preview, publications preview, contact |
| Projects | `projects.html` | Research project details |
| Team | `team.html` | Fuller team list; unlisted (not linked, hidden from search) |
| Publications | `publications.html` | Full publication archive by year |
| News | `news.html` | Full news archive |

## Quick start (local preview)

```bash
python -m http.server 8080
```

Run that from the repo root, then open `http://localhost:8080` in a browser.

Remember to full refresh the browser to see any new changes you made, ctrl + shft + r, in firefox as an example.

## Branching and publishing

| Branch | Purpose |
|--------|---------|
| `main` | Day-to-day development (commit here) |
| `publish` | Branch GitHub Pages deploys from |

Publishing updates the live site:

```bash
git push origin main:publish
```

Or use **Actions → Publish Site Branch → Run workflow** in GitHub.

A scheduled workflow also syncs `main` → `publish` every two months when new commits exist.

## Documentation

- [Site Development Guide](docs/Site_Development.md) — repo structure, workflows, and how to change the site
- [Editing Cards](docs/Editing_Document.md) — adding and editing people, publications, projects, and other cards

## AI use

Generative AI assisted development of this website. The tools used most were Grok, in Cursor IDE, and Claude Code. They were used to help draft and revise HTML, CSS, JavaScript, and documentation. Results were reviewed and checked by lab members.

Citations follow [Purdue Libraries guidance on citing generative AI](https://guides.lib.purdue.edu/c.php?g=1371380&p=10135074) (APA, citing the tool generally):

SpaceXAI. (2026). Grok [Large language model]. https://x.ai/grok

Anthropic. (2026). Claude Code [Large language model]. https://claude.com/

## Contact

Max Chen - [chen3901@purdue.edu](mailto:chen3901@purdue.edu)
