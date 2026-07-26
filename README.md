# AI Tools Directory

A searchable, filterable web directory of AI tools curated from the GenAI Circle community. ~60 tools across 9 categories.

Data lives in [`tools.json`](tools.json). The UI is built with Mistral Vibe Code.

## Build it with Vibe Code

Point Vibe Code at this repo and paste this prompt:

> Build a single-page static site from `tools.json`. Requirements:
> - Load and render every tool, grouped by category.
> - A search box at the top that filters tools by name and description as I type.
> - Category filter chips (click to show only that category, click again to clear).
> - Each tool is a card: name, one-line description, a "consensus pick" badge when `consensus` is true, a "caution" badge when `caution` is true, and the name links to `url` when present.
> - Responsive grid. Works on mobile. Light and dark mode.
> - No backend, no build step, no external CDN — plain HTML/CSS/JS in `index.html` so it can deploy to GitHub Pages as-is.
> - Clean, minimal, fast. Readable typography.

Then iterate: "add a count of tools per category", "sort consensus picks first", "add a copy-URL button", etc.

## Deploy (free)

GitHub Pages: repo Settings → Pages → deploy from `main` branch, root. Site goes live at `https://<username>.github.io/ai-tools-directory/`.

## Add tools

Edit `tools.json`. Each tool: `name`, `desc`, optional `url`, optional `consensus`/`caution` booleans. To pull the full 130-tool source list, scrape https://lab.genaicircle.com/tools.html (Vibe Code + Firecrawl can do this).
