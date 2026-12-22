---
title: "Lição 8 - Crie e mescle o PR do recurso"
description: "Revise o recurso completo de filtragem e use o Agent Merge para preparar e mesclar o pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você adicionou o recurso de filtragem, atualizou as instruções e a skill de verificações e criou um perfil de QA. Agora é hora de reunir tudo em um pull request (PR) revisado e usar o Agent Merge para concluir a mesclagem.

Nesta lição, você vai:

- revisar todas as alterações relevantes do recurso;
- usar o agente de QA e o relatório de verificações;
- criar o PR e usar o Agent Merge;
- confirmar que o PR foi mesclado.

## Cenário

A Tailspin Toys quer entregar a filtragem com evidências suficientes para revisão. O PR deve conter o código, os testes, as atualizações das instruções e da skill e os resultados do QA. Antes da mesclagem, a equipe revisará o diff e os fluxos de verificação.

## Revise o conjunto completo de alterações

1. Volte ao seu Codespace e confirme que você está na branch de filtragem.
2. Digite `/diff` e revise os arquivos alterados.
3. Confirme que o recurso corresponde à issue e às decisões registradas no plano.
4. Revise os testes, os comentários e as instruções atualizadas.
5. Verifique o relatório do agente de QA e resolva qualquer requisito com status `fail` ou `blocked`.

> [!NOTE]
> Como o Copilot é probabilístico, o conjunto exato de arquivos pode variar. Revise o comportamento e a evidência em vez de esperar uma implementação exata.

## Crie o pull request

Use o Copilot CLI para criar o PR a partir da branch atual:

```plaintext
/pr create
```

O Copilot CLI cria o PR e informa sua URL. Abra o PR no navegador e revise:

- título e descrição;
- issues associadas;
- arquivos alterados;
- resultados das verificações.

Se necessário, peça ao Copilot que revise o resumo do PR ou corrija a descrição antes de continuar.

## Use o Agent Merge

O Agent Merge pode acompanhar o PR por atualizações de base, comentários de revisão e correções de integração contínua até a mesclagem.

1. No PR, revise a seção de verificações.
2. Se houver comentários ou falhas, resolva-os e atualize o PR.
3. Quando a revisão estiver concluída e todas as verificações forem aprovadas, use o fluxo de Agent Merge disponível no Copilot CLI ou na interface do GitHub.
4. Confirme a mesclagem somente depois de revisar o diff final.

> [!CAUTION]
> Não mescle um PR com verificações pendentes ou falhas sem entender e resolver o problema.

## Resumo e próximos passos

Nesta lição, você reuniu e revisou todas as partes do recurso de filtragem, criou o pull request e usou o Agent Merge. Em seguida, explore [comandos de barra no Copilot CLI][next-lesson] para gerenciar contexto, modelos e sessões.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Gerenciar pull requests com o Copilot CLI][manage-prs]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
