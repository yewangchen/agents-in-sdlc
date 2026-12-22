---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Pediu ao Copilot que adicionasse documentação ao código, construísse o recurso de jogos relacionados e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Agora vamos revisar as alterações e, se necessário, fornecer feedback ao Copilot.

### Cenário

Como reforçado várias vezes, os fundamentos do design de software e de DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para documentação, jogos relacionados e recursos de acessibilidade antes de liberar a revisão da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- O Copilot tem acesso somente leitura ao repositório e acesso de escrita apenas à branch que usará para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os fluxos do GitHub Actions exigem aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar pelo primeiro pull request gerado pelo agente de nuvem — a adição de documentação ao código. Você usará a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, você pode ver um aviso de que o GitHub Copilot foi bloqueado pelo firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão. Se desejar, você pode [personalizar ou desativar o firewall][agent-firewall].

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o pull request com título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá o indicador **[WIP]**. Aguarde a conclusão; isso pode levar alguns minutos.

4. Quando o pull request estiver pronto, selecione **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, que pode incluir comentários TSDoc e outras documentações. As alterações exatas variam.

6. Depois de revisar as atualizações, volte à guia **Conversation** e role até o final.
7. Você verá que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos entrarão na fila na seção de verificações do pull request. Quando tudo estiver correto, as verificações do aplicativo Astro único devem passar.

## Solicitar alterações ao GitHub Copilot

O trabalho com o Copilot em um pull request não é unilateral. Você pode mencionar o Copilot em comentários — como faria com outros membros da equipe — no PR ou em linhas específicas do código.

Ideias de alterações:

- Adicionar cabeçalhos de comentário no início de cada arquivo de código.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**.
2. Selecione **View Session** para acompanhar o trabalho do Copilot.
3. Selecione **Back to pull request** para retornar ao PR.
4. Depois que o Copilot concluir as alterações, revise o novo commit e a guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, converta o PR de rascunho para pronto para revisão e mescle-o em `main`.

## Revisar o recurso de jogos relacionados

Volte ao PR que o Copilot criou para a issue de jogos relacionados na página de detalhes.

1. Acesse o repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR com título semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** e revise o código gerado.
5. Depois da revisão, volte à guia **Conversation**.
6. Aprove e execute os fluxos de trabalho pendentes, se houver.
7. Quando as verificações passarem, você pode testar o recurso em uma branch do Codespace:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso. Como antes, você pode solicitar ajustes por meio de comentários na guia **Conversation**.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos implementados pelo agente personalizado de acessibilidade. O PR deve incluir o modo de alto contraste e o modo claro solicitado no Mission Control.

1. Volte ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR com título semelhante a **Add high contrast mode to website**.
4. Selecione **Files changed** e revise o código.
5. Confira especialmente:
   - componentes de alternância;
   - persistência das preferências com local storage;
   - estilos dos modos de alto contraste e claro;
   - atributos de acessibilidade, como ARIA;
   - JavaScript/TypeScript que gerencia a seleção de modo.
6. Aprove os fluxos pendentes e aguarde as verificações.
7. Opcionalmente, teste os recursos em uma branch no Codespace:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Inicie o aplicativo e teste os modos de alto contraste e claro no navegador, inclusive após recarregar a página.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode entregar itens reais do backlog e continuar em outras tarefas. Crie algumas issues e atribua-as ao Copilot. Ideias:

- criar um formulário de interesse em apoiadores na página de detalhes;
- implementar paginação na lista de jogos;
- adicionar validação e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo das lições, você:

- **inspecionou os arquivos de instruções** para observar seus efeitos no trabalho do agente;
- **atribuiu issues ao agente de nuvem** e acompanhou a configuração, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** para acessibilidade;
- **monitorou e orientou uma sessão** pelo Mission Control;
- **revisou e iterou nos pull requests**, solicitando alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Se quiser continuar explorando, os outros workshops complementam o que você praticou aqui:

- 🖥️ **[Workshop do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP no IDE.
- 💻 **[Workshop do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com Plan, Autopilot, skills, um agente QA, Playwright MCP e Agent Merge.

Em seu repositório, experimente:

- atribuir uma issue de refatoração ou cobertura de testes ao agente de nuvem;
- criar um agente personalizado para outro domínio;
- configurar `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
