# SkillGrad Architecture Overview

SkillGrad is a React 18 and Vite 6 web application styled with Tailwind CSS, designed to connect students with real-world paid industry projects and internships.

## Core Technologies

| Layer | Technology |
| --- | --- |
| UI Framework | React 18 (`react`, `react-dom`) |
| Build Tool | Vite 6 (`vite`, `@vitejs/plugin-react`) |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Icons & Motion | `lucide-react`, `framer-motion`, `canvas-confetti` |
| Utilities | `clsx`, `tailwind-merge` |
| Backend / SDK | Firebase (`firebase`) |
| Hosting Config | Vercel (`vercel.json`) |

## Build & Scripts

Defined in `package.json`:

- `npm run dev` — Starts the Vite development server with hot module replacement.
- `npm run build` — Bundles the application for production into `dist/`.
- `npm run preview` — Serves the production build locally for verification.

## Planned Modules

- **Student Marketplace** — Search and filter internships across technical domains.
- **Interactive Applications** — Streamlined 1-click applications with instant feedback.
- **Recruiter Portal** — Post internships, inspect submissions, and track applicants.
- **Credential Verification** — Certificate ID lookup and instant verification.