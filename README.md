# skill-react

[![skills.sh](https://skills.sh/b/ViniHDSouza/skill-react)](https://skills.sh/ViniHDSouza/skill-react)

A curated collection of **23 agent skills** for modern React development — covering React core, Next.js, state management, UI/styling, animations, testing, backend APIs, databases, authentication, and design extraction.

## Installation

### Quick install (recommended)

```bash
npx skills add https://github.com/ViniHDSouza/skill-react
```

### Install a single bucket

```bash
npx skills add ViniHDSouza/skill-react/skills/core
npx skills add ViniHDSouza/skill-react/skills/state
npx skills add ViniHDSouza/skill-react/skills/ui
npx skills add ViniHDSouza/skill-react/skills/animation
npx skills add ViniHDSouza/skill-react/skills/testing
npx skills add ViniHDSouza/skill-react/skills/backend
npx skills add ViniHDSouza/skill-react/skills/design
```

Pin a specific skill:

```bash
npx skills add ViniHDSouza/skill-react/skills/state --skill zustand
```

### Compatibility

| Agent | Instructions | Skills |
|---|---|---|
| **Claude Code** | `CLAUDE.md` | `skills/` |
| **OpenCode** | `AGENTS.md` | `skills/` |
| **VS Code** | `.vscode/settings.json` | `skills/` (via AI extensions) |

## Skill Catalog

### React Core

- **[React Completo](./skills/core/react)** — Components, hooks, state, TypeScript, useEffect, testing
- **[Composição Vercel](./skills/core/vercel-composition-patterns)** — React composition patterns that scale
- **[Performance Vercel](./skills/core/vercel-react-best-practices)** — React/Next.js optimization from Vercel Engineering
- **[Next.js Boas Práticas](./skills/core/next-best-practices)** — RSC, data patterns, metadata, error handling

### State Management

- **[Zustand](./skills/state/zustand)** — Store organization and state patterns
- **[XState](./skills/state/xstate)** — State machines, actors, @xstate/store
- **[TanStack](./skills/state/tanstack)** — Query, DB, Form, Router, Start

### UI & Styling

- **[Tailwind CSS](./skills/ui/tailwindcss)** — Tailwind CSS v4 patterns
- **[shadcn/ui](./skills/ui/shadcn)** — shadcn/ui component best practices
- **[Construir Componentes](./skills/ui/building-components)** — Accessible, composable UI components
- **[Logos Técnicos](./skills/ui/tech-logos)** — Official tech brand logos from Elements registry

### Animation

- **[Motion](./skills/animation/motion)** — Framer Motion animations, gestures, scroll
- **[Motion React](./skills/animation/motion-react)** — Motion for React with exit animations
- **[Performance Motion](./skills/animation/fixing-motion-performance)** — Fix animation performance issues

### Testing

- **[Vitest](./skills/testing/vitest)** — Fast unit testing with Vite
- **[Acessibilidade](./skills/testing/a11y-testing)** — axe-core, Playwright, WCAG compliance
- **[Storybook](./skills/testing/storybook-stories)** — Create/update Storybook stories

### Backend & Auth

- **[Hono](./skills/backend/hono)** — Hono framework applications
- **[Elysia](./skills/backend/elysia)** — Elysia APIs with type-safe handlers
- **[Drizzle ORM](./skills/backend/drizzle-orm)** — Schema, queries, migrations
- **[Drizzle PostgreSQL](./skills/backend/drizzle-postgres)** — PostgreSQL with Drizzle
- **[Better Auth](./skills/backend/better-auth-best-practices)** — TypeScript authentication framework

### Design

- **[Extração de Design](./skills/design/design-spec-extraction)** — Extract JSON design specs from visual inputs

## Structure

```
skills/
  core/           # React, Next.js, composition, performance
  state/          # Zustand, XState, TanStack
  ui/             # Tailwind, shadcn, components, logos
  animation/      # Motion (Framer Motion)
  testing/        # Vitest, a11y, Storybook
  backend/        # Hono, Elysia, Drizzle, Better Auth
  design/         # Design spec extraction
```

## License

MIT
