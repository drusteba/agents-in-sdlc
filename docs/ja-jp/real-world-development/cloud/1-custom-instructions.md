---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにしましょう。[命令ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス指定の命令ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の作業環境と異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を非同期に処理するため、リアルタイムで並べて効果を示すのは困難です。cloud agent が作成するプルリクエストを後の演習でレビューする際に、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発に関するガイドラインと要件があります。たとえば、次のとおりです。

- データ層には必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使うと、Copilot に適切な情報を与え、これらの開発プラクティスに沿ってタスクを実行できます。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えられます。規約、ライブラリ、好みのコメント形式などを指定すれば、より適切な提案やコード スニペットを得やすくなります。リポジトリ全体に適用する命令と、ファイルの種類やタスクに応じた命令を作成できます。

命令ファイルは 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信される単一の命令ファイルです。Copilot への多くのチャットや CLI リクエストに関係する、プロジェクト全体の情報を記載します。使用する技術スタック、開発内容の概要、ベスト プラクティス、全般的なガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式に対する命令です。TypeScript や Astro などの言語、UI コンポーネントの作成やユニット テストの追加といったタスクのガイドラインを記載できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの命令と `applyTo` フロントマターが付いた `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準形式の命令ファイル][custom-instructions-support]もサポートしています。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次のようにします。

- `copilot-instructions.md` には、作成中の内容、プロジェクトの構造、全般的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、ファイルの種類 (ユニット テスト、Astro コンポーネント、データ層など) や特定のタスクに関する詳細な命令に使います。
- 自然な言葉で、明確なガイダンスを記載します。望ましいコードと避けるべきコードの例を示します。

命令ファイルの作成方法も、AI の使い方と同様にひとつではありません。試しながら、プロジェクトで役立つ方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な命令ファイルを用意しましょう。このプロジェクトのファイルには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのものがあります。
>
> Copilot に命令ファイルを作成させることもできます。利用する画面ごとに操作は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このワークショップでは、関連する箇所で説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスクごとの複数の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。冒頭の `applyTo` フィールドが、リポジトリのルートからの相対パスで対象ファイルを指定する glob です。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトのユニット テストを作成するための命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの命令ファイルや、プロジェクトの既存ファイルへのリンクがあります。大きな命令セットを再利用しやすい複数のファイルに分け、コード生成の例を Copilot に示せます。ここにあるパスはリポジトリのルートではなく、命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはまだありません。次の手順で TSDoc のドキュメント コメントとファイル先頭のコメント ヘッダーを追加します。

## リポジトリ全体の標準を追加する

次はこの演習で唯一の編集作業です。コード内に TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーを記載するルールを、プロジェクト全体に追加します。cloud agent は、この作業環境で後から割り当てる issue に取り組む際に、このルールを読み込みます。

編集する前に、作業用のブランチを作成します。cloud agent は issue の対象ブランチから命令を読み込みますが、変更をきちんとコミットできるようにします。

1. codespace のターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、プロジェクト レベルの情報を Copilot に提供します。コーディング標準を文書化して、コード提案の改善につなげましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールがありません。
3. 既存の標準の直後に、次の Markdown を追加します。ファイル ヘッダーと TSDoc のドキュメント コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に置いて全体に適用することも、特定の言語、ファイル形式、タスク向けの `*.instructions.md` として作成することもできます。ドキュメント コメントのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は、issue が対象とするブランチの命令ファイルを読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、命令の変更を `main` にマージしておく必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。次の演習で issue に取り組む際、cloud agent はこの命令を読み込みます。

> [!TIP]
> ワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して `main` に直接コミットできます。ここでは、実際のプロジェクトに近い手順にするためブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。この作業環境の後半で cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されていることを確認できます。

次は、初めての issue を [Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [カスタム命令を作成するベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
