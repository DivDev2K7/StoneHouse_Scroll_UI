# Stone House Scroll UI

An immersive scroll-driven experience for **Stone House** — a private residence at Morne Clair on the leeward coast of the West Indies. Built as a cinematic scroll narrative where the camera flight through the house becomes the playhead of a film, driven entirely by scroll position.

## Live Demo

**Production:** https://stonehouse-scroll-ui.vercel.app

## Overview

This project creates a unique storytelling experience where scroll position drives a 20-second camera flight film:

- **Over the forest ridge** → opening invitation
- **Up stone steps** → material narrative
- **Under the timber roof** → architecture & shade
- **At the glass wall** → three words (Stone, Shadow, Air) gathering across panes
- **Through opening doors** → sound activates
- **Along the infinity pool** → light on water
- **Over the pool's edge** → final line rises from behind water

### Key Features

- **Scroll-synced video playback** — The film seeks to exact frames matching scroll progress, with variable pacing (slow zones for reading, fast travel between)
- **Spatial typography** — Text placed in film coordinates, not window coordinates; stays on the ceiling/glass/water at any aspect ratio
- **Immersive spatial audio** — 5 ambient loops (birds, forest, surf, pool water, room tone) + bird calls + door slide, mixed by camera position
- **Reduced motion support** — Full still-frame fallback with all content accessible
- **Responsive down to mobile** — Layout adapts from cinematic wide to stacked narrow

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
├── components/
│   ├── demo.tsx                 # Demo wrapper with fonts
│   └── ui/
│       └── stone-house-scroll-hero.tsx  # Main scroll experience component
├── assets/
│   ├── hero.png
│   ├── react.svg
│   └── vite.svg
├── lib/
│   └── utils.ts                 # Utility functions (clsx + tailwind-merge)
├── App.tsx
├── main.tsx
└── index.css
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

The build outputs static files to `dist/` — deploy anywhere that serves static assets (Netlify, Cloudflare Pages, GitHub Pages, etc.)

## Credits

- **Film & Assets:** Hosted on 21st.dev CDN
- **Fonts:** Albert Sans & Instrument Serif (Google Fonts)
- **Icons:** Lucide React
- **Animation:** Framer Motion

## License

Private project — all rights reserved.