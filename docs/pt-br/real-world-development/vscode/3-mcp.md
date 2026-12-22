---
title: "Exercício 3 - Testar seu recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou o recurso de filtragem no modo agente. Antes de abrir um pull request, confirme que ele funciona no navegador. Conectaremos o **servidor Playwright MCP** e pediremos ao Copilot que controle um navegador real para testar o recurso.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP);
- adicionar o servidor Playwright MCP ao workspace;
- pedir ao Copilot que teste a filtragem no navegador;
- publicar a branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O Model Context Protocol (MCP) permite que o Copilot converse com ferramentas e serviços externos.

![Diagrama do modo agente e sua interação com contexto, modelo e ferramentas MCP](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) fornece aos agentes de IA uma maneira de se comunicar com ferramentas e serviços externos. Com o MCP, eles podem acessar informações atualizadas e executar ações em seu nome.

Um servidor MCP atua como ponte entre o agente e as ferramentas externas. Alguns servidores populares são:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: gerencia repositórios, issues e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: controla navegadores usando Playwright.

> [!CAUTION]
> Trate servidores MCP como dependências. Antes de usar um, revise o código-fonte, verifique o publicador e considere os riscos de segurança.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis no workspace.

1. Abra `.vscode/mcp.json`.
2. Você verá um servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esse servidor remoto permite ao Copilot acessar o backlog e outras ferramentas do GitHub.

## Adicione o servidor MCP do Playwright

1. Adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem interface visível.

> [!NOTE]
> O projeto já usa Playwright. Se o navegador estiver ausente, peça ao Copilot para executar `npx playwright install chromium`.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda.

1. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright`.
2. Confirme que confia no servidor, caso solicitado.

## Teste a filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá o navegador, percorrerá as etapas e informará o que encontrou.

## Publique a branch e crie um pull request

1. Abra a visualização **Source Control**, revise as alterações e prepare os arquivos.
2. Gere uma mensagem de commit com o botão **Sparkle**.
3. Selecione **Publish** para enviar a branch.
4. Abra uma nova conversa no Copilot Chat e selecione **Agent**.
5. Peça ao Copilot:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

6. Autorize as ações solicitadas e abra o link do PR gerado.

Não mescle o PR ainda.

## Resumo e próximos passos

Nesta lição, você:

- aprendeu o que é MCP;
- configurou o servidor Playwright MCP;
- testou a filtragem em um navegador real;
- publicou a branch e abriu um pull request.

Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
