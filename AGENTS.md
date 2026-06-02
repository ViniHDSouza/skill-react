# skill-react

**Repositório de Skills para Desenvolvimento React**
Fonte: [github.com/ViniHDSouza/skill-react](https://github.com/ViniHDSouza/skill-react)

> **Nota:**
> Este documento é destinado a agentes de IA e LLMs para orientar a seleção e
> aplicação correta das skills ao manter, gerar ou refatorar codebases React.
> Humanos também podem utilizá-lo como referência rápida.

---

## Visão Geral

Este repositório contém uma coleção de skills organizadas para assistentes de código baseados em IA. As skills são distribuídas em quatro diretórios espelhados para compatibilidade com diferentes plataformas de agentes:

- `.claude/skills/` — Claude Code
- `.agents/skills/` — Agentes genéricos
- `.github/skills/` — GitHub Copilot / Codespaces
- `.opencode/skills/` — OpenCode

O conteúdo é idêntico em todos os diretórios. Cada skill possui um `SKILL.md` como ponto de entrada e, opcionalmente, diretórios `references/`, `rules/`, `templates/` e `scripts/` com conteúdo complementar.

---

## Índice de Skills

### Categorias

| Categoria | Skills |
|-----------|--------|
| **React Core** | `react`, `vercel-composition-patterns`, `vercel-react-best-practices` |
| **Framework** | `next-best-practices` |
| **State Management** | `zustand`, `xstate`, `tanstack` |
| **Styling** | `tailwindcss`, `shadcn` |
| **Animação** | `motion`, `motion-react`, `fixing-motion-performance` |
| **Testes** | `vitest`, `a11y-testing`, `storybook-stories` |
| **Backend / API** | `hono`, `elysia` |
| **Banco de Dados** | `drizzle-orm`, `drizzle-postgres` |
| **Autenticação** | `better-auth-best-practices` |
| **Componentes** | `building-components`, `tech-logos` |
| **Design** | `design-spec-extraction` |
| **Data Fetching** | `tanstack` (Query, DB, Form, Router, Start) |

---

## Mapa de Skills

### react
- **Descrição:** Guia completo de desenvolvimento React cobrindo arquitetura de componentes, hooks, gerenciamento de estado, integração TypeScript, padrões de useEffect e testes com Vitest.
- **Quando usar:** Ao criar componentes React, custom hooks, gerenciar estado ou qualquer código frontend React. Essencial para desenvolvimento React 19+.
- **Quando NÃO usar:** React Native, frameworks não-React (Vue, Svelte, Solid), ou código backend Node.js puro.
- **Referências:** `references/best-practices.md`, `references/useeffect-patterns.md`

### vercel-composition-patterns
- **Descrição:** Padrões de composição React para escalar. Compound components, lifting state, context providers e injeção de dependência via providers.
- **Quando usar:** Ao refatorar componentes com proliferação de boolean props, construir bibliotecas de componentes reutilizáveis ou projetar APIs de componentes flexíveis.
- **Referências:** `rules/*.md`, `AGENTS.md` (com exemplos detalhados de código)

### vercel-react-best-practices
- **Descrição:** Guia de otimização de performance para React e Next.js da Vercel Engineering. 40+ regras em 8 categorias, priorizadas por impacto.
- **Quando usar:** Ao escrever, revisar ou refatorar código React/Next.js para garantir padrões ótimos de performance.
- **Categorias:** Eliminating Waterfalls (CRITICAL), Bundle Size (CRITICAL), Server-Side (HIGH), Client-Side Data (MEDIUM-HIGH), Re-render (MEDIUM), Rendering (MEDIUM), JavaScript (LOW-MEDIUM), Advanced (LOW).
- **Referências:** `rules/*.md`, `AGENTS.md` (com exemplos detalhados de código)

### next-best-practices
- **Descrição:** Boas práticas Next.js — file conventions, RSC boundaries, data patterns, async APIs, metadata, error handling, route handlers, otimização de imagem/fonte, bundling.
- **Quando usar:** Ao escrever ou revisar código Next.js.
- **Referências:** Múltiplos arquivos `.md` na raiz da skill (file-conventions, rsc-boundaries, async-patterns, data-patterns, error-handling, metadata, etc.)

### zustand
- **Descrição:** Guia de gerenciamento de estado com Zustand — organização de stores, patterns e boas práticas.
- **Quando usar:** Ao implementar gerenciamento de estado client-side com Zustand, criar stores ou gerenciar estado compartilhado entre componentes.
- **Referências:** `references/patterns.md`

### xstate
- **Descrição:** Guia para XState v5 — state machines, actors, @xstate/store e integração com TanStack Query.
- **Quando usar:** Ao implementar máquinas de estado, stores event-driven, gerenciamento de estado complexo ou integração com TanStack Query para orquestração de data fetching.
- **Referências:** `references/machine-patterns.md`, `references/store-patterns.md`, `references/query-patterns.md`

### tanstack
- **Descrição:** Guia abrangente do ecossistema TanStack — Query (cache, mutations, prefetch, SSR), DB (collections, live queries), Form (validação, campos), Router (file-based, type-safe) e Start (server functions, middleware, SSR).
- **Quando usar:** Ao trabalhar com qualquer biblioteca TanStack em projetos React/full-stack.
- **Quando NÃO usar:** Bibliotecas de dados não-TanStack (SWR, Apollo, RTK Query), ports para Solid/Svelte, ou backend puro.
- **Referências:** `references/query-patterns.md`, `references/db-patterns.md`, `references/form-patterns.md`, `references/router-patterns.md`, `references/start-patterns.md`

### tailwindcss
- **Descrição:** Guia de padrões e boas práticas para Tailwind CSS v4.
- **Quando usar:** Ao estilizar componentes com Tailwind CSS, criar layouts responsivos ou trabalhar com features do Tailwind 4.
- **Quando NÃO usar:** CSS puro, CSS-in-JS (styled-components, emotion) ou frameworks utilitários não-Tailwind.
- **Referências:** `references/patterns.md`

### shadcn
- **Descrição:** Boas práticas para construir componentes UI com shadcn/ui — customização, Radix UI primitives, design tokens e compound component patterns.
- **Quando usar:** Ao criar, customizar ou estilizar componentes com shadcn, trabalhar com Radix UI primitives ou implementar design tokens.
- **Referências:** `references/patterns.md`

### motion
- **Descrição:** Biblioteca de animação Motion (anteriormente Framer Motion) para React — gestures, scroll, spring physics, layout animations, SVG. Bundle: 2.3 KB (mini) a 34 KB (full).
- **Quando usar:** Drag-and-drop, scroll animations, modals, carousels, parallax. Troubleshoot: AnimatePresence exit, list performance, conflitos com Tailwind, Next.js "use client".
- **Referências:** `references/*.md`, `templates/*.tsx`, `rules/motion.md`, `scripts/*.sh`
- **Invocável pelo usuário:** Sim

### motion-react
- **Descrição:** Build React animations com Motion — gestures (drag, hover, tap), scroll effects, spring physics, layout animations, SVG, exit animations e motion values.
- **Quando usar:** Ao construir animações React, adicionar interações hover/tap/drag, efeitos scroll-triggered, transições de layout, animações de saída com AnimatePresence ou trabalhar com motion values e springs.
- **Referências:** `references/layout-animations.md`, `references/animation-api.md`, `references/scroll-animations.md`, `references/gestures-and-drag.md`, `references/transitions-api.md`, `references/hooks-and-motion-values.md`

### fixing-motion-performance
- **Descrição:** Corrigir problemas de performance de animações.
- **Quando usar:** Ao adicionar/alterar animações UI, refatorar interações com jank, implementar scroll-linked motion, animar layout/filters/masks/gradients ou revisar componentes com will-change/transforms.

### vitest
- **Descrição:** Framework de testes rápidos Vitest powered by Vite com API compatível com Jest.
- **Quando usar:** Ao escrever testes, fazer mocking, configurar coverage ou trabalhar com filtragem e fixtures.
- **Referências:** `references/core-*.md`, `references/features-*.md`, `references/advanced-*.md`

### a11y-testing
- **Descrição:** Testes automatizados de acessibilidade com axe-core, Playwright e jest-axe para conformidade WCAG 2.2.
- **Quando usar:** Ao adicionar ou validar testes de acessibilidade, executar checks WCAG ou auditar acessibilidade de UI.
- **Referências:** `checklists/`, `examples/`, `references/`, `templates/`

### storybook-stories
- **Descrição:** Criar, atualizar ou refatorar stories do Storybook seguindo padrões do projeto.
- **Quando usar:** Ao adicionar stories para novos componentes, atualizar stories existentes ou corrigir problemas com Storybook.
- **Quando NÃO usar:** Implementação de componentes, mudanças de design tokens, testes E2E ou documentação não-Storybook.
- **Referências:** `references/patterns.md`

### hono
- **Descrição:** Desenvolvimento eficiente de aplicações Hono usando Hono CLI — busca de documentação, referência de API, teste de requests e otimização de bundle.
- **Quando usar:** Ao desenvolver aplicações com o framework Hono.

### elysia
- **Descrição:** Guia para construir APIs com o framework Elysia — routing, validação, plugins, error handling e handlers type-safe.
- **Quando usar:** Ao construir APIs com Elysia, definir rotas, plugins ou handlers type-safe.
- **Referências:** `references/patterns.md`

### drizzle-orm
- **Descrição:** Guia de boas práticas para Drizzle ORM — schema definitions, queries, mutations, transactions, migrations e otimização de performance.
- **Quando usar:** Ao trabalhar com Drizzle ORM, schemas de banco, queries ou migrations.
- **Referências:** `references/patterns.md`

### drizzle-postgres
- **Descrição:** Boas práticas para PostgreSQL + Drizzle ORM — schemas, tabelas, índices, queries, migrations, relações, joins, transactions, connection pooling, JSONB, RLS.
- **Quando usar:** Ao escrever schemas de banco, queries, migrations ou qualquer código de banco de dados. Aplicar proativamente ao criar APIs, backends ou data models.
- **Referências:** `references/MIGRATIONS.md`, `references/POSTGRES.md`, `references/PERFORMANCE.md`, `references/QUERIES.md`, `references/CHEATSHEET.md`, `references/RELATIONS.md`, `references/SCHEMA.md`

### better-auth-best-practices
- **Descrição:** Integração com Better Auth — framework de autenticação TypeScript-first que suporta email/password, OAuth, magic links, passkeys e mais via plugins.
- **Quando usar:** Ao integrar autenticação com Better Auth em projetos TypeScript/React.

### building-components
- **Descrição:** Guia para construir componentes UI modernos, acessíveis e composáveis.
- **Quando usar:** Ao construir novos componentes UI, implementar acessibilidade, criar APIs composáveis, configurar design tokens, publicar no npm/registry ou escrever documentação.
- **Referências:** `references/definitions.mdx`, `references/principles.mdx`, `references/accessibility.mdx`, `references/composition.mdx`, `references/as-child.mdx`, `references/polymorphism.mdx`, `references/types.mdx`, `references/state.mdx`, `references/design-tokens.mdx`, `references/styling.mdx`, `references/docs.mdx`, `references/npm.mdx`, `references/registry.mdx`, `references/data-attributes.mdx`, `references/marketplaces.mdx`

### tech-logos
- **Descrição:** Instalar logos oficiais de marcas tech do registry Elements.
- **Quando usar:** Quando o usuário precisa de logos para empresas tech (Clerk, Vercel, GitHub, etc.), provedores AI (OpenAI, Anthropic), plataformas sociais ou assets de marca.
- **Quando NÃO usar:** Logos personalizados, bibliotecas de ícones genéricos (Lucide, Heroicons) ou assets de marketing.

### design-spec-extraction
- **Descrição:** Extrair especificações de design production-ready em JSON a partir de inputs visuais usando arquitetura serial de 7 passes com cross-validation.
- **Quando usar:** Ao extrair design tokens de exports Figma/screenshots, converter mockups em specs estruturadas, criar documentação de handoff ou fazer reverse-engineering de UIs.

---

## Classificação por Origem (skills-lock.json)

| Origem | Skills |
|--------|--------|
| **mine** (autor: Pedro Nauck) | react, tailwindcss, storybook-stories, tech-logos, tanstack |
| **curated** (verificadas) | vercel-composition-patterns, vercel-react-best-practices, zustand, xstate, shadcn, next-best-practices, vitest, hono |
| **community** (contribuições) | building-components, motion, motion-react, fixing-motion-performance, design-spec-extraction, a11y-testing, elysia, drizzle-orm, drizzle-postgres, better-auth-best-practices |

---

## Regras para Agentes

1. **Leia o SKILL.md antes de produzir output.** Cada skill define o que ler em `references/` — essas referências são o contrato, não material complementar.
2. **Não misture skills incompatíveis.** Por exemplo, não use padrões de Zustand quando o projeto usa XState, ou SWR quando TanStack Query está configurado.
3. **Respeite os "Quando NÃO usar".** Cada skill documenta seus limites explicitamente.
4. **Skills com `user-invocable: true`** podem ser acionadas diretamente pelo usuário via comando slash (ex: `/motion`).
5. **Skills com `user-invocable: false`** são aplicadas automaticamente pelo agente quando detecta contexto relevante.
6. **Priorize as referências sobre o conteúdo inline.** O SKILL.md frequentemente é um dispatcher — os patterns completos estão nos arquivos de referência.

---

## Referências

- Repositório fonte de skills: [github.com/pedronauck/skills](https://github.com/pedronauck/skills)
- Documentação React: [react.dev](https://react.dev)
- Documentação Next.js: [nextjs.org](https://nextjs.org)
- Documentação Vitest: [vitest.dev](https://vitest.dev)
- Documentação Motion: [motion.dev](https://motion.dev)
- Documentação TanStack: [tanstack.com](https://tanstack.com)
- Documentação Tailwind CSS: [tailwindcss.com](https://tailwindcss.com)
- Documentação shadcn/ui: [ui.shadcn.com](https://ui.shadcn.com)
- Documentação Better Auth: [better-auth.com/docs](https://better-auth.com/docs)
- Documentação Drizzle ORM: [orm.drizzle.team](https://orm.drizzle.team)
- Documentação Hono: [hono.dev](https://hono.dev)
- Documentação Elysia: [elysiajs.com](https://elysiajs.com)
