# Guia Prático de Skills

Guia com situações reais e exemplos de como utilizar cada skill do repositório `skill-react`.

---

## 1. react

**Skill principal para qualquer código React.**

### Situações de uso

- Criar um novo componente funcional com TypeScript
- Implementar custom hooks para lógica reutilizável
- Decidir entre `useState`, `useReducer` ou estado derivado
- Migrar para React 19+ (usar `use()` ao invés de `useContext()`, `ref` como prop regular)
- Organizar componentes por feature (co-locação)

### Como usar

Antes de escrever qualquer componente React, consulte `SKILL.md` e leia `references/best-practices.md`. Para dúvidas sobre useEffect, leia `references/useeffect-patterns.md`.

**Exemplo — componente que estende props nativas:**

```tsx
// Conforme a skill orienta: extend native element props
interface ButtonProps extends React.ComponentProps<"button"> {
  variant?: "primary" | "secondary";
}

function Button({ variant = "primary", className, ...props }: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant} ${className ?? ""}`}
      {...props}
    />
  );
}
```

**Exemplo — quando NÃO usar useEffect (conforme `useeffect-patterns.md`):**

```tsx
// ERRADO: useEffect para derivar estado
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// CORRETO: estado derivado sem useEffect
const fullName = `${firstName} ${lastName}`;
```

---

## 2. vercel-composition-patterns

**Eliminar proliferação de boolean props e escalar componentes.**

### Situações de uso

- Componente com múltiplas props booleanas (`isThread`, `isEditing`, `isDM`)
- Construir uma biblioteca de componentes reutilizáveis
- Compartilhar estado entre componentes irmãos sem prop drilling
- Precisar da mesma UI com diferentes fontes de estado (local vs global)

### Como usar

Consulte `AGENTS.md` da skill para exemplos completos com código. Leia `rules/*.md` para regras individuais.

**Exemplo — refatorar componente monolítico para compound components:**

```tsx
// ANTES: monolítico com booleans
<Composer isThread isEditing={false} channelId="abc" showAttachments />

// DEPOIS: compound components (conforme a skill documenta)
<ThreadComposer channelId="abc" />
// ou
<EditMessageComposer messageId="xyz" />
```

**Exemplo — injeção de dependência via provider:**

```tsx
// Diferentes providers, mesma UI
// Provider A: estado local
<ForwardMessageProvider>
  <Composer.Frame>
    <Composer.Input />
    <Composer.Submit />
  </Composer.Frame>
</ForwardMessageProvider>

// Provider B: estado global sincronizado
<ChannelProvider channelId="abc">
  <Composer.Frame>
    <Composer.Input />
    <Composer.Submit />
  </Composer.Frame>
</ChannelProvider>
```

---

## 3. vercel-react-best-practices

**Otimização de performance para React e Next.js.**

### Situações de uso

- Eliminar waterfalls em data fetching (impacto CRITICAL)
- Reduzir bundle size com dynamic imports
- Otimizar re-renders com `startTransition`, `useMemo`, setState funcional
- Configurar Suspense boundaries estratégicos
- Serializar apenas o necessário em RSC boundaries

### Como usar

Consulte `AGENTS.md` da skill para as 40+ regras com exemplos. As categorias são priorizadas por impacto.

**Exemplo — eliminar waterfall (impacto CRITICAL):**

```tsx
// ERRADO: sequencial, 3 round trips
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();

// CORRETO: paralelo, 1 round trip
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments(),
]);
```

**Exemplo — lazy state initialization:**

```tsx
// ERRADO: buildSearchIndex roda em todo render
const [index, setIndex] = useState(buildSearchIndex(items));

// CORRETO: roda apenas uma vez
const [index, setIndex] = useState(() => buildSearchIndex(items));
```

---

## 4. next-best-practices

**Boas práticas específicas de Next.js.**

### Situações de uso

- Definir a estrutura de arquivos de um projeto Next.js
- Implementar RSC boundaries (detectar client components inválidos)
- Lidar com APIs async no Next.js 15+
- Configurar metadata e SEO
- Tratar erros com error boundaries por rota
- Otimizar imagens com `next/image` e fontes com `next/font`

### Como usar

Cada tópico tem seu próprio arquivo `.md` dentro da skill. Consulte o `SKILL.md` como dispatcher.

**Exemplo — file conventions (conforme `file-conventions.md`):**

```
app/
├── layout.tsx          # Layout compartilhado
├── page.tsx            # Rota /
├── loading.tsx         # UI de loading
├── error.tsx           # Error boundary
├── not-found.tsx       # 404
├── (auth)/             # Route group
│   ├── login/page.tsx
│   └── register/page.tsx
└── dashboard/
    ├── layout.tsx
    └── page.tsx
```

---

## 5. zustand

**Gerenciamento de estado client-side leve.**

### Situações de uso

- Estado compartilhado entre componentes que não é server state
- UI state global (modais, sidebars, tema, preferências)
- Substituir Context API que causa re-renders desnecessários
- Stores separadas por domínio

### Como usar

Leia `references/patterns.md` para exemplos completos.

**Exemplo — store por domínio (conforme a skill orienta):**

```tsx
import { create } from "zustand";

interface UIStore {
  sidebarOpen: boolean;
  toggleSidebar: () => void;
}

const useUIStore = create<UIStore>((set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
}));

// Uso com selector tipado (performance)
function Sidebar() {
  const open = useUIStore((s) => s.sidebarOpen);
  return open ? <nav>...</nav> : null;
}
```

---

## 6. xstate

**Máquinas de estado para lógica complexa.**

### Situações de uso

- Fluxos com múltiplos estados explícitos (ex: checkout, onboarding wizard)
- Prevenir estados impossíveis
- Orquestrar data fetching com TanStack Query
- Estado event-driven leve com `@xstate/store`

### Como usar

Consulte `references/machine-patterns.md` para máquinas de estado, `references/store-patterns.md` para stores simples e `references/query-patterns.md` para integração com TanStack Query.

**Exemplo — quando usar XState vs Zustand (conforme a skill):**

```
Decisão de estado:
├── Estado compartilhado simples (tema, sidebar) → Zustand
├── Fluxo com estados explícitos e transições → XState Machine
└── Estado event-driven leve (undo/redo, atoms) → @xstate/store
```

---

## 7. tanstack

**Ecossistema completo: Query, DB, Form, Router, Start.**

### Situações de uso

- Data fetching com cache automático (`useQuery`, `useMutation`)
- Formulários type-safe com validação Zod (`TanStack Form`)
- Roteamento file-based com type safety (`TanStack Router`)
- Server functions e SSR (`TanStack Start`)
- Collections com live queries (`TanStack DB`)

### Como usar

A skill funciona como dispatcher. Leia o `references/` correspondente à tarefa antes de escrever código.

**Exemplo — query com key factory (conforme `query-patterns.md`):**

```tsx
// Key factory pattern
const userKeys = {
  all: ["users"] as const,
  lists: () => [...userKeys.all, "list"] as const,
  detail: (id: string) => [...userKeys.all, "detail", id] as const,
};

function useUser(id: string) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => fetchUser(id),
    staleTime: 5 * 60 * 1000,
  });
}
```

---

## 8. tailwindcss

**Estilização utility-first com Tailwind CSS v4.**

### Situações de uso

- Estilizar componentes React com utilities
- Criar layouts responsivos mobile-first
- Implementar temas claro/escuro com design tokens
- Migrar de Tailwind v3 para v4

### Como usar

Leia `references/patterns.md` para padrões completos e anti-patterns.

**Exemplo — design tokens obrigatórios (conforme a skill):**

```tsx
// ERRADO: cores explícitas
<div className="bg-white text-black border-gray-200">

// CORRETO: tokens do design system
<div className="bg-background text-foreground border-border">
```

---

## 9. shadcn

**Componentes UI baseados em Radix + Tailwind.**

### Situações de uso

- Adicionar componentes UI acessíveis (Dialog, Select, Dropdown, etc.)
- Customizar componentes shadcn existentes
- Implementar temas com CSS variables
- Construir componentes compostos sobre primitives Radix

### Como usar

Leia `references/patterns.md` para padrões de styling, theming e componentes.

**Exemplo — uso correto de tokens (conforme a skill):**

```tsx
// Componente customizado usando tokens shadcn
function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className="rounded-lg border border-border bg-card p-6 text-card-foreground shadow-sm">
      {children}
    </div>
  );
}
```

---

## 10. motion + motion-react

**Animações React com Motion (ex-Framer Motion).**

### Situações de uso

- Animações de entrada/saída em listas e modais (`AnimatePresence`)
- Gestures: drag, hover, tap, pan
- Scroll animations e parallax
- Layout animations (FLIP)
- Spring physics para animações naturais

### Como usar

A skill `motion` é o guia principal com templates e scripts. A skill `motion-react` foca nos patterns de componentes React.

**Exemplo — animação de entrada com AnimatePresence:**

```tsx
import { motion, AnimatePresence } from "motion/react";

function Modal({ isOpen }: { isOpen: boolean }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          initial={{ opacity: 0, scale: 0.95 }}
          animate={{ opacity: 1, scale: 1 }}
          exit={{ opacity: 0, scale: 0.95 }}
          transition={{ type: "spring", damping: 25 }}
        >
          <p>Conteúdo do modal</p>
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

**Exemplo — Next.js App Router (conforme a skill):**

```tsx
// Usar "motion/react-client" para RSC tree-shaking
import { motion } from "motion/react-client";
```

---

## 11. fixing-motion-performance

**Corrigir jank em animações.**

### Situações de uso

- Animações CSS/WAAPI com stuttering
- Scroll-linked motion com performance ruim
- Uso incorreto de `will-change`
- Animação de propriedades que trigam layout (width, height, top, left)

### Como usar

Use como checklist de auditoria. O comando `/fixing-motion-performance <file>` revisa um arquivo contra todas as regras.

**Exemplo — princípio geral (conforme a skill):**

```css
/* ERRADO: anima propriedades que trigam layout */
.box { transition: width 0.3s, height 0.3s; }

