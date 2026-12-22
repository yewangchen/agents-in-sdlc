---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Há várias formas de compartilhar contexto específico com o Copilot. Uma das principais são os [arquivos de instruções][instruction-files], usados para fornecer orientação sobre a geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções do repositório e arquivos específicos de caminhos;
- gerar a primeira parte da filtragem (um helper de editoras) com as instruções atuais;
- adicionar um novo padrão global a `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o novo padrão no código gerado;
- confirmar as alterações e a base de filtragem em `main`.

> [!CAUTION]
> O código gerado pode divergir dos padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a tendência de mudança após atualizar as instruções, não reproduzir exatamente a saída.

## Arquivos de instruções

### Cenário

A Tailspin Toys possui diretrizes para suas práticas de desenvolvimento:

- A camada de dados deve sempre ter testes unitários.
- A interface deve usar tema escuro e visual moderno.
- O código deve incluir comentários TSDoc.
- Cada arquivo deve começar com um comentário que explique sua finalidade.

Os arquivos de instruções garantirão que o Copilot tenha as informações necessárias para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Você pode especificar convenções, bibliotecas e tipos de comentários preferidos, além de criar instruções globais ou específicas para tipos de arquivo.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações ao repositório;
- arquivos `.github/instructions/*.instructions.md`, específicos para linguagens, tipos de arquivo ou tarefas.

> [!NOTE]
> Arquivos de instruções são usados para geração de código no Copilot Chat, não para preenchimento automático ou sugestões de próxima edição.

## Explore os arquivos de instruções do projeto

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e examine os arquivos para Astro, Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e examine como ele referencia outros arquivos e exemplos do projeto.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Crie uma branch

1. Volte ao Codespace.
2. Abra um terminal e crie uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat**.

1. Feche as guias abertas anteriormente.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** na lista de agentes do Chat.
4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá alterar o helper e seus testes.
6. Observe que o helper usa convenções de tipagem e da camada de dados.
7. Observe se o código gerado ainda não contém comentários TSDoc ou cabeçalho no arquivo.

> [!CAUTION]
> O Copilot pode adicionar comentários mesmo sem serem solicitados, pois é probabilístico. O importante é observar a consistência após a atualização das instruções.

## Adicione um novo padrão ao repositório

1. Abra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**.
3. Adicione estas linhas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Execute novamente o prompt

1. No Copilot Chat, selecione **New Chat**.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo pode agora começar com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe também um comentário TSDoc no helper.

## Confirme e envie as alterações

1. Use:

   ```bash
   git status
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

2. Crie e mescle um pull request da branch atual para `main`.
3. Depois da mesclagem, volte a `main` e atualize o repositório.

## Resumo e próximos passos

Você explorou as instruções do projeto e viu como o Copilot adota um novo padrão após a atualização. Em seguida, você colocará essas instruções em ação no [modo agente][next-lesson].

## Recursos

- [Instruções personalizadas para GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
