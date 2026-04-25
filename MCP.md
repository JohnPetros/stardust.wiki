# MCP

O StarDust expõe um servidor MCP remoto para integrações externas focadas em automação e gerenciamento de desafios.

- **URL do MCP:** `https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp`
- **Transporte:** HTTP remoto
- **Autenticação:** header `X-Api-Key`
- **Acesso:** restrito a usuários com insígnia de **Engenheiro**

Essa documentação foi atualizada com base nas entregas dos milestones [Gerenciador de Chaves de API](https://github.com/JohnPetros/stardust/milestone/27) e [Página de Perfil](https://github.com/JohnPetros/stardust/milestone/28).

## Como obter acesso

Para usar o MCP do StarDust, o usuário precisa ter a insígnia de **Engenheiro** e gerar uma API key própria.

Fluxo recomendado:

1. Acesse o seu perfil no StarDust.
2. No bloco de ações da conta, use o atalho de **API keys**.
3. Crie uma nova chave com um nome descritivo.
4. Copie a chave no momento da criação.

> A chave completa é exibida apenas uma única vez. Depois disso, o sistema mantém apenas preview mascarado e hash para autenticação futura.

O milestone da Página de Perfil também consolidou os atalhos do dono da conta, incluindo:

- **Configurações**
- **API keys**
- **Snippets de código**

Na prática, isso facilita dois passos do onboarding de MCP:

- gerar a chave no perfil
- guardar os snippets/configurações do cliente em seus próprios snippets, se desejar

## Como a autenticação funciona

O endpoint MCP do StarDust **não** usa `Authorization: Bearer ...` para autenticação do cliente MCP. O contrato oficial usa:

```http
X-Api-Key: sk_...
```

O backend valida:

- se a API key existe
- se a key não foi revogada
- se a key pertence a uma conta válida
- se a conta autenticada possui a insígnia de **Engenheiro**

Se qualquer uma dessas condições falhar, a requisição MCP é rejeitada.

## Ferramentas disponíveis

Atualmente o servidor MCP do StarDust expõe tools públicas ligadas a perfil e gerenciamento de desafios.

### Perfil

- `getAccountUserTool`: retorna o usuário autenticado com base no `accountId` resolvido pela sessão MCP

### Desafios

- `getChallengeCreationInstructionsTool`: retorna as instruções oficiais de criação de desafio
- `getAllChallengeCategoriesTool`: lista as categorias disponíveis
- `listChallengesTool`: lista desafios com filtros e paginação
- `postChallengeTool`: cria um desafio como rascunho privado para a conta autenticada
- `updateChallengeTool`: atualiza um desafio da conta autenticada preservando autoria
- `deleteChallengeTool`: exclui um desafio da conta autenticada com confirmação explícita
- `getChallengeProblemTool`: obtém um problema de desafio do cache

### Observações importantes

- desafios criados via MCP nascem como **rascunho privado**
- a autoria vem da conta autenticada pela API key
- exclusão exige confirmação explícita
- atualização sobrescreve categorias com o payload enviado, então omitir categoria pode removê-la

## Exemplo mínimo do protocolo

O ponto essencial em qualquer cliente é sempre o mesmo:

- URL remota: `https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp`
- header obrigatório: `X-Api-Key`

## Claude Code

O Claude Code suporta MCP remoto por HTTP e é um dos clientes mais diretos para integrar com o StarDust.

### Opção 1: via CLI

```bash
claude mcp add --transport http stardust https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp --header "X-Api-Key: $STARDUST_API_KEY"
```

### Opção 2: via `.mcp.json`

```json
{
  "mcpServers": {
    "stardust": {
      "type": "http",
      "url": "https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp",
      "headers": {
        "X-Api-Key": "${STARDUST_API_KEY}"
      }
    }
  }
}
```

### Observações

- o Claude Code aceita configuração por projeto e por usuário
- HTTP é o transporte recomendado
- se preferir, guarde a chave em variável de ambiente em vez de deixar o valor fixo no arquivo

## Codex

O Codex suporta MCP remoto por HTTP via arquivo TOML.

### Arquivo de configuração

- usuário: `~/.codex/config.toml`
- projeto: `.codex/config.toml`

### Exemplo

```toml
[mcp_servers.stardust]
url = "https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp"
env_http_headers = { "X-Api-Key" = "STARDUST_API_KEY" }
```

### Observações

- para `X-Api-Key`, prefira `env_http_headers`
- `bearer_token_env_var` não é o caminho certo aqui, porque o StarDust não usa `Authorization: Bearer` nesse fluxo

## Cursor

O Cursor suporta MCP remoto por HTTP. A configuração pode ser feita pela interface do app ou por arquivo JSON.

### Fluxo comum

- abra `Settings`
- vá em `Tools & Integrations`
- configure um servidor MCP remoto

### Exemplo de configuração JSON

```json
{
  "mcpServers": {
    "stardust": {
      "url": "https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp",
      "headers": {
        "X-Api-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### Observações

- o suporte a HTTP remoto depende de versões mais recentes do Cursor
- em algumas instalações, pode ser necessário reiniciar o aplicativo após editar a configuração

## Antigravity

O Antigravity também pode ser configurado para usar o MCP remoto do StarDust, mas o formato exato da configuração pode variar conforme a versão instalada.

### Arquivo normalmente usado

- macOS/Linux: `~/.gemini/antigravity/mcp_config.json`
- Windows: `C:\Users\<USUARIO>\.gemini\antigravity\mcp_config.json`

### Exemplo de configuração

```json
{
  "mcpServers": {
    "stardust": {
      "serverUrl": "https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp",
      "headers": {
        "X-Api-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### Observações

- em algumas versões, o campo pode aparecer como `serverUrl` em vez de `url`
- valide o formato exato no cliente instalado antes de distribuir a configuração para um time inteiro

## OpenCode

O OpenCode já usa configuração MCP remota no próprio ecossistema do projeto e funciona muito bem com o endpoint do StarDust.

### Arquivos de configuração

- global: `~/.config/opencode/opencode.json`
- projeto: `opencode.json`

### Exemplo

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "stardust": {
      "type": "remote",
      "url": "https://stardust-server-app-cfe2ae80f2b0.herokuapp.com/mcp",
      "oauth": false,
      "headers": {
        "X-Api-Key": "{env:STARDUST_API_KEY}"
      }
    }
  }
}
```

### Observações

- para o StarDust, `oauth: false` faz sentido porque o acesso usa API key própria
- o OpenCode permite interpolar variável de ambiente no header

## Boas práticas

- nunca commite sua API key no repositório
- prefira variável de ambiente sempre que o cliente suportar
- se uma chave vazar, revogue-a no gerenciador de API keys e crie outra
- use nomes descritivos para suas keys, como `claude-code-local`, `cursor-work`, `opencode-ci`

## Solução de problemas

### 401 ou falha de autenticação

Verifique:

- se a chave foi copiada corretamente
- se o header está com o nome exato `X-Api-Key`
- se a key não foi revogada
- se a conta dona da key possui a insígnia de Engenheiro

### O cliente não lista tools

Verifique:

- se a URL termina em `/mcp`
- se o cliente suporta MCP remoto por HTTP
- se o arquivo de configuração foi recarregado ou o app reiniciado

### Preciso usar `Authorization`?

Não. Para o MCP do StarDust, o contrato oficial é `X-Api-Key`.
