# Introdução

A arquitetura de uma aplicação StarDust segue os princípios da arquitetura hexagonal, mantendo o pacote `core` como núcleo agnóstico de framework, banco de dados, SDKs e protocolos de transporte. O objetivo dessa separação é proteger as regras de negócio e permitir que as aplicações evoluam, troquem de tecnologia ou adicionem novos pontos de entrada sem empurrar detalhes de infraestrutura para o domínio.

Uma vez que todas as regras de negócio do StarDust estão concentradas no pacote `core`, as aplicações funcionam como adaptadores ao redor desse núcleo. Em outras palavras, `web`, `server` e `studio` existem para expor, consumir ou orquestrar capacidades do domínio, mas nunca para redefinir a regra de negócio que já pertence ao `core`. Logo, todas as aplicações dependem do `core`, mas o contrário nunca pode acontecer.

# Camadas

Cada aplicação é dividida em camadas, isto é, partes da estrutura do sistema que possuem responsabilidades bem definidas e se comunicam de forma organizada por meio de contratos explícitos. A quantidade e o tipo de camadas variam conforme a responsabilidade de cada aplicação: a `web`, por exemplo, possui `ui`, `rpc`, `rest` e `queue`, enquanto a `server` concentra `rest`, `queue`, `db`, `provision` e, quando necessário, endpoints MCP autenticados.

Uma camada pode conter elementos como `handlers`, `gateways`, `protocols` e componentes de composição, que são definidos ou orientados por interfaces do domínio.

Handler: é uma função ou classe responsável por receber uma entrada da borda da aplicação, traduzir esse contexto e acionar o fluxo correspondente.

Protocol: é o objeto que define como o handler conversa com o ambiente em que está executando, oferecendo métodos e estruturas para leitura da entrada e produção da saída conforme a camada.

> Por exemplo: na camada REST, o `handler` é o controller e o `protocol` é o HTTP. Já na camada RPC, o `handler` é a action e o `protocol` é o `Call`.

Gateway: é uma função ou classe responsável por adaptar uma tecnologia externa para um contrato estável da aplicação ou do domínio.

> Por exemplo, um gateway HTTP pode usar `fetch` ou `axios` por baixo de um `RestClient`, enquanto um gateway de persistência pode adaptar Supabase/PostgreSQL para um `repository` definido no `core`.


## 🌐 Camada de API Rest (rest)

A camada `rest` é responsável pela comunicação HTTP da aplicação. Ela pode atuar tanto como porta de entrada no `server`, recebendo requisições externas, quanto como camada de consumo de APIs no `web` e no `studio`, por meio de `services` tipados que usam um `RestClient`.

### Controller

É o `handler` da borda HTTP. Seu papel é traduzir request e response, instanciar dependências concretas na borda quando necessário e delegar o comportamento ao domínio ou aos adaptadores apropriados.

### Service

É o `gateway` que realiza requisições HTTP para outras APIs ou para o backend do StarDust. Um `service` deve receber um `RestClient` por injeção de dependência, usar rotas relativas e serializar objetos de domínio apenas no momento da chamada HTTP.

### Http

É o `protocol` que oferece acesso aos dados da requisição, como `headers`, `body`, `query` e `params`, além de métodos para enviar respostas, alterar status code, manipular cookies ou redirecionar o usuário.

## 📟 Camada de RPC (rpc)

A camada `rpc` é responsável por expor chamadas tipadas de aplicação na borda do `web`, especialmente em cenários de server actions e fluxos executados no ambiente do servidor. Ela conecta a interface e o runtime do framework aos contratos do domínio sem acoplar a regra de negócio ao Next.js.

### Action

Action é o `handler` que processa uma chamada remota da aplicação. Ela recebe dependências por injeção, trabalha sobre contratos do `core` e deve permanecer agnóstica ao runtime específico que a executa.

### Call

Call é o `protocol` que entrega à `action` o contexto de execução no servidor, incluindo acesso à requisição tipada, cookies, autenticação, redirecionamentos e outros recursos da borda.

## 🎞️ Camada de Fila (queue)

A camada `queue` é responsável pelo processamento assíncrono da aplicação, como jobs em background, tarefas agendadas, workflows e reações a eventos de domínio. No estado atual do StarDust, o motor utilizado é o Inngest, mas os jobs continuam isolados por contratos do `core`.

### Job

Job é o `handler` que processa uma mensagem ou execução assíncrona. Ele deve ser testável e agnóstico do motor de fila, deixando os detalhes de runtime para a composição na borda.

### Amqp

Amqp é o `protocol` usado pelo `job` para acessar o payload e controlar a execução assíncrona, incluindo operações como `run`, retry, delay e falha controlada. Mesmo com o uso do Inngest como infraestrutura atual, o contrato continua sendo tratado como uma abstração da camada.

