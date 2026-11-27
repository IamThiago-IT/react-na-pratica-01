# nivo.video — Painel de Tags

> Projeto de estudo do curso **React na Prática** (Rocketseat): recriação da área administrativa da plataforma fictícia **nivo.video**, com listagem, busca e paginação de tags.

<p>
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="TanStack Query" src="https://img.shields.io/badge/TanStack_Query-5-FF4154?logo=reactquery&logoColor=white" />
  <img alt="Versão" src="https://img.shields.io/badge/versão-0.1.0-14B8A6" />
</p>

---

## 📌 Sobre o projeto

O **nivo.video** é uma plataforma de vídeos usada como estudo de caso do curso. Este repositório implementa o painel de **Tags**, onde é possível:

- Visualizar as tags cadastradas em uma tabela;
- Filtrar tags pelo título;
- Navegar entre páginas de resultados;
- Manter filtro e página na URL (links compartilháveis e recarregáveis).

Os dados vêm de uma **API mock** local servida pelo `json-server` a partir do arquivo [`server.json`](./server.json), que contém 200 registros de tags.

## ✨ Funcionalidades

- [x] Layout dark com fonte Inter
- [x] Header com seleção de workspace/projeto
- [x] Abas de navegação (Uploads, Tags, Settings, Developers)
- [x] Tabela de tags com quantidade de vídeos
- [x] Busca por título com botão **Filter**
- [x] Paginação (primeira, anterior, próxima, última)
- [x] Estado de filtro e página sincronizado com a query string
- [x] Cache e estados de carregamento com TanStack Query (`keepPreviousData`)
- [x] Componentes de UI próprios (Button, Input, Badge, Table, Select)

## 🧱 Stack

| Camada         | Tecnologia                                                                 |
| -------------- | -------------------------------------------------------------------------- |
| UI             | [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) |
| Build          | [Vite 5](https://vitejs.dev/)                                              |
| Estilo         | [Tailwind CSS 3](https://tailwindcss.com/) + [tailwind-variants](https://www.tailwind-variants.org/) + [tailwind-merge](https://github.com/dcastil/tailwind-merge) |
| Dados          | [TanStack Query 5](https://tanstack.com/query)                             |
| Rotas          | [React Router 6](https://reactrouter.com/)                                 |
| Componentes    | [Radix UI Select](https://www.radix-ui.com/) + [Lucide Icons](https://lucide.dev/) |
| API mock       | [json-server 1 alpha](https://github.com/typicode/json-server)             |
| Gerenciador    | [pnpm](https://pnpm.io/)                                                   |

## 🗂️ Estrutura

```text
.
├── server.json                  # Base mock (200 tags) usada pelo json-server
├── index.html                   # Shell da aplicação
├── src
│   ├── app.tsx                  # Página principal: busca, tabela e paginação
│   ├── main.tsx                 # Providers (Query Client + Router)
│   ├── index.css                # Diretivas do Tailwind
│   ├── assets
│   │   └── logo-nivo.svg
│   ├── components
│   │   ├── header.tsx           # Cabeçalho da aplicação
│   │   ├── tabs.tsx             # Navegação por abas
│   │   ├── pagination.tsx       # Controles de paginação
│   │   └── ui                   # Design system local
│   │       ├── badge.tsx
│   │       ├── button.tsx
│   │       ├── input.tsx
│   │       ├── select.tsx
│   │       └── table.tsx
│   └── hooks
│       └── use-debounce-value.ts
└── ...                          # Configurações de Vite, TS, ESLint e Tailwind
```

## 🚀 Como executar

### Pré-requisitos

- [Node.js 18+](https://nodejs.org/)
- [pnpm](https://pnpm.io/installation) (`npm i -g pnpm`)

### Passo a passo

```bash
# 1. Instale as dependências
pnpm install

# 2. Suba a API mock (terminal 1)
pnpm server

# 3. Suba a aplicação (terminal 2)
pnpm dev
```

Acesse **http://localhost:5173**.

> A API mock roda em **http://localhost:3333** e é obrigatória: a tela consulta `GET /tags` nessa porta.

## 📜 Scripts

| Comando        | Descrição                                                    |
| -------------- | ------------------------------------------------------------ |
| `pnpm dev`     | Inicia o servidor de desenvolvimento do Vite (porta 5173)     |
| `pnpm build`   | Checagem de tipos (`tsc`) + build de produção em `dist/`      |
| `pnpm preview` | Pré-visualiza o build de produção                             |
| `pnpm lint`    | Executa o ESLint em arquivos `.ts` e `.tsx`                   |
| `pnpm server`  | Sobe o `json-server` com `server.json` na porta 3333          |

## 🔌 API mock

O `json-server` expõe o recurso `/tags` com suporte a paginação e filtro:

```http
GET http://localhost:3333/tags?_page=1&_per_page=10&title=React
```

Resposta (formato do json-server v1):

```json
{
  "first": 1,
  "prev": null,
  "next": 2,
  "last": 20,
  "pages": 20,
  "items": 200,
  "data": [
    { "id": "e0a1", "title": "React", "amountOfVideos": 85 }
  ]
}
```

| Parâmetro   | Descrição                                  |
| ----------- | ------------------------------------------ |
| `_page`     | Número da página (começa em `1`)           |
| `_per_page` | Itens por página                           |
| `title`     | Filtro por título (correspondência parcial) |

## 🧭 Decisões de implementação

- **URL como fonte de verdade**: `page` e `filter` vivem na query string via `useSearchParams`, então o estado sobrevive a reloads e pode ser compartilhado por link.
- **`keepPreviousData`**: ao trocar de página, os dados anteriores permanecem visíveis até a nova resposta chegar, evitando “piscadas” na tabela.
- **Design system local**: componentes pequenos e compostos (`Button`, `Input` com contexto de variante, `Table`) usando `tailwind-variants` para variantes tipadas.
- **Cliente HTTP mínimo**: `fetch` direto dentro do `queryFn`, sem camada de serviço — adequado ao escopo didático do projeto.

## ⚠️ Limitações conhecidas

- A busca só é aplicada ao clicar em **Filter** (o hook `useDebounceValue` existe, mas ainda não está conectado ao campo).
- O seletor **Rows per page** é apenas visual: o valor `10` está fixo na requisição e no rodapé.
- O `queryFn` inclui um atraso artificial de 2s para evidenciar os estados de carregamento.
- `src/app.tsx` importa `useDebounceValue` sem utilizá-lo; com `noUnusedLocals` habilitado, `pnpm build` falha até o import ser removido ou o hook ser usado.
- Não há testes automatizados.
- Os dados do header (usuário, workspace, projeto) são estáticos.

## 🗺️ Roadmap

- [ ] Conectar a busca ao `useDebounceValue` (busca conforme digitação)
- [ ] Implementar “Rows per page” de verdade
- [ ] Estados de erro e *empty state* na tabela
- [ ] Ações do menu de cada linha (editar/excluir)
- [ ] Exportação de dados
- [ ] Testes com Vitest + Testing Library
- [ ] Variáveis de ambiente para a URL da API

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feat/minha-feature`
3. Commit seguindo [Conventional Commits](https://www.conventionalcommits.org/): `git commit -m "feat: minha feature"`
4. Envie: `git push origin feat/minha-feature`
5. Abra um Pull Request

## 📄 Licença

Projeto de **uso educacional**, baseado no curso [React na Prática](https://github.com/rocketseat-education/react-na-pratica) da Rocketseat. Não possui licença própria de distribuição.
