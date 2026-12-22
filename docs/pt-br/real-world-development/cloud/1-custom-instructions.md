---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser feita de determinada forma — ou há informações de contexto que o Copilot deve conhecer — você deve garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a maneira de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você deseja, mas *como* deseja que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções específicos de caminhos;
- adicionar um novo padrão global do repositório a `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos ambientes do VS Code e CLI, você não executará um prompt de *antes/depois* aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções posteriormente neste workshop ao revisar os pull requests gerados pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como toda boa empresa de desenvolvimento, a Tailspin Toys possui diretrizes e requisitos para suas práticas de desenvolvimento, incluindo:

- A camada de dados deve sempre ter testes unitários.
- A interface deve usar tema escuro e um visual moderno.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo a finalidade dele.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações necessárias para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso poderoso ajuda a direcionar o Copilot a obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de código, bibliotecas e até tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos em contextos de tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **todas** as solicitações ao repositório. Esse arquivo deve conter informações do projeto relevantes para a maioria das solicitações de chat ou CLI.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Use-os para fornecer orientações sobre linguagens como TypeScript ou Astro, ou sobre tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar em seu IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, não para preenchimento automático ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam os arquivos de instruções tanto em nível de repositório quanto `*.instructions.md` (com o frontmatter `applyTo`) ao gerar código.
>
> Por fim, o Copilot [suporta arquivos de instruções usando outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre criação de arquivos de instruções está além do escopo deste workshop. Os exemplos no projeto mostram uma abordagem representativa. Em linhas gerais:

- Mantenha o `copilot-instructions.md` focado em orientação do projeto, como descrição do que está sendo criado, estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo (testes unitários, componentes Astro, camada de dados) ou tarefas.
- Use linguagem natural. Torne as orientações claras e forneça exemplos do que o código deve e não deve fazer.

Não existe uma única maneira correta de criar arquivos de instruções, assim como não existe uma única maneira correta de usar IA. A experimentação ajudará a definir o melhor para seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará arquivos para vários tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada ambiente os expõe de forma diferente — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizadas deste projeto

Dedique um momento para ler os arquivos de instruções fornecidos pelo repositório: há um arquivo central `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada de **GitHub Actions Workflows**. Ela se aplica a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e examine os arquivos. Há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob relativo à raiz do repositório que determina quais arquivos recebem as instruções. Aqui, qualquer arquivo de teste TypeScript, como um correspondente a `**/*.test.ts`, será incluído.
5. Observe as instruções específicas para criar testes unitários deste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e vá ao final. Observe os links para outros arquivos de instruções, como `unit-tests.instructions.md`, e para arquivos existentes do projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e direcionar o Copilot a exemplos a seguir. Os caminhos são relativos ao próprio arquivo de instruções, não à raiz do repositório.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário no arquivo.

## Adicione um novo padrão ao repositório

A próxima etapa é a única edição deste exercício: adicione uma regra global que exige documentação no código por meio de comentários TSDoc e cabeçalhos de comentário no nível do arquivo. O agente de nuvem usará essa orientação ao trabalhar nas issues atribuídas a ele posteriormente neste workshop.

Antes da edição, crie uma branch (o agente de nuvem lerá suas instruções a partir da branch definida pela issue, mas você fará o commit das alterações de forma organizada):

1. No terminal do Codespace, crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado anteriormente, `.github/copilot-instructions.md` fornece informações do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados para melhorar as sugestões.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima da linha 27. Observe que ela documenta os padrões de código do projeto, mas não contém uma regra para documentação no código.
3. Adicione estas linhas logo abaixo dos padrões existentes para instruir o Copilot a adicionar cabeçalhos de comentário e comentários TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como visto na lição anterior, arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo do repositório é o local correto para padrões gerais, como a regra de comentários que você acabou de adicionar.

## Faça commit, envie e mescle a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch definida pela issue. Quando você atribuir uma issue ao Copilot no próximo exercício, o Copilot criará uma branch a partir de `main`, portanto as alterações nas instruções precisam estar em `main` para que ele possa usá-las.

1. Prepare e faça o commit:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e mescle-o. Depois, o agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, pode pular a branch e fazer o commit diretamente em `main`. A etapa da branch mostra como esse processo seria conduzido em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global a `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests que o agente de nuvem gerará no restante deste workshop.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
