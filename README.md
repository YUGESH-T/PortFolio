# Yugesh Portfolio

A cinematic, comic-inspired portfolio built with `React + Vite + TypeScript + Tailwind + Three.js`.

This repository implements the Phase 1-3 MVP from the product plan:
- mobile 2D fallback with no Three.js on small screens
- desktop story-mode 3D book shell
- intro/preloader sequence
- page-based portfolio sections
- project modal
- offline-first AI assistant demo

## Run Locally

Install dependencies:

```bash
npm install
```

Start the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Run tests:

```bash
npm test
```

## Current Architecture

Core app structure:

- `src/app`
  - app entry, shared types, Zustand store
- `src/data`
  - portfolio content and page metadata
- `src/features/portfolio`
  - page UIs and project modal
- `src/features/scene`
  - desktop 3D experience shell
- `src/features/ai`
  - AI panel and offline chat provider
- `src/lib`
  - navigation helpers and shared scene manager
- `src/styles`
  - global styles and UI primitives

Important files:

- [src/data/content.ts](src/data/content.ts)
  - single source of truth for portfolio content
- [src/lib/sceneManager.ts](src/lib/sceneManager.ts)
  - shared WebGL/CSS3D renderers and camera orchestration
- [src/features/scene/DesktopExperience.tsx](src/features/scene/DesktopExperience.tsx)
  - intro, 3D story mode, navigation wiring
- [src/features/ai/provider.ts](src/features/ai/provider.ts)
  - deterministic offline-first chat adapter

## What Is Implemented

### Mobile
- stacked comic-panel layout
- all six portfolio sections
- project modal support
- no Three.js loaded under the mobile breakpoint

### Desktop
- preloader screen
- intro title reveal shell
- 3D page anchors in scene
- story-mode page navigation with scroll, touch, and arrow keys
- page indicator
- skip intro control
- interaction hint after book open

### AI Assistant
- floating chat trigger
- speech-bubble style panel
- deterministic local intent matching for:
  - `projects`
  - `skills`
  - `about`
  - `contact`
  - `experience`

## Content Updates

To update portfolio copy, edit:

```txt
src/data/content.ts
```

The UI components are written to consume typed content from that file instead of hardcoded strings.

## Tests

The test suite currently covers:
- filtering out projects marked as `"cut"`
- intent matching and fallback reply behavior
- flip/navigation guard logic
- mobile rendering of sections and project cards

## Known Limits

- Explore mode is scaffolded in state but not implemented yet
- AI backend integration is not wired yet; current mode is local demo mode
- Project/contact links in `content.ts` should be replaced with real values
- The cinematic intro is implemented without GSAP; bring GSAP in if a tighter motion timeline is needed

## Next Phase

The next major step is Phase 4:
- add explore mode camera controls
- restore guided mode from scene clicks
- add project Z-depth pop behavior
- refine camera transitions between story and explore