# Mykyta Zubov — Portfolio

Personal portfolio of Mykyta Zubov, a Seattle-based full stack engineer with 3+ years of experience building B2B SaaS and AI-powered CRM products.

**Complex workflows. Complete solutions.**

## About

My work spans React and Next.js interfaces, TypeScript APIs, real-time systems, and PostgreSQL and MongoDB data, including integrations, migrations, and end-to-end feature implementation.

The portfolio brings together professional experience, technical skills, selected projects, and a downloadable CV.

## Website highlights

- **Animated feature story:** an illustrative “Auto-save contact notes” feature moves through discovery, design, backend, interface, verification, release, and observation. A communication log follows the conversation between sales, product, engineering, design, and QA.
- **Experience carousel:** work at DigitalVertex Enterprises, A-Fix Inc., and Ocean Estate.
- **Technology overview:** skills grouped by languages, UI frameworks, backend services, data, real-time APIs, testing, and tools.
- **Selected work:** The CookBook by YS and a placeholder for an upcoming project.
- **Contact and CV:** email, GitHub, LinkedIn, and an on-demand PDF resume viewer.

## Selected project

### [The CookBook by YS](https://thecookbookys.com/en)

An author's baking platform where users can browse recipes, save favorites, and unlock premium recipes with step-by-step video. A custom admin CMS manages the content, with English and Ukrainian language support.

The project's stack includes Next.js, PostgreSQL, Supabase Auth and RLS, Stripe, Cloudflare Stream, DeepL, TanStack Query, Sentry, Jest, and GitHub Actions.

## Portfolio implementation

This website uses Astro 7, TypeScript, and custom CSS, with client-side scripts for its animations and interactions. Astro generates a static site in `dist/`.

## Local development

Use Node.js 22.22.0 or newer and npm. The `.nvmrc` file pins Node.js 22.22.0.

```sh
npm ci
npm run dev -- --background
```

The development server defaults to `http://localhost:4321`. Manage the background server with:

```sh
npm run astro -- dev status
npm run astro -- dev logs
npm run astro -- dev stop
```

Build and preview the production site:

```sh
npm run build
npm run preview
```

## Project structure

```text
public/
  cv.pdf                  Resume
  favicon.svg             Site icon
src/
  assets/                 Static source assets
  layouts/Layout.astro    Shared document layout, metadata, and base styles
  pages/index.astro       Portfolio content, styles, and interactions
astro.config.mjs          Static output and site URL configuration
```

Update the experience, skills, project details, and feature-story messages in `src/pages/index.astro`. Replace `public/cv.pdf` to update the resume.

## Contact

- [Email](mailto:mykyta.zubov.dev@gmail.com)
- [GitHub](https://github.com/nikita0096)
- [LinkedIn](https://www.linkedin.com/in/mykyta-zubov-a27552393/)
