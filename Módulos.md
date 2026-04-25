# Arquitetura Modular

Arquitetura modular é um estilo de design de software no qual o sistema é dividido em unidades independentes chamadas **módulos**. Cada módulo encapsula uma parte específica da lógica do sistema e pode ser desenvolvido, testado, mantido e evoluído com menor acoplamento, promovendo organização, escalabilidade e reuso.

No caso do StarDust, o sistema é organizado em módulos de domínio dentro do `core`, além de módulos transversais que concentram contratos e recursos compartilhados.

## Módulo Global (`global`)

Todos os módulos devem permanecer desacoplados por padrão. O módulo `global` é a exceção estrutural: ele centraliza interfaces, respostas, estruturas utilitárias e contratos compartilhados pelos demais módulos e camadas da aplicação. Em outros projetos, esse papel costuma aparecer como `shared`, mas no StarDust ele recebe o nome `global` para manter o padrão de nomeação do domínio.

## Módulo de Autenticação (`auth`)

Responsável por lidar com a **autenticação e autorização** dos usuários no sistema. Ele garante que apenas usuários válidos possam acessar recursos protegidos, centralizando login, tokens, API keys, permissões e políticas de acesso.

## Módulo de Progresso Espacial (`space`)

Responsável por **gerenciar a jornada do usuário no universo espacial** do StarDust. O espaço é composto por planetas, cada um representando um tema central de lógica de programação. Cada planeta contém estrelas, que representam fases ou etapas específicas dentro daquele tema.

Esse módulo também controla a progressão da trilha, isto é, quais fases estão bloqueadas, liberadas ou concluídas, garantindo uma navegação orientada no percurso de aprendizagem.

## Módulo de Lição (`lesson`)

Responsável por **gerenciar o conteúdo teórico e interativo** das lições. Em geral, uma lição combina apresentação conceitual e momentos de validação de aprendizado.

Entre suas responsabilidades estão:

- organizar conteúdos narrativos ou explicativos
- estruturar quizzes e etapas de resposta
- consolidar o feedback exibido ao usuário ao final da fase

## Módulo de Desafio (`challenging`)

Responsável por **oferecer desafios práticos de programação** para que os usuários testem e apliquem seus conhecimentos.

Esse módulo cobre tanto desafios livres quanto fluxos editoriais e operacionais relacionados à criação, edição, listagem, categorização, resolução e acompanhamento de desafios. Ele também concentra regras ligadas a casos de teste, dificuldade, autoria, visibilidade e fontes de geração de desafio.

## Módulo de Playground (`playground`)

Responsável por disponibilizar um ambiente de experimentação livre, no qual o usuário pode escrever e executar código sem estar preso a um desafio específico.

O objetivo do playground é reforçar autonomia, criatividade e prática espontânea, funcionando como um espaço de teste para ideias, algoritmos e exemplos fora da trilha principal.

## Módulo de Perfil (`profile`)

Responsável por **registrar as informações pessoais do usuário e suas métricas de longo prazo**.

Esse módulo concentra dados de conta, ofensiva (`streak`), identidade visual vinculada ao usuário, relações com conquistas e outras informações que compõem o retrato persistente da jornada individual dentro da plataforma.

## Módulo de Loja (`shop`)

Responsável por **permitir a compra, gestão e uso de itens cosméticos** com moedas virtuais (`starcoins`).

Na prática, esse módulo organiza avatares, foguetes e outros elementos visuais que personalizam a experiência do usuário sem alterar a lógica pedagógica da plataforma.

## Módulo de Ranqueamento (`ranking`)

Responsável por **manter o sistema de ranqueamento dos usuários**, distribuindo-os em divisões e ciclos competitivos com base em métricas como experiência acumulada no período.

Esse módulo sustenta a camada de competição saudável do StarDust, incluindo progressão entre tiers, classificação semanal e recompensas relacionadas ao desempenho.

## Módulo de Fórum (`forum`)

Responsável por **fornecer um espaço de interação e discussão entre os usuários**, permitindo conversas ligadas a dúvidas, desafios, tópicos gerais e troca de conhecimento dentro da comunidade.

## Módulo de Manual (`manual`)

Responsável por **gerenciar o sistema de documentação e guias da plataforma**.

Esse módulo cobre criação, edição, categorização, listagem e organização de guias, servindo tanto para documentação interna quanto para conteúdos de apoio usados por fluxos assistidos e integrações com IA.

## Módulo de Conversa (`conversation`)

Responsável pelo gerenciamento de **sessões de conversa e mensagens**, especialmente em fluxos ligados a assistentes e interações conversacionais.

Esse módulo centraliza chats, histórico de mensagens e ações relacionadas à experiência de conversa dentro da plataforma.

## Módulo de Notificação (`notification`)

Responsável por **centralizar a comunicação de eventos importantes do sistema** com usuários ou operadores.

Ele é utilizado para disparar notificações ligadas a progresso, erros, alertas operacionais e outros acontecimentos relevantes que precisem ser propagados além do módulo de origem.

## Módulo de Relatórios e Feedback (`reporting`)

Responsável por **registrar, estruturar e encaminhar relatos operacionais e feedbacks** produzidos dentro da plataforma.

Esse módulo cobre fluxos como envio de feedback reportado por usuários, classificação de intenção do relato e eventos associados ao tratamento desse tipo de comunicação.

## Módulo de Armazenamento (`storage`)

Responsável por **representar recursos e fluxos ligados a arquivos e objetos armazenados** quando essa responsabilidade pertence ao domínio e não apenas à infraestrutura.

Ele complementa a camada de provision quando o sistema precisa tratar armazenamento também como conceito de negócio, e não apenas como detalhe técnico de um provider externo.

## Módulo de UI (`ui`)

Responsável por **concentrar contratos e elementos de interface que pertencem ao domínio compartilhado**, quando isso faz sentido no `core`.

Esse módulo existe para apoiar a comunicação entre domínio e camadas de interface sem empurrar implementações concretas de framework para dentro do núcleo.
