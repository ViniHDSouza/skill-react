# skill-react — Claude Code

**Skills de desenvolvimento React e ecossistema moderno**
Skills organizadas em buckets dentro de `skills/`. Instale todas ou escolha por bucket/skill.

> Instrucoes completas em `AGENTS.md`. Exemplos praticos em `GUIA-SKILLS.md`.

---

## Regras para Claude Code

1. Skills estao em `skills/<bucket>/<skill>/` — carregue o `SKILL.md` antes de gerar codigo.
2. `react` e a skill base — sempre carregar para qualquer tarefa React.
3. Consulte `GUIA-SKILLS.md` para exemplos praticos em portugues.
4. Skills sao auto-contidas e nao dependem de fontes externas.
5. Para projetos Next.js, carregar `next-best-practices` junto com `react`.

---

## Skills Disponiveis

| Bucket | Skills |
|--------|--------|
| `core/` | `react`, `vercel-composition-patterns`, `vercel-react-best-practices`, `next-best-practices` |
| `state/` | `zustand`, `xstate`, `tanstack` |
| `ui/` | `tailwindcss`, `shadcn`, `building-components`, `tech-logos` |
| `animation/` | `motion`, `motion-react`, `fixing-motion-performance` |
| `testing/` | `vitest`, `a11y-testing`, `storybook-stories` |
| `backend/` | `hono`, `elysia`, `drizzle-orm`, `drizzle-postgres`, `better-auth-best-practices` |
| `design/` | `design-spec-extraction` |

---

## Instalacao

```bash
# Todas as skills
npx skills add https://github.com/ViniHDSouza/skill-react

# Um bucket especifico
npx skills add ViniHDSouza/skill-react/skills/core

# Uma skill especifica
npx skills add ViniHDSouza/skill-react/skills/state --skill zustand
```

---

## Compatibilidade

| Ferramenta | Arquivo de instrucoes | Skills |
|------------|----------------------|--------|
| Claude Code | `CLAUDE.md` (este) | `skills/` |
| OpenCode | `AGENTS.md` | `skills/` |
| VSCode | `.vscode/settings.json` | `skills/` |
