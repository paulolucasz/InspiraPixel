<!-- Copilot / AI agent instructions for the InspiraPixel repo -->
# Copilot instructions — InspiraPixel

Purpose
- Help AI coding agents be productive immediately in this repo: a small Vue 3 + Vite single-page app.

Big picture
- Project type: Vue 3 Single Page App (Vite). Entry: `src/main.js` mounts `App.vue`.
- UI composition: `src/App.vue` imports and composes components from `src/components/` (e.g., `Header.vue`, `Hero.vue`, `Inspire.vue`).
- Data flow: components use local reactive state and props. Example: `Inspire.vue` fetches images via `axios` and passes each image URL as a prop to `Card.vue`.
- Styling: global `style.css` and component-scoped SCSS (`<style scoped lang="scss">`). Keep component styles scoped unless intentionally global.

Key files to consult
- `package.json` — dev scripts: `npm run dev` (vite), `npm run build`, `npm run preview`.
- `vite.config.js` — Vite + `@vitejs/plugin-vue` setup.
- `src/main.js` — app bootstrap and mount point.
- `src/App.vue` — top-level composition of views.
- `src/components/*.vue` — primary UI building blocks; inspect `Inspire.vue` for data-fetch example and `Header.vue` for icon use.

Conventions & patterns (project-specific)
- SFC pattern: all components use Vue 3 `<script setup>` style. Preserve this when editing or creating components.
- Naming: component filenames are PascalCase (e.g., `Header.vue`, `Card.vue`). Use the same when generating new components.
- Assets: static images live in `src/assets/` and are imported with relative paths from components (see `Header.vue` image import).
- HTTP requests: this repo uses `axios` directly inside components (see `Inspire.vue`). If you add network calls, follow the same async/await pattern and minimal error handling seen in examples.
- Props: components pass data via props (e.g., `:imagem="img.download_url"`). Maintain simple one-way data flow unless introducing a global store.
- Icons: uses `@iconify/vue` — import `Icon` from `@iconify/vue` and use `icon` prop as in `Header.vue`.

Build / run / debug notes
- Local dev: `npm install` then `npm run dev`. Vite dev server provides hot reload.
- Production build: `npm run build` then `npm run preview` to test the production bundle locally.
- Debugging: use browser devtools plus Vite console logs. Many components include `console.log` during development (e.g., `Inspire.vue`).

When changing UI/components
- Keep `<script setup>` and `scoped` styles. Example: when adding a new child, import it in the parent and add the tag to the template (see `App.vue` composition).
- Example pattern to follow (add component):
  - Create `src/components/MyNew.vue` with `<script setup>` and `<template>`.
  - In `src/App.vue` or another parent: `import MyNew from './components/MyNew.vue'` and add `<MyNew />` to template.

External integrations
- Images: `Inspire.vue` currently fetches from `https://picsum.photos/v2/list`.
- Dependencies: `axios`, `@iconify/vue`, `vue`. Avoid adding new top-level dependencies without justification.

Things NOT to change without confirmation
- `package.json` dependency versions and `vite.config.js` plugin setup.
- Global CSS structure unless the change is small and isolated.

Search references
- Inspect `src/components/Inspire.vue` for API fetch pattern and prop passing.
- Inspect `src/components/Header.vue` for icon usage and asset reference.

If you need more context
- Ask the repo owner for intended navigation/route plans (no router currently).
- If adding cross-component state, check whether a small composable or simple prop/event flow would suffice before introducing Vuex/Pinia.

End
- If you'd like, I can also add a short developer checklist (lint/build/test steps) or auto-generate a component scaffold example.