/* CORRETO: anima apenas transform e opacity */
.box { transition: transform 0.3s, opacity 0.3s; }
```

---

## 12. vitest

**Testes unitários rápidos com API compatível com Jest.**

### Situações de uso

- Escrever testes unitários para componentes e hooks React
- Configurar mocking (vi.fn, vi.mock, vi.spyOn)
- Coverage com V8 ou Istanbul
- Snapshots e testes concorrentes
- Configurar Vitest com Vite

### Como usar

O SKILL.md funciona como índice. Cada tópico tem seu arquivo em `references/`.

**Exemplo — estrutura de teste (conforme `core-test-api.md`):**

```tsx
import { describe, it, expect, vi } from "vitest";
import { render, screen } from "@testing-library/react";

describe("Button", () => {
  it("chama onClick ao clicar", async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Clique</Button>);
    await userEvent.click(screen.getByText("Clique"));
    expect(handleClick).toHaveBeenCalledOnce();
  });
});
```

---

## 13. a11y-testing

**Testes automatizados de acessibilidade (WCAG 2.2).**

### Situações de uso

- Adicionar testes de a11y a componentes existentes
- Configurar CI/CD gate para bloquear PRs com violações
- Testar estados interativos (modal aberto, erro, loading)
- Auditar páginas inteiras com Playwright + axe-core

### Como usar

A skill fornece patterns prontos para jest-axe (unit) e Playwright + axe-core (E2E), além de CI/CD YAML.

**Exemplo — teste unitário com jest-axe (conforme a skill):**

```tsx
import { render } from "@testing-library/react";
import { axe } from "jest-axe";

