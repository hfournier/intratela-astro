# Intratela — Site (Astro + Tailwind)

This repository contains the Intratela marketing site built with Astro and Tailwind. It includes page routes, layouts, components, and a small Netlify form integration for contact messages.

## Quick links

- package.json: `package.json`
- Astro config: `astro.config.mjs`
- Netlify config: `netlify.toml`
- Public assets: `public/`
- Pages / routes: `src/pages/`
  - Main: `src/pages/index.astro`
  - Contact: `src/pages/contact.astro`
- Layouts & components:
  - `src/layouts/BaseLayout.astro`
  - `src/components/BaseHead.astro`
  - `src/components/Header.astro`, `src/components/NavMain.astro`
  - `src/components/Footer.astro`
  - `src/components/FormNetlify.astro`
  - Input components: `src/components/InputText.astro`, `src/components/InputTextarea.astro`
- Styles & fonts:
  - `src/styles/global.css`
  - `src/styles/fonts.css`
- Assets: `src/assets/`

## Getting started (pnpm)

1. Install dependencies

```sh
pnpm install
```

2. Run local dev server

```sh
pnpm dev
```

Astro + Vite will serve the site (usually at http://localhost:4321).

3. Build for production

```sh
pnpm build
```

4. Preview a production build locally

```sh
pnpm preview
```

## Editing content

- Add or edit pages in src/pages/ — each .astro file becomes a route.
- Shared layout: src/layouts/BaseLayout.astro. Per-page head/SEO via src/components/BaseHead.astro.
- Reusable UI: src/components/.

## Forms

- Contact form uses Netlify form handling via src/components/FormNetlify.astro. See src/pages/contact.astro and netlify.toml.

## Styling & fonts

- Tailwind utilities are used in src/styles/global.css. Tailwind is configured through Vite in astro.config.mjs.
- Custom fonts are declared in src/styles/fonts.css and preloaded in BaseHead.

## Deployment (Netlify)

- netlify.toml is present and configured to run astro build. When configuring Netlify, set:
  - Build command: pnpm run build
  - Publish directory: dist
- If using Netlify Functions, the project uses netlify/functions per netlify.toml.

## Resources

- Astro docs: https://docs.astro.build
- Tailwind: https://tailwindcss.com
- Netlify docs: https://docs.netlify.com

## Formatting

To format components with Prettier via pnpm:

```sh
pnpm dlx prettier --write src/components
```

## Notes

- Update font preload in BaseHead if you change font files or paths.
- SVGs and other assets live in src/assets/.
