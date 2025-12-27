# Project Handoff: Aura - Next Gen Creative Website

## Overview
A fully responsive, modern landing page built with **Vue 3 (Vite)** and **Tailwind CSS**.
The site is designed for speed, aesthetics, and ease of maintenance.

## Tech Stack
- **Framework:** Vue 3 (via Vite 7)
- **Styling:** Tailwind CSS 3.4
- **Icons:** Iconify via `@iconify/vue`
- **Routing:** Vue Router 4

## Project Structure
```
/src
  /components  (Reusable UI components)
  /views       (Page views: Home, Admin)
  /assets      (Static assets)
  App.vue      (Main layout wrapper)
  main.ts      (Entry point)
/public        (Public static files)
```

## Getting Started
1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Run Development Server:**
   ```bash
   npm run dev
   ```
   Access the site at `http://localhost:5173`.

3. **Build for Production:**
   ```bash
   npm run build
   ```
   The output will be in the `dist/` directory, ready to deploy to any static host (Netlify, Vercel, AWS S3).

## Admin Dashboard
Access the admin area at `/admin`.
*Note: Currently a placeholder for future CMS integration.*

## Customization
- **Content:** Edit text directly in `src/views/Home.vue` or extract to a JSON file.
- **Styling:** Modify `src/style.css` for global styles or `tailwind.config.js` for theme colors/fonts.
- **Colors:** The primary brand colors are configured in Tailwind config and used as `indigo-500`, `teal-400`.

## SEO
Meta tags are configured in `index.html`. For dynamic SEO, consider using `vue-meta` or moving to Nuxt.js in a production server environment if SSR is required.
