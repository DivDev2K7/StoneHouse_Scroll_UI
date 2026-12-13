<<<<<<< HEAD
# Stone House Scroll UI

An immersive scroll-driven experience for **Stone House** â€” a private residence at Morne Clair on the leeward coast of the West Indies. Built as a cinematic scroll narrative where the camera flight through the house becomes the playhead of a film, driven entirely by scroll position.

## Live Demo

**Production:** https://stonehouse-scroll-ui.vercel.app

## Overview

This project creates a unique storytelling experience where scroll position drives a 20-second camera flight film:

- **Over the forest ridge** â†’ opening invitation
- **Up stone steps** â†’ material narrative
- **Under the timber roof** â†’ architecture & shade
- **At the glass wall** â†’ three words (Stone, Shadow, Air) gathering across panes
- **Through opening doors** â†’ sound activates
- **Along the infinity pool** â†’ light on water
- **Over the pool's edge** â†’ final line rises from behind water

### Key Features

- **Scroll-synced video playback** â€” The film seeks to exact frames matching scroll progress, with variable pacing (slow zones for reading, fast travel between)
- **Spatial typography** â€” Text placed in film coordinates, not window coordinates; stays on the ceiling/glass/water at any aspect ratio
- **Immersive spatial audio** â€” 5 ambient loops (birds, forest, surf, pool water, room tone) + bird calls + door slide, mixed by camera position
- **Reduced motion support** â€” Full still-frame fallback with all content accessible
- **Responsive down to mobile** â€” Layout adapts from cinematic wide to stacked narrow

## Tech Stack

- **React 19** + **TypeScript**
- **Vite** for build tooling
- **Framer Motion** for scroll-driven animations
- **Tailwind CSS 4** (via Vite plugin) for styling
- **Lucide React** for icons

## Getting Started

### Prerequisites

- Node.js 18+
- npm/pnpm/yarn

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

### Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
â”œâ”€â”€ components/
â”‚   â”œâ”€â”€ demo.tsx                 # Demo wrapper with fonts
â”‚   â””â”€â”€ ui/
â”‚       â””â”€â”€ stone-house-scroll-hero.tsx  # Main scroll experience component
â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ hero.png
â”‚   â”œâ”€â”€ react.svg
â”‚   â””â”€â”€ vite.svg
â”œâ”€â”€ lib/
â”‚   â””â”€â”€ utils.ts                 # Utility functions (clsx + tailwind-merge)
â”œâ”€â”€ App.tsx
â”œâ”€â”€ main.tsx
â””â”€â”€ index.css
```

## Deployment

### Vercel (Recommended)

The project is configured for Vercel deployment with `vercel.json`:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

Deploy to Vercel:
```bash
vercel --prod
```

**Production URL:** https://stonehouse-scroll-ui.vercel.app

### Other Platforms

The build outputs static files to `dist/` â€” deploy anywhere that serves static assets (Netlify, Cloudflare Pages, GitHub Pages, etc.)

## Credits

- **Film & Assets:** Hosted on 21st.dev CDN
- **Fonts:** Albert Sans & Instrument Serif (Google Fonts)
- **Icons:** Lucide React
- **Animation:** Framer Motion

## License

Private project â€” all rights reserved.
=======
# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `tsrs` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
>>>>>>> 504f4f9f3732bbabacd714154ed86d858c2df851