it("não tem violações de a11y", async () => {
  const { container } = render(<Button>Clique aqui</Button>);
  expect(await axe(container)).toHaveNoViolations();
});
```

**Exemplo — E2E com Playwright (conforme a skill):**

```tsx
import AxeBuilder from "@axe-core/playwright";

test("página sem violações de a11y", async ({ page }) => {
  await page.goto("/");
  const results = await new AxeBuilder({ page })
    .withTags(["wcag2a", "wcag2aa", "wcag22aa"])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

---

## 14. storybook-stories

**Stories padronizadas para Storybook.**

### Situações de uso

- Criar stories para um novo componente
- Documentar variantes e estados de um componente
- Padronizar a estrutura de stories no projeto

### Como usar

Leia `references/patterns.md` para o padrão do projeto. A skill exige uso de componentes base de `@agh/ui` e design tokens. Nunca use `tags: ["autodocs"]`.

---

## 15. hono

**APIs com Hono framework.**

### Situações de uso

- Construir uma API REST leve e rápida
- Buscar documentação Hono via CLI
- Testar requests e otimizar bundle

### Como usar

```bash
# Buscar documentação
npx @hono/cli search "middleware" --pretty

# Criar novo projeto
npx @hono/cli new my-api
```

---

## 16. elysia

**APIs type-safe com Elysia framework (Bun runtime).**

### Situações de uso

- Construir APIs com validação TypeBox
- Organizar código por feature (1 Elysia = 1 controller)
- Implementar error handling centralizado

### Como usar

Leia `references/patterns.md` para padrões completos.

**Exemplo — structure de controller (conforme a skill):**

```
src/modules/
├── users/
│   ├── index.ts      # Elysia controller (rotas)
│   └── service.ts    # business logic (sem HTTP context)
└── posts/
    ├── index.ts
    └── service.ts
```

---

## 17. drizzle-orm + drizzle-postgres

**Banco de dados com Drizzle ORM e PostgreSQL.**

### Situações de uso

- Definir schemas de banco type-safe
- Escrever queries com inferência de tipos
- Gerenciar migrations com drizzle-kit
- Otimizar performance (prepared statements, índices)
- Modelar relações (1:N, M:N, self-referencing)

### Como usar

`drizzle-orm` cobre padrões gerais. `drizzle-postgres` é específico para PostgreSQL. Ambas têm referências detalhadas em `references/`.

**Exemplo — schema (conforme a skill):**

```tsx
import { pgTable, uuid, text, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow(),
});
```

**Comandos essenciais (conforme a skill):**

```bash
npx drizzle-kit generate   # Gerar migration
npx drizzle-kit migrate    # Aplicar migrations
npx drizzle-kit push       # Push direto (apenas dev)
npx drizzle-kit studio     # Browser de banco
```

---

## 18. better-auth-best-practices

**Autenticação com Better Auth.**

### Situações de uso

- Configurar autenticação email/password em projeto TypeScript
- Integrar OAuth (Google, GitHub, etc.)
- Configurar sessões com cookie cache
- Adicionar plugins (2FA, passkeys, magic links, organizations)

### Como usar

Consulte sempre [better-auth.com/docs](https://better-auth.com/docs) como fonte primária. A skill funciona como referência rápida de configuração.

**Exemplo — setup básico (conforme a skill):**

```bash
# Variáveis de ambiente
BETTER_AUTH_SECRET=$(openssl rand -base64 32)
BETTER_AUTH_URL=https://example.com

# Aplicar schema
npx @better-auth/cli@latest migrate
```

---

## 19. building-components

**Construir componentes UI production-ready.**

### Situações de uso

- Criar componentes primitivos (Button, Input, Select)
- Implementar acessibilidade (ARIA, keyboard navigation, focus management)
- Configurar design tokens e temas
- Implementar padrão `as-child` ou polimorfismo
- Publicar no npm ou registry
- Implementar estado controlled vs uncontrolled

### Como usar

A skill tem 14 arquivos de referência em `references/`. Cada aspecto de construção de componentes tem seu arquivo dedicado.

---

## 20. tech-logos

**Logos oficiais de marcas tech.**

### Situações de uso

- Adicionar logo de parceiro numa landing page
- Construir seção "Powered by" ou "Integrations"
- UI de autenticação com logos de provedores OAuth

### Como usar

```bash
# Instalar um logo do registry Elements
npx shadcn@latest add @elements/github-logo

# Descobrir logos disponíveis
# Navegar em https://tryelements.dev/docs/logos
```

---

## 21. design-spec-extraction

**Converter screenshots/mockups em specs JSON.**

### Situações de uso

- Extrair design tokens de screenshots de Figma
- Converter mockups visuais em specs de componentes estruturadas
- Criar documentação de handoff para desenvolvedores
- Fazer reverse-engineering de design de websites existentes

### Como usar

A skill usa uma arquitetura de 7 passes com output em formato JSON seguindo o padrão W3C Design Tokens Community Group (DTCG).

---

## Tabela de Decisão Rápida

| Cenário | Skill(s) a consultar |
|---------|---------------------|
| Criar componente React | `react`, `building-components` |
| Estilizar componente | `tailwindcss`, `shadcn` |
| Adicionar animação | `motion-react`, `motion` |
| Corrigir jank em animação | `fixing-motion-performance` |
| Data fetching com cache | `tanstack` (query-patterns) |
| Formulário com validação | `tanstack` (form-patterns) |
| Estado client compartilhado | `zustand` |
| Fluxo com estados complexos | `xstate` |
| Escrever testes unitários | `vitest` |
| Testar acessibilidade | `a11y-testing` |
| Documentar componente | `storybook-stories` |
| API backend leve | `hono` ou `elysia` |
| Schema de banco de dados | `drizzle-orm`, `drizzle-postgres` |
| Autenticação | `better-auth-best-practices` |
| Projeto Next.js | `next-best-practices`, `vercel-react-best-practices` |
| Refatorar componente grande | `vercel-composition-patterns` |
| Performance React/Next.js | `vercel-react-best-practices` |
| Extrair specs de design | `design-spec-extraction` |
| Adicionar logos de marcas | `tech-logos` |
