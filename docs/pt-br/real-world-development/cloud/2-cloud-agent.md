---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase todas as organizações lidam com dívida técnica: problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele gera um PR em rascunho para revisão de um desenvolvedor. Isso permite delegar tarefas tediosas, acelerar o desenvolvimento e liberar a equipe para se concentrar em temas mais amplos.

Neste exercício, você explorará com o agente de nuvem do Copilot:

- a personalização do ambiente usado para gerar código;
- a segurança das operações;
- a importância de issues com escopo claro;
- a atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver parte da dívida técnica. Os contratantes que criaram a primeira versão do site deixaram a documentação em estado inadequado — na prática, ela é praticamente inexistente. Como primeiro passo, a equipe quer comentários TSDoc em todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Eles desejam que a página de detalhes de cada jogo mostre jogos relacionados — títulos da mesma categoria — para facilitar a navegação. Neste momento, eles não precisam de uma implementação totalmente finalizada, apenas de algo utilizável para testes de aceitação da experiência.

Ambas são tarefas que podem ser adiadas, e são excelentes candidatos para o agente de nuvem do Copilot. Ele poderá trabalhar nelas de forma assíncrona, permitindo que o desenvolvedor se concentre em outras tarefas e retorne para revisar o trabalho do Copilot.

## Apresentando o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, como faria um desenvolvedor humano. Assim como no trabalho em equipe, isso pode ser feito de várias formas, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho, configura o ambiente e começa o trabalho. Você pode acompanhar a sessão enquanto ela está em andamento ou depois de concluída. Quando estiver pronto para revisão, o Copilot o mencionará no pull request.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot — não é possível ignorar o planejamento. Mesmo operações aparentemente simples têm complexidade quando você examina suas etapas, portanto [defina com cuidado as tarefas do agente de nuvem][cloud-agent-best-practices]. Trate-o como um pair programmer de IA: trabalhe em etapas, aprenda, experimente e adapte-se. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura dos arquivos de instruções já incluídos no repositório para observar seus efeitos posteriormente.

Abra os seguintes arquivos na interface web do GitHub ou em um Codespace:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que direciona estas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` na próxima seção, observe comentários TSDoc, convenções TypeScript e cabeçalhos de comentário no pull request.

## Configure o ambiente de desenvolvimento do agente de nuvem

A criação de código geralmente exige um ambiente específico e scripts de preparação. Isso também vale ao atribuir tarefas ao Copilot, que executa operações semelhantes às de um engenheiro de software.

O agente de nuvem usa o [GitHub Actions][github-actions] para seu ambiente. Você pode personalizá-lo com um [fluxo de configuração][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho. Ele fornece as ferramentas e dependências necessárias. No laboratório, esse arquivo já está preparado e garante acesso ao Node.js, às dependências do projeto, aos navegadores Playwright e ao banco SQLite migrado e populado para o aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

O fluxo contém um único job chamado `copilot-setup-steps`, executado antes o Copilot começar a trabalhar no pull request. O gatilho `workflow_dispatch` permite executá-lo manualmente pela guia **Actions**.

## Adicione documentação

Embora todos entendam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação. Esse tipo de dívida técnica costuma ficar sem solução e dificulta a manutenção e a entrada de novos desenvolvedores. Felizmente, o Copilot é eficaz na criação de documentação e essa é uma issue adequada para o agente de nuvem.

1. Em uma nova guia, acesse seu repositório no github.com.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create**.
8. Na barra lateral, selecione **Assign to Copilot**.

9. Selecione **Assign**.

10. Na guia **Pull Requests**, abra o novo pull request, cujo título será semelhante a `[WIP]: Code lacks documentation`. Se não aparecer imediatamente, aguarde e atualize a página.
11. Depois de alguns minutos, o Copilot poderá criar uma lista de tarefas no PR.

> [!NOTE]
> Pode levar alguns minutos para a lista aparecer. O Copilot está preparando o ambiente, analisando o projeto e decidindo a melhor abordagem.

12. Revise a lista e as tarefas planejadas.
13. Observe a linha do tempo do PR até ver que o Copilot começou a trabalhar.
14. Selecione **View session**.

> [!CAUTION]
> Pode ser necessário atualizar a página para ver o indicador atualizado.

15. Acompanhe a sessão ao vivo e observe como o Copilot explora o código, planeja e cria alterações.

## Adicione uma seção de jogos relacionados

Outra vantagem do agente de nuvem é a divisão do trabalho: você pode se concentrar em uma tarefa enquanto ele trabalha em outra.

1. Volte ao seu repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o título como `Show related games on the game details page`.
5. Defina a descrição como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. Selecione **Create**.
7. Selecione **Assign to Copilot** e depois **Assign**.

O Copilot começará a trabalhar na segunda solicitação de forma assíncrona. Enquanto isso, vamos criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona e delegar dívidas técnicas, recursos ou migrações.

Você explorou:

- a personalização do ambiente usado para gerar código;
- a segurança das operações;
- a importância de issues com escopo claro;
- a atribuição de issues ao Copilot.

Com o agente trabalhando em segundo plano, podemos agora criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis, como vimos nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
