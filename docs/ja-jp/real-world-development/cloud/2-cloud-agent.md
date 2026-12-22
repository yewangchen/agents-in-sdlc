---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ課題、更新が必要なレガシ コード、時間がなくバックログに残った機能要望などがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかるタスクを任せることで、開発者はより大きな課題に集中できます。

Copilot cloud agent では、次の内容を確認します。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 明確な範囲を持つ Issue の重要性
- Copilot への Issue の割り当て

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを残しておらず、コードの説明がまったくありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のタイトルを「関連ゲーム」として表示します。完成された実装はまだ必要なく、UX の受け入れテストに使えるものを求めています。これは現在のブロッカーですが、優先度がより高い別の Issue もあります。

いずれも優先順位が下がりやすいタスクで、Copilot cloud agent に任せるのに適しています。Copilot cloud agent がバックグラウンドで作業している間、開発者は他のタスクに集中し、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てられると、Copilot は進行状況を示すドラフトのプルリクエストを作成し、環境を準備してタスクを開始します。作業中でも完了後でもセッションを確認できます。提案内容のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業でも、詳しく調べると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、適応させます。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と Copilot への影響を確認しました。カスタム指示の演習をすでに行った場合は、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認してください。後から、その影響を確認できます。

リポジトリの GitHub Web UI、または起動中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc コメントに関する内容を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターが `**/*.test.ts` ファイルに指示を適用していることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、作成された PR に TSDoc コメント、TypeScript の規約、コメント ヘッダーが反映されているか確認します。後の演習で PR をレビューするときにも取り上げます。

## Copilot cloud agent の開発環境を準備する

コードの作成では、通常、適切な環境と初期化スクリプトが必要です。Copilot にタスクを割り当てる場合も同様で、ソフトウェア エンジニアのように環境で作業します。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールや依存関係を利用できるようになります。このワークショップでは、学習をスムーズに進められるよう、必要な設定が済んでいます。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、単一の Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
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

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

他の GitHub Actions ワークフローと同様ですが、次の点に注意してください。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot の実行を待たずに、正常に動作するかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古くなっていたり不足していたりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成が得意なので、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して、新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   関数やメソッドには、必要に応じて動作を説明する TSDoc のドキュメント コメントを含めるという組織の要件があります。しかし、最近の更新ではこの標準が守られていません。動作を明確にするドキュメント コメントを追加するため、既存コードを更新してください。
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot に Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot がタスク リストを作成したことを確認します。

> [!NOTE]
> Copilot のタスク リストが PR に表示されるまで、数分かかることがあります。Copilot は環境を準備し (先ほどのワークフローを実行します)、プロジェクトを分析して、問題に取り組む方法を決めています。

13. リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ブラウザーを更新する必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot の作業を確認します。コードを調査して状態を把握し、計画を考え、コードを作成する様子が分かります。

数分かかることがあります。Copilot cloud agent の大きな利点は、タスクを非同期で実行できることです。別の作業に取り組みながら、もう 1 つのタスクを Copilot cloud agent に割り当て、アプリケーションの機能を追加する作業を始めましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けに関連ゲームを追加する作業は短時間で済むかもしれませんが、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   ゲーム詳細ページに関連ゲームを表示して、ユーザーが他のゲームを見つけやすくしたいと考えています。デザイン チームが UX を検討し、受け入れテストを行う予定です。要件は次のとおりです。

   - 指定されたゲームを除き、同じカテゴリの他のゲームを返すデータ アクセス ヘルパーを `src/lib/` に追加する
   - そのヘルパーを使って、ゲーム詳細ページに「関連ゲーム」セクションを表示する
   - 関連ゲームがない場合を処理する
   - 新しいヘルパーのユニット テストを作成する
   - PR 作成前にすべてのテストが成功することを確認する
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Copilot に Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![Issue に Copilot の作業中を示す目の絵文字が表示された画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューできます。それでは、カスタム エージェントの作成と使用に進みましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当て、非同期で処理できます。技術的負債への対処、新機能の作成、別のフレームワークからのコード移行などに利用できます。

この演習では、次のことを確認しました。

- コード生成環境をカスタマイズする方法
- 操作を安全に行う方法
- 明確な範囲を持つ Issue の重要性
- Copilot への Issue の割り当て

cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も適用されます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
