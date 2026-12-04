---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の開発ワークフローを実践しました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトと最初から登録されている絞り込みの issue を確認しました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- 絞り込みの issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を確認しました。
- 品質保証 (QA) のカスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証根拠を評価しました。
- 絞り込みの変更全体をレビューし、絞り込み PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、省略可能な cloud agent への委任に使うスラッシュ コマンドを確認しました。

## 作成したもの

このワークショップには、更新した `main` からそれぞれ別のブランチを作成する、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と未評価であることを示す表示を、ゲーム カードに追加します。
2. **絞り込みと品質ワークフロー:** 絞り込み機能を実装し、命令を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

絞り込みの計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を通じた Copilot のブラウザー操作など、いくつかの方法でコードを確認しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、更新した形式で結果を報告しました。QA はこれらの結果に要件とテスト カバレッジのレビューを加え、PR を作成する前の準備を確認しました。

追加するテストは、実際に不足しているカバレッジを補うものであるべきです。QA を実行しても新しいテストが不要な場合があります。コードと検証の根拠を確認してからマージを許可し、変更後は関係する検証を再実行してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整してください。命令は標準を定め、スキルは繰り返し実行するタスクをまとめ、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認しましょう。

タスクに合った**モードとモデル**を選びます。実装前に方針を検討するには **Plan**、範囲の明確な変更を対話しながら進めるには **Interactive**、範囲を限定したタスクを任せるには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャだけでなく、コンテキストも重要です。何を作るのか、なぜ必要か、どのように作るのかを明確に伝えると、結果が大きく変わります。

## さらに学ぶ

基本的なワークフローを学びました。次の CLI 機能も確認してみましょう。

- `/review` で、コード レビュー エージェントに変更を分析させます。
- `/rubber-duck` で、問題について相談し、別の視点を得ます。
- `/fleet` で、独立したサブタスクを並行して調整します。
- `/worktree` で、別のタスクを分離します。
- `/delegate` で、タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールの使い方を上達させる一番の方法は、使い続けることです。実運用のコードや趣味のコードに使ったり、長年作りたいと思っていた小さなアプリを形にしたりしてみましょう。チームで知識を共有し、互いに学び合ってください。ドキュメントも引き続き確認しましょう。

Tailspin Toys をターミナルから拡張したい場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進んでください。別の作業環境を試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認します。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
