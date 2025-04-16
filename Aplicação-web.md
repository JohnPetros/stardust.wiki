# Para que serve?

É a aplicação que permite aos usuários acessarem as funcionalidades do StarDust Core por meio de um navegador web. Além disso, ela também processa requisições HTTP de outros sistemas ou aplicações via padrão REST, e executa tarefas assíncronas por meio de filas.

# Processo de deploy

A hospedagem da aplicação web ocorre no [Google Cloud Plataform (GCP)](https://console.cloud.google.com/) utilizando o serviço [Cloud Run](https://cloud.google.com/run), por meio do qual o build do projeto Next.js é executado dentro de um container Docker.

## Continuous delivery

O Workflow de CD para realizar o deploy automaticamente se econtra [aqui](https://github.com/JohnPetros/stardust/blob/main/.github/workflows/web-app-cd.yaml).

# Desenvolvimento

## Tecnologias e bibliotecas

- [Next.js](https://nextjs.org/) - framework full-stack para React para dar suporte à renderização do lado do servidor (SSR), geração de páginas estáticas (SSG), rotas automáticas baseadas na estrutura de arquivos e API Routes (endpoints utilizando padrão REST).
- [Inngest](https://www.inngest.com/) - Plataforma de background jobs e workflows assíncronos para a execução de tarefas que rodam em segundo plano e jobs agendados e baseados em eventos
- [Next Safe Action](https://next-safe-action.dev/) - biblioteca para criar actions seguras do lado do servidor com suporte à Validação de input e tratamento automático de erros
- [Zod](https://zod.dev/) -  biblioteca para validação de dados.
- [TailwindCSS](https://tailwindcss.com/) - framework utilitário de CSS, que usa classes pré-definidas para estilização de HTML/JSX.
- [Radix UI](https://www.radix-ui.com/) - biblioteca de componentes acessíveis e headless para React.
- [Framer Motion](https://motion.dev/) - biblioteca de animações para React.
- [Delégua](https://github.com/DesignLiquido/delegua) - linguagem de programação em português com interpretador de código já integrado.
- [Supabase](https://supabase.com/) - plataforma que oferece serviços backend prontas.

## Estruturação de pastas

```
📦 Web
├─ public
└─ src
   ├─⚙️ app
   ├─🪨 constants
   ├─ 🎞️ queue
   │  ├─ jobs
   │  └─ ⚙️ inngest
   ├─ 🛜 rest
   │  ├─ controllers
   │  ├─ ⚙️ next
   │  └─ ⚙️ supabase
   ├─ 📟 rpc
   │  ├─ actions
   │  └─ ⚙️ next-safe-action
   ├─ 🧰 provision
   │  └─ <nome do tipo de provider>
   └─ 🖥️ ui
      └─ <nome do módulo>
         ├─ styles
         ├─ hooks
         ├─ stores
         │  ├─ <nome do store>
         │  └─ zustand
         ├─ widgets
         │  ├─ components
         │  ├─ layouts
         │  ├─ pages
         │  └─ slots
         └─ contexts
```

Onde houver um emoji diferente de ⚙️, ele se refere a uma camada descrita na página de [arquitetura global](https://github.com/JohnPetros/stardust/wiki/Arquitetura-global). Se o emoji for ⚙️ seguido pelo nome de um framework, isso indica que há a implementação de algo dessa camada utilizando esse framework.

