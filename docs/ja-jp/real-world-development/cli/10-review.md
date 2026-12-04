---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローを進めました。具体的には、次のことを行いました。

- Codespace を準備して Copilot CLI をインストールし、プロジェクトを確認して、登録済みのフィルタリング issue を見つけた。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルタリング issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューした。
- カスタム instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行した。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認した。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、coverage、skill の結果、ブラウザーでの検証の根拠を評価した。
- フィルタリングに関する変更全体をレビューし、Agent Merge に PR の処理を許可した。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認した。

## リリースした内容

このワークショップでは、更新済みの `main` からそれぞれ別のブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と、評価がない場合の明示的な表示をゲーム カードに追加する。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成し、関連する test を追加する。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップの手順を簡潔にするため、これらの作業は 1 つの PR にまとめています。

## 検証の種類

自動 test、自分で行うブラウザー確認、MCP 経由で Copilot が行うブラウザー確認を組み合わせて、コードを検証しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告しました。QA エージェントは、それらの結果に要件と test coverage のレビューを加えて PR の前にまとめました。

追加した test は、実際に存在する不足を補うものであるべきです。QA 実行時に test の追加が不要な場合もあります。マージを許可する前にコードと検証の根拠を確認し、変更後は影響を受けた根拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストや tool は、その作業に影響します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA プロファイルの作成、MCP server の設定を行いました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し実行できるタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP server は外部 tool に接続します。エージェントの要約だけではなく、実際の変更と tool の結果をレビューしてください。

タスクに応じて**モードとモデル**を選びます。実装前に方針を検討するときは **Plan**、範囲を絞った変更に参加しながら進めるときは **Interactive**、範囲の明確な作業を任せるときは **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選んでください。

基盤と同じように、コンテキストも重要です。何を作りたいか、なぜ必要か、どのように進めたいかを明確に伝えると、出力は大きく変わります。

## さらに試す

中核となるワークフローを完了しました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` で code review agent に変更の分析を依頼する。
- `/rubber-duck` で問題を話し合い、別の観点を得る。
- `/fleet` で独立したサブタスクを並行して実行する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

どの tool も、使い続けることが上達への近道です。本番コード、趣味のコード、長い間作りたいと思っていた小さなアプリなどで活用してください。チームと学んだことを共有し、チームからも学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys をさらに拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。他の環境を比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
