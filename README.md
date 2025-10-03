# Elysian Creations — Portfolio

Transform your digital presence into something Elysian. This repository contains a modern, fast, and accessible portfolio website built with React, TypeScript, Vite and Tailwind CSS.

## Table of contents

- About
- Features
- Tech stack
- Project structure
- Getting started
- Available scripts
- Building & deployment
- Contributing
- License
- Contact

## About

This is a personal portfolio site template and demonstration for Elysian Creations. It showcases projects, services, and contact information with a clean UI and fast performance using Vite and React.

## Features

- Fast dev server with Vite
- React + TypeScript for type-safety
- Tailwind CSS for utility-first styling
- SEO-friendly static site (client-rendered React)
- Components: Hero, Navigation, About, Services, Projects, Contact, Footer

## Tech stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- ESLint
- Supabase (client library included for optional backend integration)
- Lucide icons

## Project structure

Key files and folders:

- `index.html` — app entry
- `src/main.tsx` — React entry
- `src/App.tsx` — main app component
- `src/index.css` — global styles (Tailwind)
- `src/components/*` — UI components (About, Hero, Projects, Services, Contact, Navigation, Footer)
- `package.json` — scripts & dependencies
- `vite.config.ts` — Vite configuration

## Getting started

These instructions assume you have Node.js (v18+ recommended) and npm installed.

1. Clone the repository

	git clone https://github.com/harsh4dev/ElysianCreationsPortfolio.git
	cd ElysianCreationsPortfolio

2. Install dependencies

	npm install

3. Run the dev server (PowerShell friendly)

	npm run dev

4. Open the site

	The dev server runs at http://localhost:5173 by default. Open that in your browser.

## Available scripts

Scripts from `package.json`:

- `npm run dev` — Start Vite development server
- `npm run build` — Build production assets
- `npm run preview` — Preview production build locally
- `npm run lint` — Run ESLint
- `npm run typecheck` — Run TypeScript type check

## Building & deployment

1. Build the site for production:

	npm run build

2. Preview the production build locally:

	npm run preview

3. Deploy the `dist` folder to any static host (Netlify, Vercel, GitHub Pages, Surge, Cloudflare Pages, etc.). Vercel and Netlify have first-class support for Vite projects. If deploying to GitHub Pages, use an adapter or CI step to push the `dist` output.

## Environment & optional backend

This project includes `@supabase/supabase-js` as a dependency for optional backend usage (forms, storing messages, etc.). If you use Supabase, add environment variables for your Supabase URL and anon key using your host's recommended approach (for local development put them in a `.env` file and load with Vite). Example (do not commit secrets):

- VITE_SUPABASE_URL=your-supabase-url
- VITE_SUPABASE_ANON_KEY=your-anon-key

## Contributing

Contributions are welcome. Open issues or pull requests for bugs, improvements, or new features. Please follow the repo conventions for code style (TypeScript + ESLint).

## License

This project has no license specified. Add a `LICENSE` file if you want to make the project open-source with a chosen license.

## Contact

Owner: harsh4dev

If you want help customizing the portfolio, open an issue or reach out through the contact form (if configured in production).

---

Last updated: 2025-10-03
