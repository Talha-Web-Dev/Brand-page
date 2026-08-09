# Brand Page

A responsive React landing page for a footwear brand. It features a navigation bar, product hero section, call-to-action buttons, and links to supported marketplaces.

## Tech stack

- React 19
- Vite
- CSS

## Getting started

Prerequisite: install a current [Node.js](https://nodejs.org/) LTS release.

```bash
npm install
npm run dev
```

Vite will display the local development URL in the terminal (usually `http://localhost:5173`).

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates an optimized production build. |
| `npm run preview` | Serves the production build locally. |
| `npm run lint` | Runs Oxlint checks. |

## Project structure

```text
src/
  components/
    Hero.jsx          # Hero content and marketplace icons
    Navigation.jsx    # Header navigation
  App.jsx             # Page composition
  App.css             # Component styling
  index.css           # Global styles
public/images/        # Logo, product image, and marketplace assets
```

## Assets

The page uses local images from `public/images`.

