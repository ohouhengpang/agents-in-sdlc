---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、機能を手動で検証し、instruction file を使って標準に従わせました。test や lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

こうしたタスクには、**agent skill** が適しています。skill は、これらの操作を正しい方法で実行するための情報を Copilot に与えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果のレポート形式をカスタマイズする。
- skill を再読み込みして実行する。

## シナリオ

Tailspin Toys は unit test、lint、type check に `quality-checks` skill を使っています。チームは、結果が読みやすくなるようレポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用可能なタスク instruction、実行可能な script、補助 resource をまとめたもので、エージェントが必要に応じて読み込みます。基本的には、skill 名のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown file には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すタイミングに関するガイダンスを記載します。フォルダー内には、skill が使う script やその他の resource を含めることもできます。

> [!NOTE]
> skill に追加のフォルダーや file は必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトに既存のコマンドを使うため、`SKILL.md` だけで構成されています。

skill は、チームで共有して再利用できるリポジトリ asset としてプロジェクトの `.github/skills` に置くことも、ユーザーの `~/.copilot/skills` に置くこともできます。

## skill を確認する

Tailspin Toys のチームが unit test、lint、type check の実行用に作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって、Copilot が skill を呼び出すタイミングを判断することに注目してください。
3. instruction を読み、test と lint の流れをどのように案内しているか確認します。
4. skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接 skill を呼び出すか、自然言語を使って実行できます。Copilot に 3 種類の check を依頼します。

1. Interactive モードでフィルタリングの会話に戻ります。
2. 次の prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何を実行したか、成功したか、tool がどのような結果を報告したかが分かるレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションを file の末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. file は自動的に保存されます。

## 更新した skill を実行する

変更を確認しましょう。Copilot CLI は会話を再起動せずに、編集された skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と**同じ prompt** を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 表示されたレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして実行しました。このレッスンでは、次のことを行いました。

- unit test、lint、type check 用の `quality-checks` skill を確認した。
- 結果のレポート形式をカスタマイズした。
- skill を再読み込みして実行した。

この変更は、機能 PR でフィルタリング機能と一緒に扱います。次は、[Playwright MCP server][next-lesson] を使い、Copilot がサイトを直接操作できるようにします。

## ほかの skill の例

これらのコミュニティ例は参考資料です。演習で追加作業を行う必要はありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション workflow: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
