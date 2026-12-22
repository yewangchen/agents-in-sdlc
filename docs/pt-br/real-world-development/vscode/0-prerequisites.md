---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, prepare tudo o que você precisa. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [Codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configure o repositório do laboratório

Para criar uma cópia do repositório em que trabalhará, use o [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório.

1. Em uma nova janela do navegador, acesse o [modelo do Tailspin Toys][tailspin-template].
2. Crie sua cópia selecionando **Use this template** na página do repositório. Depois, selecione **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções dos mentores. Caso contrário, use uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**), pois você o usará no laboratório.

> [!NOTE]
> **Seu backlog está pronto**
>
> Ao criar o repositório a partir do modelo, um backlog de issues será criado automaticamente. Você trabalhará com essas issues durante todo o workshop — não precisará criar nenhuma manualmente.

## Crie um Codespace

Em seguida, use um Codespace para concluir os exercícios.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código diretamente no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Seleção do botão Code](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e selecione **+** para criar um Codespace.

    ![Criação de um Codespace](../../../_images/ex0-create-codespace.png)

A criação do Codespace levará alguns minutos. Aproveite esse tempo para explorar outros recursos do GitHub Copilot.

> [!CAUTION]
> Você retornará ao Codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop foi criado para ser executado em um Codespace ou em um [dev container][dev-containers] local. Ambas as opções garantem todos os pré-requisitos necessários. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Use o GitHub Copilot Chat e o modo agente

Para acessar o modo agente do GitHub Copilot Chat, você precisa da extensão GitHub Copilot Chat instalada no IDE, o que já será verdade em um GitHub Codespace.

> [!TIP]
> Se não tiver a extensão GitHub Copilot Chat instalada, [instale-a pelo Visual Studio Code Marketplace][copilot-chat-extension]. Também é possível abrir a visualização Extensions, procurar **GitHub Copilot Chat** e selecionar **Install**.

Depois de instalar a extensão, pode ser necessário autenticar sua conta do GitHub.

1. Volte ao Codespace.
2. Se não vir o Copilot Chat à direita no editor, selecione o ícone **Copilot Chat** no topo.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione Enter.
4. Se não estiver autenticado, siga as instruções para entrar no GitHub.

    ![Exemplo de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Depois da autenticação, a janela do Copilot Chat aparecerá.

## Resumo

Parabéns: você criou uma cópia do repositório do laboratório e iniciou a criação do Codespace que usará ao escrever código.

## Próxima etapa

Vamos colocar o Copilot para trabalhar. Continue no [Exercício 1 - Instruções personalizadas][next-lesson], onde você ensinará as convenções do projeto.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Primeiros passos com Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
