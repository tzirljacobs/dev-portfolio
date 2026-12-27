# Tzirl Jacobs · Developer portfolio

[Visit the portfolio](https://tzirlportfolio.vercel.app/) · [Browse all work](https://tzirlportfolio.vercel.app/projects) · [LinkedIn](https://www.linkedin.com/in/tzirl-jacobs)

I designed and built this site to show how I work across web and mobile development, UX research and visual design. The homepage introduces three projects. The Work page lets visitors jump to a discipline, try a demo or open a case study.

## Explore the work

- **[Widely Mobile](https://tzirlportfolio.vercel.app/projects#widely)** — my contribution to a live iOS and Android calling app at SwiftMobile Solutions.
- **[CycleAway](https://cycleaway.vercel.app/demo)** — a React and Supabase bike rental project with a resettable demo. [Source](https://github.com/tzirljacobs/cycleaway)
- **[AI Design Tool Finder](https://ai-design-tools-comparator.vercel.app/)** — filter tools by task and price, then compare a shortlist. [Source](https://github.com/tzirljacobs/ai-design-tools-comparator)
- **[HabitHero](https://tzirlportfolio.vercel.app/projects/ux-case-study)** — how usability testing informed my design for sharing a fitness streak.

## Inside the code

I used React, React Router, Tailwind CSS and Vite. [App.jsx](src/App.jsx) defines routes and handles navigation to individual sections. [ProjectPage.jsx](src/components/ProjectPage.jsx) gives each case study a consistent layout. The [graphic design gallery](src/components/GraphicGallery.jsx) uses a native dialog with keyboard navigation.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Run `npm run build` to create the production site in `dist/`. Vercel [rewrites project URLs](vercel.json) so case studies can be opened directly.
