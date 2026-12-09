# NovaX Agency

[![Live demo](https://img.shields.io/badge/Live_Demo-Visit_Site-06b6d4?style=for-the-badge)](https://pixel-perfect-agency-gamma.vercel.app/)

NovaX is a polished, responsive agency website for brands seeking strategy, marketing, and digital development services. The site presents the agency's expertise, work process, portfolio, pricing, testimonials, and frequently asked questions through a consistent dark, gradient-focused visual system.

## Features

- Responsive landing page with animated sections and scroll reveal effects
- Dedicated service pages for SEO, performance marketing, mobile development, social media, web development, and CMS development
- About, careers, blog, contact, and 404 pages
- Dynamic service routes driven by `src/data/services.ts`
- Animated counters and statistics
- shadcn/ui primitives with Radix UI
- Framer Motion transitions and Tailwind CSS styling
- Vitest and Testing Library setup

## Tech Stack

- React 18
- TypeScript
- Vite 5
- React Router 6
- Tailwind CSS 3
- shadcn/ui and Radix UI
- Framer Motion
- TanStack React Query
- React Hook Form and Zod
- Vitest and jsdom

## Project Structure

```text
src/
├── assets/          # Local visual assets
├── components/
│   ├── sections/    # Landing-page and shared layout sections
│   ├── ui/          # shadcn/ui and Radix UI components
│   ├── NavLink.tsx
│   └── PageHero.tsx
├── data/
│   └── services.ts  # Service names, descriptions, features, and benefits
├── hooks/           # Mobile, toast, reveal, and counter hooks
├── lib/             # Shared utilities
├── pages/           # Route-level React components
└── test/            # Vitest setup and test files
```

## Routes

| Route | Page |
| --- | --- |
| `/` | Agency landing page |
| `/services/:slug` | Individual service detail |
| `/about` | About NovaX |
| `/careers` | Careers |
| `/blog` | Agency blog |
| `/contact` | Contact page |
| `*` | 404 not found |

Available service slugs are defined in `src/data/services.ts`:

- `seo-optimization`
- `performance-marketing`
- `mobile-development`
- `social-media`
- `web-development`
- `cms-development`

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
git clone https://github.com/waleeDkhanYT/pixel-perfect-agency.git
cd pixel-perfect-agency
npm install
```

### Development

```bash
npm run dev
```

The Vite development server runs on `http://localhost:8080`.

### Production Build

```bash
npm run build
npm run preview
```

### Linting and Tests

```bash
npm run lint
npm test
npm run test:watch
```

## Deployment

The project is a Vite single-page application and can be deployed to Vercel, Netlify, GitHub Pages, or another static host.

For a fresh deployment:

```bash
npm run build
```

Publish the generated `dist/` directory. If the host supports SPA routing, configure a fallback to `index.html` so routes such as `/about` and `/services/web-development` work on direct visits.

## Development Notes

- The `@` import alias points to `src/`
- Global theme variables and utility classes are configured in `src/index.css`
- Tailwind theme extensions and animations are defined in `tailwind.config.ts`
- The contact form currently prevents submission and does not send data to a backend
- Service statistics and FAQs are mapped inside `src/pages/ServiceDetail.tsx`
- Lovable development tagging is enabled only in development mode

## Live Site

https://pixel-perfect-agency-gamma.vercel.app/
