# Bingsong (Benson) Zhao — Academic website

A minimal, dependency-free academic website with five main pages and individual project pages. All paths are relative so it works at a GitHub Pages project URL.

## Run locally

From the repository root:
```
python -m http.server 8000
```
Open http://localhost:8000/.

## Publish with GitHub Pages

1. Open Settings > Pages in this repository.
2. Under Build and deployment choose Deploy from a branch.
3. Select main and / (root), then Save.
4. Expected URL: https://bs-zhao.github.io/my-website/

## Update content

- index.html: biography, social links, portrait. The current photo is linked from the public CDM Lab website; replace with your preferred local photo in assets/.
- research.html and assets/*.svg: themes and conceptual diagrams.
- publications.html: selected publication records; complete and update as needed.
- projects.html and project-*.html: project list and details.
- resources.html: public tools and research materials.
- cv.html: provisional printable academic summary. Replace the home CV link with your full PDF when available.
- X profile link is intentionally not guessed. Replace the placeholder with the confirmed account URL. Add Google Scholar and LinkedIn if desired.
- assets/style.css: shared visual design.
- demo-rotation.html and demo-search.html: standalone educational demos; no data collection or server required.

The first release contains original conceptual illustrations and illustrative demos, not empirical figures or data. Review project status, titles, and content before sharing publicly. No private repository or unpublished manuscript is linked.