# The Quest of the Simple Life

**A 2026 retelling, from the rush of Kampala to a slower life in Kiwenda.**

By **Matthew Kuch**

A short book about leaving the bustle of city life for a slower, more deliberate one outside it. It follows the author's own journey from working in Kampala (Deloitte, then the Clinton Health Access Initiative) to building a home and working remotely in Kiwenda, Wakiso district, about 28 km from the city.

The book reworks the argument of William J. Dawson's 1907 book of the same name (public domain) for a Ugandan reader in 2026, grounding every chapter in a real, sourced Ugandan story: Kampala's traffic, the cost of weddings and funerals, land and *kibanja* conflicts, urban lifestyle disease, the satellite-town boom, kitchen gardens, solar power, *bulungi bwansi*, remote work, and the Greater Kampala 2040 plans.

## Read it

Built with [Quarto](https://quarto.org) as a static website. The rendered book lives in `_book/` (not tracked in git). To read it locally, render it (below) and open `_book/index.html`.

## Structure

The 13 chapters are grouped into four parts:

- **Part 1: The Bondage of the City** (1–3)
- **Part 2: The Longing and the Search** (4–6)
- **Part 3: The Simple Life, Found** (7–10)
- **Part 4: The Reckoning and the Road Ahead** (11–13)

Each chapter is a folder with an `index.qmd`. Front matter is `index.qmd` (landing) and `preface/`; the book closes with `about/`.

## Build locally

Requires [Quarto](https://quarto.org/docs/get-started/) (built with 1.8.x).

```bash
quarto preview     # live preview with hot reload
quarto render      # build the static site into _book/
```

## Publish to GitHub Pages

From this folder:

```bash
quarto publish gh-pages
```

This builds the site and pushes it to a `gh-pages` branch, then serves it via GitHub Pages. Alternatively, set `output-dir: docs` in `_quarto.yml` and serve Pages from the `/docs` folder on the main branch.

## License / attribution

The source ideas and structure are adapted from William J. Dawson, *The Quest of the Simple Life* (1907), which is in the public domain. The voice, the modern framing, and all Ugandan stories and sources are the author's own.

---

Built with [Quarto](https://quarto.org). Sibling project: [house-build-book](https://github.com/bk-advisors/house-build-book).
