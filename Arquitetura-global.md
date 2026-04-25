# Introdução

O StarDust é estruturado como um projeto monorepo, uma estratégia em que múltiplas aplicações e pacotes coexistem em um único repositório de código-fonte. Essa abordagem facilita compartilhamento de código, padronização arquitetural, reutilização de contratos e evolução coordenada entre as partes do sistema. Dentro do monorepo, o StarDust é dividido em duas grandes categorias: aplicações (`apps`) e pacotes (`packages`).

As aplicações são os pontos de entrada executáveis do sistema, isto é, os projetos que expõem funcionalidades para usuários, administradores, integrações externas ou rotinas de backend. Já os pacotes concentram capacidades compartilhadas, como regras de negócio, validações, templates e implementação da linguagem usada no ambiente de programação. Essa divisão promove uma arquitetura mais modular, consistente e escalável, mantendo o `core` como centro do domínio e as aplicações como adaptadores ao redor dele.

## Pacotes

- `core`, pacote destinado a concentrar toda a regra de negócio do StarDust, com entidades, estruturas, agregados, eventos, interfaces e casos de uso.
- `validation`, pacote responsável por conter os schemas de validação e transformação de dados compartilhados entre as aplicações, utilizando [Zod](https://zod.dev/).
- `email`, pacote responsável pela construção de templates de e-mail com [React Email](https://react.email/) para envio transacional.
- `lsp`, pacote responsável pela implementação da linguagem Delegua e dos recursos necessários para análise e execução de código no ecossistema do StarDust.

## Aplicações

- `web`, aplicação principal do StarDust para os usuários finais. É construída com [Next.js](https://nextjs.org/), React e Server Components, concentrando a interface pública da plataforma.
- `server`, aplicação backend do StarDust, construída com [Hono](https://hono.dev/) e Node.js. Ela expõe a API REST, o endpoint MCP autenticado em `/mcp`, integra serviços externos e executa jobs assíncronos via Inngest.
- `studio`, aplicação administrativa interna do StarDust, construída com [React Router](https://reactrouter.com/) e Vite, usada para gestão de conteúdo, operação e suporte aos fluxos internos.

> A aplicação `server` é a principal borda de integração entre o domínio do StarDust e serviços externos, concentrando persistência, fila, providers e a exposição de tools MCP quando necessário.


## Serviços externos

Serviços externos são sistemas, APIs ou plataformas de terceiros com os quais alguma aplicação do StarDust se comunica para realizar funcionalidades que não pertencem ao domínio puro e, por isso, ficam fora do repositório principal.

- **[Supabase](https://supabase.com/)**, serviço que fornece a base de persistência e recursos de backend do StarDust, incluindo PostgreSQL, autenticação e storage.
- **[Inngest](https://www.inngest.com/)**, serviço utilizado para processamento assíncrono, execução de jobs e workflows baseados em eventos.
- **[Upstash](https://upstash.com/)**, utilizado em cenários de cache e recursos vetoriais no backend.
- **[Resend](https://resend.com/)**, serviço utilizado para envio de e-mails transacionais.
- **[Sentry](https://sentry.io/)**, serviço utilizado para telemetria e monitoramento de erros.
- **Provedores de IA**, utilizados pelo `server` para fluxos de agentes, tools e integrações apoiadas por runtime de IA.


## System Design

System Design é o processo de planejar e arquitetar a estrutura de um sistema de software, isto é, como diferentes partes do sistema funcionam juntas para resolver um problema real com organização, escalabilidade e confiabilidade. No caso do StarDust, o desenho global parte de um monorepo com arquitetura hexagonal, onde o `core` define contratos e regras de negócio, e as aplicações implementam os adaptadores necessários para UI, HTTP, fila, banco, MCP e integrações externas.

Em termos gerais:

- `web` e `studio` consomem contratos e serviços para expor interfaces aos usuários.
- `server` centraliza entrada HTTP, jobs assíncronos, providers, acesso ao banco e integrações MCP.
- `packages` compartilham capacidades reutilizáveis entre as aplicações, evitando duplicação de lógica e divergência de contratos.

A seguir segue o diagrama do system design atual do StarDust.

<img width="1320" height="540" alt="image" src="https://github.com/user-attachments/assets/850b89b9-2f3c-4303-b4f5-4d577adae35f" />

## Ferramentas para desenvolvimento

Ferramentas de desenvolvimento são recursos como programas, bibliotecas e serviços que ajudam no desenvolvimento, teste, manutenção, build e operação do software. As ferramentas atualmente utilizadas no desenvolvimento das aplicações e pacotes do StarDust são:

- Editor de código: **[Visual Studio Code](https://code.visualstudio.com/)**
- Executor de testes automatizados: **[Jest](https://jestjs.io/pt-BR/)**
- Organizador do monorepo: **[Turborepo](https://turbo.build/)**
- Controle de versionamento: **[Git](https://git-scm.com/)**
- Gerenciador de pacotes: **[npm](https://www.npmjs.com/)**
- Linter e formatador de código: **[Biome](https://biomejs.dev/pt-br/)**
- Linguagem principal: **[TypeScript](https://www.typescriptlang.org/)**
