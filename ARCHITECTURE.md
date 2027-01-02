# Site Architecture

Personal portfolio site: [hugohiraoka.dev](https://hugohiraoka.dev)

## Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Site framework | Astro 5 | Builds the portfolio as a static site |
| Language | TypeScript | Types and project configuration |
| Styling | Tailwind CSS 4 | Utility-first styling, integrated through the Vite plugin |
| Runtime for development and builds | Node.js 24 | Version selected by `.nvmrc` |
| Hosting and CDN | Cloudflare Pages | Serves the production site |
| Source control | GitHub | Repository and production source branch |

## Build and deployment flow

```mermaid
flowchart LR
  A["Astro source<br/>pages, layout, styles, assets"] --> B["Build<br/>Astro + Vite + Tailwind"]
  B --> C["Static output<br/>dist/"]
  C --> D["Cloudflare Pages<br/>production branch: main"]
  D --> E["hugohiraoka.dev"]
```

Cloudflare Pages is configured for the Astro preset, with `npm run build` as the build command and `dist` as the output directory. Changes merged into `main` are deployed through the GitHub integration.

## Project structure

| Path | Responsibility |
| --- | --- |
| `src/pages/index.astro` | Homepage content, section navigation, and the data for roles, expertise, education, and projects |
| `src/layouts/BaseLayout.astro` | Shared HTML shell, page metadata, canonical URL, social preview metadata, and favicon reference |
| `src/styles/global.css` | Global styles, focus treatment, skip link, and reduced-motion support |
| `public/` | Static assets such as the portrait, banner, favicon, `robots.txt`, and sitemap |
| `astro.config.mjs` | Site URL, static output setting, and Tailwind/Vite integration |
| `package.json` | Project dependencies and development/build scripts |
| `package-lock.json` | Locked npm dependency versions |
| `tsconfig.json` | TypeScript settings, based on Astro's strict configuration |
| `.nvmrc` | Node.js version used by the project |

## Rendering and data

Astro generates static HTML, CSS, and assets into `dist/`. The portfolio content is currently maintained directly in `src/pages/index.astro`; the project has no application database, CMS, authentication service, or server-side API.