## 🤖 Camada de IA (ai)

A camada `ai` é responsável por expor capacidades do domínio para agentes, workflows e integrações baseadas em ferramentas, especialmente no `server`, por meio de toolkits e tools compostas na borda. No estado atual do StarDust, essa camada está conectada ao runtime do Mastra e ao endpoint MCP autenticado, permitindo que clientes externos ou fluxos internos executem operações do sistema sem acoplar a regra de negócio à infraestrutura de IA.

### Tool

Tool é o `handler` da camada de IA. Seu papel é receber uma entrada estruturada, traduzir o contexto da integração e delegar a execução para `use cases`, entidades e interfaces do `core`, mantendo escopo pequeno e responsabilidade única.

### Mcp

Mcp é o `protocol` que fornece à `tool` acesso ao payload tipado da operação e ao contexto autenticado da sessão, como o `accountId`, sem vazar detalhes do transporte HTTP ou do runtime concreto utilizado pela infraestrutura.

### Toolkit

Toolkit é o componente de composição da camada de IA. Ele concentra schemas de entrada e saída, instancia dependências concretas na borda e registra o conjunto de tools disponíveis para um determinado fluxo ou domínio.

## 🧰 Camada de Provision (prov)

A camada `prov` é responsável por prover recursos que dependem diretamente de serviços, APIs ou SDKs externos e que não se encaixam necessariamente como REST ou database, como storage, cache, telemetria, IA, envio de e-mail, processamento de arquivos e outras integrações de infraestrutura. Portanto, essa camada concentra `providers`, que funcionam como gateways especializados.

### Provider

Um `provider` é um gateway que encapsula a biblioteca ou SDK responsável por prover uma funcionalidade externa, implementando um contrato estável do `core` sem vazar tipos ou detalhes da tecnologia utilizada.

> Exemplos: `StorageProvider`, `TelemetryProvider`, `CacheProvider`, `EmailProvider`.

## 💾 Camada de Banco de Dados (db)

A camada `db` cuida da persistência de dados da aplicação. Ela não possui handlers, mas sim gateways chamados `repositories`, responsáveis por adaptar o banco de dados para os contratos definidos no domínio.

Repository: é responsável por salvar, buscar, listar e atualizar dados sem expor detalhes de Supabase, PostgreSQL, SQL ou tipos gerados do banco para fora da camada. Para isso, a camada de database utiliza mapeamentos explícitos entre shapes de persistência e entidades ou estruturas do domínio.

## 🖥️ Camada de Interface de Usuário (ui)

A camada `ui` é responsável por fornecer a interface gráfica e a lógica de interação com o usuário, seja na aplicação web ou no studio. Ela é diferente das demais porque não se organiza em handlers e protocols, mas principalmente em widgets, contexts, hooks e stores de interface.

### Widget

O principal padrão da UI do StarDust é o Widget Pattern. Um widget é composto por:

- View: a parte visual do componente, responsável apenas pela renderização.

- Hook: a lógica de interface, que controla estado local, efeitos de UI e handlers.

- Entry Point: a composição do widget, conectando Hook e View e resolvendo integrações com `rpc`, `rest`, contexts e outras dependências da borda.

Exemplo: um widget como `LoginPage` pode ser estruturado em `LoginPageView`, `useLoginPage` e um `index.tsx` que faz a composição entre os dois.

Esse padrão ajuda a manter a UI organizada, testável e desacoplada da infraestrutura, concentrando integrações na borda e evitando que a camada visual carregue responsabilidades que pertencem ao domínio.

# Portas e Adaptadores

O StarDust segue os princípios de portas e adaptadores, o que significa que a lógica de negócio do sistema permanece isolada, enquanto as aplicações implementam os adaptadores necessários para conversar com HTTP, banco, filas, UI, SDKs e ferramentas externas.

Por isso, toda comunicação relevante entre domínio e infraestrutura acontece por meio de interfaces. O `core` define contratos como `Action`, `Call`, `Job`, `Amqp`, `RestClient`, `repositories` e `providers`, enquanto as aplicações concretizam esses contratos com Hono, Next.js, React Router, Inngest, Supabase, Axios, Fetch e outros recursos do ecossistema.

💡 Importante: as aplicações podem compor diferentes camadas entre si, mas as dependências devem continuar apontando para dentro, em direção ao `core`. Isso significa que a borda pode instanciar adapters e conectá-los ao domínio, mas o domínio nunca deve importar detalhes de `web`, `server`, `studio` ou de qualquer SDK externo.

![image](https://github.com/user-attachments/assets/54254271-5dac-433f-a1ff-1044de9a4051)
