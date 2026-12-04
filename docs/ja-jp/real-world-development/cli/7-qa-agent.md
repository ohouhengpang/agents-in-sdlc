---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動 check を実行し、Playwright MCP でブラウザーからフィルタリングを確認しました。次は、明確な QA プロセスを持つカスタム エージェントに、これらの機能をまとめます。

このレッスンでは、次のことを行います。

- カスタム エージェントが instruction、skill、MCP tool と連携する方法を確認する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA エージェントを選択し、フィルタリング issue の要件と照らし合わせて報告内容を確認する。

## シナリオ

Tailspin Toys は、pull request (PR) を作成する前に、要件、コード品質、自動 check、test coverage、ブラウザー上の動作を一貫して確認したいと考えています。カスタム エージェントを使うと、QA プロセスをまとめて実行し、再利用できるレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown のプロファイルで定義する専門化された Copilot です。目的、instruction、使用できる tool をプロファイルに記載します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

このレッスンで使うカスタマイズには、それぞれ異なる役割があります。repository instruction はチーム標準を説明し、`quality-checks` skill は繰り返し実行できる check をまとめ、Playwright MCP はブラウザー tool を提供します。QA プロファイルは、それらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルの作成を Copilot に依頼します。プロファイルには、QA で実行する check と守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次のカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、Copilot が意図した QA の流れと制約を正しく取り込んだか確認します。これにより、検証だけを行うつもりなのに、不完全または範囲の広すぎるエージェントが変更を加えることを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須で、`name` は省略可能です。`name` を含めると一覧で分かりやすくなります。
3. プロファイルの instruction を読み、QA が要件を確認し、repository instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. 根拠を示した報告を行うこと、実装コードを変更する前に許可を求めること、変更を commit したり pull request を開いたりしないことを確認します。
5. いずれかの役割や制約が不足していたら、続ける前に既定のエージェントへ修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は、会話を開始するときにプロジェクト エージェントを読み込みます。プロファイルを作成した後、同じフィルタリングの会話を再開します。これにより、QA エージェントは既存の issue と計画の決定を参照できます。

1. 次の prompt を使って QA エージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりのエージェントが一覧に表示されない場合があります。プロファイルは存在するので、上記のコマンドで有効にできます。

2. 次の prompt で、機能をレビューするよう QA エージェントに依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了したら、レポートをすべて確認します。

## まとめと次のステップ

再利用可能な専門的役割を追加し、その成果をレビューしました。このレッスンでは、次のことを行いました。

- カスタム エージェントが instruction、skill、MCP tool と連携する方法を確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、フィルタリング issue の要件と照らし合わせて報告内容を確認した。

実装、skill の更新、QA プロファイル、test、検証レポートが揃いました。次は、[それらを機能の PR にまとめて Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
