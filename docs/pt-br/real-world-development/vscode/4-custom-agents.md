---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados em tarefas ou domínios específicos do fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções, práticas recomendadas, padrões de código e conhecimento específico que orientam determinados tipos de trabalho.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados comparados a skills de agentes

Há sobreposição entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por Markdown e instruem a IA sobre como executar operações. Um **agente personalizado** é o trabalhador e as **skills** são suas ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente;
- usar o agente de acessibilidade no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente personalizado de acessibilidade

Já existe um agente personalizado de acessibilidade. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Volte ao Codespace e abra um terminal. Mude para uma branch nova a partir de `main` para o trabalho de acessibilidade:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Revise as próximas seções, que destacam:
   - responsabilidades principais ao gerar código acessível;
   - melhores práticas de acessibilidade;
   - exemplos de código HTML, CSS e JavaScript;
   - erros e armadilhas comuns.

## Use o agente personalizado no Copilot Chat

O VS Code mostra todos os agentes definidos em `.github/agents` na lista de agentes do Copilot Chat. Selecione um agente para direcionar a sessão às instruções e ferramentas dele.

> [!TIP]
> **Abra o Copilot Chat**
>
> Volte ao Codespace, abra o painel do Copilot Chat e selecione **New Chat** antes de continuar.

1. Selecione **Agent** na lista de agentes, caso ainda não esteja selecionado.
2. Selecione o agente ativo na parte inferior da conversa — por padrão, **default**.
3. Selecione **Accessibility agent**.
4. Envie ao agente o seguinte prompt:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat explorará o código, proporá alterações e aplicará edições aos arquivos.
6. À medida que as edições forem feitas, o indicador **Files changed** será atualizado.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot fará alterações reais no repositório.

Você revisará e orientará esse trabalho em andamento no próximo exercício.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot. Você:

- revisou um agente personalizado de acessibilidade;
- usou o agente no modo agente do Copilot Chat.

Em seguida, você [monitorará e orientará o trabalho do agente][next-lesson], adicionando um modo claro ao mesmo fluxo.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

| [← Lição anterior: Testar seu recurso com o Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
