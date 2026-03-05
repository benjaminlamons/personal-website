# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```sh
npm run dev       # Start dev server at localhost:4321
npm run build     # Build production site to ./dist/
npm run preview   # Preview production build locally
npm run astro     # Run Astro CLI commands (e.g. astro check, astro add)
```

No test runner is configured yet.

## Architecture

Benjamin Lamons' personal utility website, built with **Astro 5** and **Tailwind CSS v4**.

Planned sections: **Poker** (solver tools), **Memos**, **Running**.

- Tailwind is integrated via `@tailwindcss/vite` plugin (configured in `astro.config.mjs`), not the legacy Astro integration. Styles are imported in `src/styles/global.css` with `@import "tailwindcss"`.
- Pages live in `src/pages/` and use file-based routing.
- Layouts live in `src/layouts/`. The index page references `BaseLayout.astro`, which does not exist yet — `Layout.astro` is the default Astro starter layout that has not been adapted for this site.
- `src/components/Welcome.astro` is the default Astro starter component and is not used by the current index page.

## Design rules

- Extremely minimal — no animations, no decorative UI.
- Everything left-aligned. Navigation is a simple list of links.
- Prefer plain HTML + small CSS over component abstractions.
- Do not add libraries unless strictly required.

## Coding rules

- Minimal diffs only. Do not refactor unrelated files.
- Ask before deleting or renaming any page, route, or component.
