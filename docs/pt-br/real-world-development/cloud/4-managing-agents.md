---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que executasse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente tenha sido criado para trabalhar de forma assíncrona e autônoma, é importante monitorar o progresso.

Há várias ferramentas disponíveis para gerenciar essas tarefas, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse Mission Control, você pode ver todas as tarefas de agentes com pull requests abertos, examinar as operações realizadas e até orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de solicitar ao agente o modo de alto contraste, a equipe decidiu que seria conveniente adicionar também o modo claro. Como o trabalho já envolvia atualizar estilos e adicionar alternadores, seria lógico incluir essa funcionalidade. Você vai orientar o agente para que ele implemente o modo claro além do modo de alto contraste.

## Revise as tarefas do agente de nuvem do Copilot

Vamos verificar o status de todas as tarefas atribuídas ao agente de nuvem.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você verá as tarefas atribuídas ao Copilot, incluindo:
   - atualização da documentação do código;
   - geração de APIs para modificar jogos;
   - adição do modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise as operações realizadas pelo Copilot, que podem incluir:
   - checkout do código do repositório;
   - criação do ambiente;
   - configuração de servidores MCP;
   - execução das etapas necessárias para concluir a tarefa.

> [!NOTE]
> As etapas exibidas variam conforme o estado e a abordagem do trabalho.

4. Observe também o painel de pull request à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Oriente o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título pode variar.

    ![Sessão de acessibilidade no Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que a configuração foi concluída e o trabalho começou.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixe o Copilot executar o trabalho

Como antes, o Copilot continuará a tarefa atualizada. Ele incorporará a nova solicitação ao seu fluxo depois de concluir a etapa em andamento no momento da sua mensagem.

Essa etapa também levará alguns minutos, portanto é um bom momento para pausar e refletir sobre tudo que você aprendeu.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro de monitoramento e orientação das tarefas do agente de nuvem. Nesse Mission Control, você pode acompanhar tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar sessões em andamento.

Você explorou:

- o Mission Control e a página de agentes para monitorar tarefas do agente de nuvem;
- o redirecionamento de uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo os recursos de acessibilidade, vamos agora [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
