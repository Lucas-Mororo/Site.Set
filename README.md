# Site.Set

## Descrição do projeto

**Site.Set** é uma aplicação Next.js moderna em TypeScript que funciona como:

- landing page de um serviço de afiliados e vendas online
- blog com posts em Markdown usando Contentlayer
- exemplo de site com layout responsivo e design escuro

O projeto utiliza:

- Next.js 15 (App Router)
- React 19
- Tailwind CSS
- Contentlayer para transformar posts Markdown em dados estáticos
- React Markdown + Remark GFM para renderizar conteúdo de post
- `next/image` para imagens otimizadas

## Nome sugerido

**Site.Set** – Landing Page de afiliados com blog integrado.

## O que o projeto faz

- Página inicial (`/`) com seções de hero, features, suporte e depoimentos.
- Página de blog (`/blog`) que lista posts carregados de arquivos Markdown em `posts/`.
- Página de post individual (`/blog/[slug]`) gerada a partir dos dados do post.
- Busca de posts pelo título no `/blog` usando query string `?q=`.

> Observação: o botão “Criar loja grátis” aponta para `/criar-loja`, que atualmente funciona como rota de exemplo/placeholder.

## Estrutura principal

- `src/app/`
  - `page.tsx` → página inicial que renderiza `LandingPage`
  - `blog/page.tsx` → lista de posts do blog
  - `blog/[slug]/page.tsx` → página individual de cada post
  - `layout.tsx` → layout raiz com `Layout` e estilos globais
- `src/templates/landing-page/` → componentes da landing page
- `src/templates/blog/` → componentes e páginas do blog
- `src/components/` → componentes reutilizáveis (`avatar`, `markdown`, `search`, `ui`, etc.)
- `posts/` → arquivos Markdown com posts
- `contentlayer.config.ts` → configuração de Contentlayer para carregar posts
- `public/` → imagens e assets públicos

## Como rodar localmente

### 1. Instalar dependências

Use o gerenciador de pacotes que preferir. Este projeto já tem `pnpm-lock.yaml`, então o recomendado é:

```bash
pnpm install
```

### 2. Rodar em modo de desenvolvimento

```bash
pnpm dev
```

Depois abra no navegador:

```bash
http://localhost:3000
```

### 3. Build de produção

```bash
pnpm build
pnpm start
```

### 4. Verificar lint

```bash
pnpm lint
```

## Principais rotas

- `/` → Landing page principal
- `/blog` → lista de posts do blog com busca
- `/blog/[slug]` → página de post único
- `/api/hello` → rota API existente em `src/pages/api/hello.ts` (legacy / exemplo)

## Como funciona o blog

1. Os posts ficam em `posts/` como arquivos Markdown (`.md`).
2. Cada post precisa de frontmatter com:
   - `title`
   - `date`
   - `description`
   - `image`
   - `author.name`
   - `author.avatar`
3. O `contentlayer.config.ts` define o tipo `Post` e cria o `slug` automaticamente.
4. `src/app/blog/page.tsx` importa `allPosts` de `contentlayer/generated` e ordena os posts por data.
5. `src/app/blog/[slug]/page.tsx` usa `generateStaticParams` para gerar as rotas e renderiza o template `PostPage`.
6. O componente `Markdown` renderiza o corpo do post com conteúdo convertido pelo Contentlayer.

## Como adicionar um novo post

1. Crie um novo arquivo em `posts/`, por exemplo `terceiro-post.md`.
2. Preencha o frontmatter com os campos obrigatórios.
3. Adicione o conteúdo em Markdown abaixo do frontmatter.
4. Rode o projeto novamente; o Next.js e Contentlayer atualizarão o conteúdo.

## Tecnologias e bibliotecas usadas

- `next`
- `react`
- `react-dom`
- `contentlayer`
- `react-markdown`
- `remark-gfm`
- `tailwindcss`
- `postcss`
- `lucide-react`
- `class-variance-authority`
- `clsx`
- `tailwind-merge`

## Observações finais

Este projeto é um ótimo ponto de partida para criar um site de afiliado com blog integrado e estilo moderno. Você pode estender com:

- rota de criação de loja real (`/criar-loja`)
- cadastro de produtos e afiliados
- página de login ou painel administrativo
- suporte a mais posts e categorias

Se quiser, posso também ajudar a transformar esse projeto em uma loja de afiliados completa com painel de gerenciamento. 