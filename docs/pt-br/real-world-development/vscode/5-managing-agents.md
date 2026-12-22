---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo agente, ele trabalha de forma autônoma: explora o código, sugere alterações, edita arquivos e executa comandos. Como esse trabalho ocorre em seu computador em tempo real, o Copilot Chat no VS Code mostra chamadas de ferramentas e edições de arquivos. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e redirecionar a conversa.

Nesta lição, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições propostas;
- orientar o agente no meio da sessão para adicionar um modo claro.

## Cenário

O agente personalizado usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho ocorre, a equipe de design solicita um modo claro para usuários que consideram o tema padrão muito escuro. Em vez de iniciar uma nova conversa, você continuará a mesma sessão e ampliará o trabalho.

## Monitore o progresso do Copilot

O Copilot Chat mostra cada etapa que o agente executa: arquivos explorados, comandos realizados e edições propostas.

1. Volte à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, acompanhe as chamadas de ferramentas.
3. Quando ele propor uma edição, revise o diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para reverter e pedir outra versão.
4. Use o indicador **Files changed** para ver todos os arquivos modificados na sessão.

> [!NOTE]
> Se uma chamada de ferramenta pedir permissão para executar um comando no terminal, aprove apenas os comandos que estiver confortável em executar.

5. Aguarde o agente concluir o modo de alto contraste. Ele deve fornecer um resumo das alterações.

## Oriente o agente para adicionar o modo claro

Agora que o modo de alto contraste está pronto, continue a mesma conversa para adicionar o modo claro. Como a sessão permanece ativa, o agente conserva o contexto anterior.

1. No campo do Copilot Chat, envie:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente retomará o trabalho e proporá alterações para o modo claro.
3. Revise cada edição, usando **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, selecione **Stop** e envie uma mensagem esclarecendo o que deseja.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar novamente. Use prompts de acompanhamento para ajustar CSS, corrigir a interface ou ampliar o escopo.

## Revise o conjunto de arquivos alterados

Antes de confirmar o trabalho, faça uma revisão rápida.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados.
3. Abra alguns arquivos e examine os diffs. Confirme que os padrões de acessibilidade incluem atributos ARIA, navegação por teclado, HTML semântico e persistência em local storage.
4. Quando estiver satisfeito, prepare e confirme as alterações pelo Source Control.

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando edições e enviando prompts de acompanhamento.

Nesta lição, você explorou:

- monitoramento em tempo real;
- aceitação e rejeição de edições individuais;
- orientação de uma sessão já iniciada.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
