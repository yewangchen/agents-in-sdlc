---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo pequenas atualizações em um aplicativo podem exigir alterações em vários arquivos e operações como testes. O fluxo do desenvolvedor envolve localizar arquivos, aplicar mudanças, executar testes, corrigir falhas e repetir o processo.

O modo agente do Copilot foi criado para atuar com mais autonomia no IDE: explorar o projeto, localizar arquivos relevantes, realizar alterações coordenadas, executar tarefas e corrigir erros encontrados.

> [!NOTE]
> Modo agente e agente de nuvem são experiências diferentes. O modo agente atua no IDE para ciclos rápidos de feedback. O agente de nuvem trabalha de forma assíncrona, como um membro da equipe, por meio de issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente explora o projeto e identifica arquivos relevantes;
- o modo agente implementa recursos na interface e na camada de dados;
- revisar alterações e testes antes da mesclagem.

## Cenário

À medida que a lista de jogos cresce, os usuários precisam filtrar por categoria e editora. Você já adicionou o helper de editoras no exercício anterior e agora concluirá o trabalho na camada de dados, na interface e nos testes.

## Execute o site do Tailspin Toys

1. Volte ao Codespace e confirme que está em `main`.
2. Abra um terminal e crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o site:

   ```bash
   npm run dev
   ```

4. Abra o endereço fornecido pelo servidor Astro, normalmente `http://localhost:4321`.

> [!NOTE]
> Em um Codespace, selecionar o endereço local pode abrir uma URL privada encaminhada para o Codespace.

## Explore o backlog com o Copilot

1. Selecione **Agent** na lista de agentes do Copilot Chat.
2. Selecione **Claude Sonnet 4.5** como modelo.
3. Peça ao Copilot que liste e priorize o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Revise a lista gerada.

## Implemente a filtragem

O recurso exige alterações na camada de dados, nos testes e na página de listagem:

- adicionar ou ajustar a lógica de filtragem em `src/lib/`;
- adicionar ou atualizar testes;
- atualizar a interface da página de jogos.

1. Abra o Copilot Chat e selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e o arquivo `ui`.
3. Confirme que **Agent** está selecionado.
4. Use este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observe o Copilot localizar os arquivos, modificar o código e executar testes.
6. Quando solicitado, selecione **Continue** para executar os testes.
7. Revise o código e os resultados.
8. Abra o site no navegador e confirme a funcionalidade.
9. Se estiver satisfeito, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Você usou o modo agente para implementar uma funcionalidade em várias partes do projeto. Em seguida, [teste o recurso com o servidor Playwright MCP][next-lesson].

## Recursos

- [Modos ask, edit e agent do Copilot][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
