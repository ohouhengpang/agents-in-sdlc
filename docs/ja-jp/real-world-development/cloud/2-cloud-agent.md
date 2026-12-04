---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間が取れずにバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできる draft PR を作成します。面倒な作業を任せることで、開発者はより大きな課題に集中し、開発を加速できます。

Copilot cloud agent を使って、次のことを確認します。

- コード生成用の環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初の Web サイトを作成した開発者がドキュメントを十分に整備していないため、まず、アプリケーションの export 関数に TSDoc の doc comment を追加します。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のゲームを表示すれば、ユーザーは引き続きゲームを見つけられます。まずは、UX の受け入れテストに使える簡単な実装を求めています。この作業はブロッカーですが、現時点では優先度の高い issue が他にもあります。

このような作業は優先度が下がりやすく、Copilot cloud agent に任せるのに適しています。Copilot cloud agent に非同期で作業させれば、開発者は別のタスクに集中し、後から戻って作業をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業できます。たとえば、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法があります。割り当てると Copilot は進捗を追跡する draft pull request を作成し、環境を準備してから作業を開始します。作業中や完了後に Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 適切な範囲の instruction の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作でも、詳しく調べると複雑さが見えてきます。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階を踏んで学び、試し、調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習では、カスタム instruction と Copilot への指示方法を確認しました。カスタム instruction の実習を終えている場合は、`.github/copilot-instructions.md` が機能することを確認できています。まだの場合は、ここで簡単に見ておきましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに用意された instruction file を読み取り専用で確認し、後でその影響を判断できるようにします。

リポジトリの GitHub Web UI で次のファイルを開くか、Codespace を起動済みの場合はその中で開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関する記述を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` に一致するファイルに適用されます。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てるとき、生成された PR にこれらの instruction がどう反映されるか確認してください。後の演習で PR をレビューするときに、同じ内容をもう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰が作業する場合でも、コードを作成するには通常、環境の準備とセットアップ script の実行が必要です。Copilot にタスクを割り当てる場合も同じです。Copilot は SWE と同様に作業します。

Cloud agent は、作業環境に [GitHub Actions][github-actions] を使います。作業を始める前に実行する [セットアップ workflow][setup-workflow] を `.github/workflows/copilot-setup-steps.yml` に作成すると、環境をカスタマイズして、必要な開発 tool と依存関係を利用できるようにできます。このラボは学習の流れがスムーズになるよう、あらかじめ設定されています。単一の Astro アプリであるプロジェクトに、Node.js、プロジェクト依存関係、end-to-end test 用のブラウザー バイナリ、マイグレーションおよび seed 済みの SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の手順に必要な最小限の権限を設定します。Copilot は操作用の独自 token を使います。
    permissions:
      # セットアップ手順の一部としてリポジトリを clone する（依存関係をインストールする場合など）には contents: read が必要です。clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（アプリ全体は Astro + Drizzle/libSQL）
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

      # 単一の Astro アプリで build と test に使うため、ローカル SQLite データベースをセットアップして seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一の job が含まれています。この job は Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger により、リポジトリの **Actions** タブから手動で workflow を実行できます。Copilot の実行を待たずに workflow の成功を確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったくなかったりするプロジェクトも少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを困難にします。Copilot はドキュメントの作成を得意としているため、cloud agent に割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを生成します。後の演習で、その成果をレビューします。

1. 新しいブラウザー タブで github.com の自分のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分すると、Copilot が todo list を作成します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで、数分かかる場合があります。Copilot は環境を作成し（前述の workflow を実行）、プロジェクトを分析して、問題に取り組む方法を判断しています。

13. todo list を確認し、実行予定のタスクを確認します。
14. pull request のタイムラインを下にスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が出るまで、ウィンドウを更新する必要がある場合があります。

16. 実行中のセッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成する過程が表示されます。

この作業には数分かかります。Copilot cloud agent の主な目的は、作業を非同期で実行し、開発者が別のタスクに集中できるようにすることです。この利点を活かすため、もう 1 つのタスクを cloud agent に割り当てたら、アプリケーションに機能を追加するコードを書きます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分けられることです。デザイン チーム向けの関連ゲームのセクションは、実装に長い時間がかからないかもしれません。それでも、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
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
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業中であることを示す 👀 が issue の最初のコメントに表示されます。

![issue の最初のコメントに、Copilot が作業中であることを示す目の emoji が表示されている](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はありません。完了後にレビューできます。次は、カスタム エージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。issue を Copilot に割り当て、非同期で作業させることができます。技術的負債の解消、新しい機能の作成、別の framework へのコード移行などに利用できます。

次の概念を学びました。

- コード生成用の環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた issue の重要性を理解する。
- issue を Copilot に割り当てる。

Copilot がバックグラウンドで作業している間に、[カスタム エージェントの作成と使用][next-lesson]に進みます。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。前のモジュールで説明したカスタム instruction も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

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
