---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより重要な仕事に集中できるようにします。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- 範囲を明確に定めた issue の重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作った請負業者が残したドキュメントは不十分で、実際にはほとんど存在しません。まず、アプリケーション内のエクスポートされた関数に TSDoc のドキュメント コメントを追加したいと考えています。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームも閲覧できるようにします。現時点では完成された実装は必要なく、UX の受け入れテストに使えるものを希望しています。この作業は現在のブロッカーですが、さらに優先度の高い issue もあります。

いずれも優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、開発者が別の作業に集中している間に非同期で処理できます。後から Copilot の作業をレビューし、期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub issue を Copilot に割り当てる][assign-issue]方法があります。割り当てられると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を設定して、タスクに取り組み始めます。作業中でも完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 適切な範囲の命令が重要な理由

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、掘り下げると複雑さが見えてきます。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして段階的に使い、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と、Copilot を導く仕組みを学びました。カスタム命令の演習をすでに完了した場合は、`.github/copilot-instructions.md` が機能することを確認したはずです。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる命令ファイルを読み取り専用で確認して、後でどのように影響するかを確かめましょう。

GitHub の Web UI または起動済みの codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — TypeScript の規約と TSDoc のドキュメント コメントに関する **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` — `**/*.test.ts` に適用する `applyTo` フロントマターを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てたら、生成されたプルリクエストで TSDoc のコメント、TypeScript の規約、コメント ヘッダーを確認します。これらの指針は命令ファイルから取得されます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰がコードを書く場合でも、通常は必要な環境とセットアップ スクリプトを用意します。Copilot にタスクを割り当てる場合も同様です。Copilot はソフトウェア エンジニアのように作業します。

cloud agent は GitHub Actions を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成し、作業開始前に実行できます。これにより、必要な開発ツールや依存関係を利用できるようになります。演習の手順を簡潔にするため、必要な設定は事前に用意されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用にマイグレーションと初期データ投入を済ませた SQLite データベースが準備されます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # ここに記述する手順に必要な最小限の権限を設定します。Copilot の操作には専用トークンが使われます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリをクローンする場合は `contents: read` が必要です。クローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL)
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

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースをマイグレーションして初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同様の形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあり、Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot が実行するのを待つ代わりに、正常に実行されるかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古い情報しかないプロジェクトや、ドキュメントがほとんどないプロジェクトは少なくありません。これは放置されやすい技術的負債です。生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成を得意としているため、cloud agent に割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルが付いた、新しく作成されたプルリクエスト (PR) を開きます。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が ToDo リストを作成したことを確認します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで数分かかる場合があります。前述のワークフローを実行して環境を作り、プロジェクトを分析して、最適な進め方を検討しています。

13. リストを確認し、実行予定のタスクを把握します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するために、ウィンドウの再読み込みが必要な場合があります。

16. ライブ セッションをスクロールし、Copilot が問題に取り組む様子を確認します。コードを調べて状態を理解し、方針を検討してからコードを作成する流れを確認できます。

これには数分かかる場合があります。Copilot cloud agent の主な目的は、作業を非同期で実行して、ほかのタスクに集中できるようにすることです。この機能を活用するため、別のタスクも Copilot cloud agent に割り当ててから、アプリに機能を追加する作業を進めます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分けられることです。デザイン チーム向けに関連ゲームのセクションを追加する作業が短時間で終わるとしても、その時間を別のタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

少しすると、issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![issue の作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent はソフトウェア エンジニアと同じように作業するので、常時監視する必要はなく、完了後にレビューできます。次はカスタム エージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に issue を割り当てると、非同期に作業を依頼できます。技術的負債の解消、新機能の追加、別のフレームワークへのコード移行などに利用できます。

次のことを学びました。

- コード生成環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- 範囲を明確に定めた issue の重要性。
- issue を Copilot に割り当てる方法。

Copilot がバックグラウンドで作業している間に、カスタム エージェントの作成と使用に取り組みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで学んだカスタム命令も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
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
