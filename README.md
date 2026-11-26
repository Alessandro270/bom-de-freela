# Bom de Freela

![Nuxt](https://img.shields.io/badge/Nuxt-4-00DC82?logo=nuxtdotjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)

**Bom de Freela** é uma interface web para uma plataforma angolana de contratação de freelancers. O projeto reúne uma experiência pública, áreas privadas para clientes e freelancers e um painel administrativo, com interface responsiva em português.

> **Estado atual:** MVP/frontend. A navegação e as telas estão implementadas, mas os dados são estáticos ou demonstrativos. Ainda não há autenticação real, API, banco de dados, persistência ou middlewares configurados neste repositório.

## Funcionalidades

### Área pública

- Landing page com apresentação da plataforma e chamadas para ação
- Categorias: desenvolvimento, design, marketing, redação, suporte administrativo e consultoria
- Apresentação de benefícios, funcionamento e propostas de trabalho
- Telas de login e criação de conta

### Clientes

- Perfil do cliente e edição de informações
- Criação de propostas com categoria, subcategoria, habilidades, preço e prazo
- Consulta e gestão visual de propostas publicadas
- Projetos associados a freelancers
- Avaliações de profissionais contratados

### Freelancers

- Perfil público com cargo, classificação e habilidades
- Experiência profissional e competências
- Projetos em curso e concluídos
- Propostas enviadas e respetivos estados
- Avaliações recebidas

### Descoberta e administração

- Listagem e filtros de freelancers por categoria, disponibilidade e avaliação
- Perfis públicos e históricos de projetos de clientes e freelancers
- Notificações e configurações da conta
- Dashboard administrativo com KPIs e atividade recente
- Gestão visual de contas, clientes, freelancers, projetos e propostas
- Fluxo visual de aprovação/rejeição de comprovativos

## Módulos principais

| Módulo | Responsabilidade |
|---|---|
| Landing page | Apresenta o produto, categorias, benefícios e chamadas de adesão |
| Autenticação (UI) | Formulários de login e cadastro |
| Marketplace | Busca, criação e consulta de propostas e detalhes |
| Perfis | Informações públicas e privadas de clientes e freelancers |
| Projetos | Exibição de projetos e estados no contexto de cada perfil |
| Avaliações | Interface para avaliações e classificações |
| Experiência e habilidades | Gestão visual do histórico profissional e competências |
| Notificações | Interface de notificações da conta |
| Administração | Gestão de usuários, conteúdo e pagamentos |

## Páginas e rotas

O Nuxt gera as rotas automaticamente a partir de [`app/pages`](/home/alexen267/Documents/bom-de-freela/app/pages).

| Área | Principais rotas |
|---|---|
| Pública | `/`, `/auth/login`, `/auth/sign-up` |
| Aplicação | `/app`, `/app/account`, `/app/account/settings`, `/app/notifications` |
| Propostas | `/app/proposals`, `/app/proposals/:id` |
| Freelancers | `/app/freelancers`, `/app/freelancers/:id`, `/app/freelancers/:id/experience`, `/app/freelancers/:id/skills`, `/app/freelancers/:id/reviews` |
| Clientes | `/app/clients`, `/app/clients/:id`, `/app/clients/:id/projects`, `/app/clients/:id/reviews` |
| Perfil de cliente | `/app/profile/client`, `/app/profile/client/projects`, `/app/profile/client/projects/:id`, `/app/profile/client/proposals`, `/app/profile/client/proposals/new`, `/app/profile/client/proposals/:id`, `/app/profile/client/reviews` |
| Perfil de freelancer | `/app/profile/freelancer`, `/app/profile/freelancer/projects`, `/app/profile/freelancer/projects/:id`, `/app/profile/freelancer/proposals`, `/app/profile/freelancer/skills`, `/app/profile/freelancer/experience`, `/app/profile/freelancer/reviews` |
| Administração | `/admin`, `/admin/accounts`, `/admin/clients`, `/admin/freelancers`, `/admin/projects`, `/admin/proposals`, `/admin/bills` |

## Tecnologias

- **Nuxt 4.4** — framework Vue, roteamento baseado em arquivos e SSR/build
- **Vue 3.5** — composição reativa dos componentes
- **TypeScript** — tipagem das configurações e componentes
- **Nuxt UI 4** — biblioteca de componentes de interface
- **Tailwind CSS 4** — estilização utilitária e tema visual
- **Sass 1.98** — suporte a estilos pré-processados
- **Nuxt Icon / Iconify** — iconografia da interface
- **Vue Router 5** — navegação integrada ao Nuxt
- **Vite** — servidor de desenvolvimento e empacotamento

O tema principal usa a cor `brand`, tipografia Noto Sans/Google Sans/Josefin Sans e componentes adaptados para os modos claro e escuro.

## Arquitetura e organização

```text
bom-de-freela/
├── app/
│   ├── assets/       # CSS global e imagens
│   ├── components/   # Componentes compartilhados e por domínio
│   │   ├── layout/   # Cabeçalhos, rodapé e layout público
│   │   ├── ui/       # Botões, entradas e elementos reutilizáveis
│   │   ├── app/      # Navegação e componentes da área privada
│   │   └── admin/    # Navegação e componentes administrativos
│   ├── layouts/      # Layouts default, app, auth e admin
│   └── pages/        # Rotas públicas, privadas e administrativas
├── public/           # Arquivos estáticos públicos
├── nuxt.config.ts    # Configuração do Nuxt, módulos e Vite
├── tailwind.config.ts # Configuração Tailwind complementar
├── app.config.ts     # Identidade visual do Nuxt UI
├── package.json      # Dependências e scripts
└── implementation_plan.md
```

### Layouts

- `default`: estrutura pública com cabeçalho e rodapé
- `auth`: apresentação lateral e formulário de acesso/cadastro
- `app`: área privada com cabeçalho principal e rodapé
- `admin`: painel administrativo com cabeçalho e barra lateral

## Dados e schemas

O projeto não contém, atualmente:

- pasta `server/` ou endpoints HTTP
- schema Prisma, Drizzle, SQL ou outro esquema de banco de dados
- Pinia ou stores persistentes
- middleware de autenticação/autorização
- composables de acesso à API
- integração real com login, cadastro ou pagamentos

Os dados são definidos diretamente nos componentes por arrays, objetos e placeholders Vue. Componentes como `UForm`, `UInput`, `UModal` e `UTable` representam os fluxos da interface, mas não possuem persistência nem chamadas HTTP.

As entidades de domínio visíveis incluem:

- Conta e perfil
- Cliente
- Freelancer
- Projeto
- Proposta
- Habilidade
- Experiência
- Avaliação
- Notificação
- Comprovativo de pagamento

Ainda não existem modelos ou schemas centralizados para essas entidades.

## Pré-requisitos

- Node.js 18 ou superior
- npm

## Instalação e execução

```bash
npm install
npm run dev
```

A aplicação ficará disponível em `http://localhost:3000`.

## Scripts disponíveis

| Comando | Finalidade |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera o build de produção |
| `npm run generate` | Gera o projeto como site estático |
| `npm run preview` | Executa localmente o resultado do build |
| `npm run postinstall` | Executa `nuxt prepare` após a instalação |

## Build e preview

```bash
npm run build
npm run preview
```

Para gerar uma versão estática:

```bash
npm run generate
```

## Próximos passos técnicos

- Criar backend REST ou GraphQL
- Adicionar autenticação e controle de roles
- Implementar schemas e persistência de dados
- Conectar os formulários e tabelas à API
- Adicionar validação de formulários
- Criar stores centralizadas e middlewares de acesso
- Persistir propostas, projetos, avaliações e notificações
- Integrar pagamentos e aprovação de comprovativos
- Adicionar testes unitários, de componentes e end-to-end

## Licença

Nenhuma licença foi definida no repositório até o momento.
