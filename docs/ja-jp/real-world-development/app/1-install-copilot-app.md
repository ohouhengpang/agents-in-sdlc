---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI pipeline をすぐに利用できます。自分ですべての作業を行うのではなく、それぞれ独立した workspace で複数のエージェントを並列に指示し、繰り返し作業を自動化する workflow を想定しています。Node.js のインストールとプロジェクトの準備が完了したので、次は app をインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトを app に追加する。
- テンプレートで用意されたバックログなど、workspace の使い方を確認する。
- クイックチャットを試して app について質問する。

## シナリオ

チームは、増え続けるバックログに取り組むために AI エージェントを導入しています。Copilot app では、issue の選択、エージェントの実行、変更のレビュー、pull request のマージを 1 か所から指示できます。このレッスンでは、app をインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料のいずれかのプラン（Pro、Pro+、Business、Enterprise）を利用してください。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** policy を有効にする必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使用するには、まずインストールします。Windows、macOS、Linux 向けのバージョンが用意されています。app をインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用する platform 向けの app をダウンロードし、ページに記載された手順に従ってインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインする手順に従います。データ所在地に対応する GitHub Enterprise Cloud を利用している場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` の hostname を入力します。

   GitHub Enterprise Server を使用している場合は、最初に cloud account で onboarding を完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従って、ブラウザーで app を承認します。

5. onboarding 中にリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択をスキップして、onboarding 後に追加することもできます。
6. prompt が表示されたら theme を選び、onboarding を完了します。
7. サイドバーの **Sessions** にリポジトリが表示されていることを確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しい session を作成し、**Add GitHub repository** を選びます。前提条件のレッスンで控えた owner 名とリポジトリ名を入力します。
9. リポジトリがサイドバーに表示されることを確認します。このレイアウトでは、`tailspin-toys` などのリポジトリ folder は **Sessions** の下にまとめられ、個々の session はそれぞれのリポジトリの下に表示されます。

## workspace を確認する

プロジェクトを接続したら、workspace の使い方を確認します。サイドバーには次の領域があります。

- **New** - ここから Copilot との新しい chat session を開始できます。
- **Pull requests** - app の GitHub 統合で表示される pull request です。app を離れずに pull request の閲覧、絞り込み、CI 状態の確認、レビューを行えます。
- **Issues** - 同じように表示される issue です。issue の閲覧や絞り込み、issue からの session 開始ができます。
- **Automations** — schedule またはオンデマンドで実行する、保存済みの agent task です。todo list や定期的な project 保守など、手間のかかる作業を任せるのに便利です。振り返りでは追加のワークショップ課題ではなく、次のステップとして紹介します。
- **Customize** - MCP server、plugin、skill などの component を追加して Copilot app の機能を拡張します。この領域を使って Playwright MCP を設定します。
- **Chats** — branch や独自の workspace を必要としない、簡単な質問やブレインストーミング向けの chat です。最初の chat を開始すると表示されます。表示されない場合は、**Sessions** の横にある **+** を選択して最初の chat を始めます。
- **Sessions** — リポジトリの folder と agent session をまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ view が開き、その下にある session を選ぶと会話に戻ります。各 session は独自の分離された workspace で動くため、変更が競合することなく複数を並行して実行できます。最初の session は星評価を追加する際に作成します。

ワークショップを進めながら、workspace の使い方を確認していきます。

> [!TIP]
> 操作方法が分からない場合や、何かできるか確認したい場合は Copilot に質問してください。方法を案内してくれます。

### 用意されたバックログを確認する

バックログを持たない project はほとんどありません。Tailspin Toys も同様です。template からリポジトリを作成した際に用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリ folder を選択します。個々の session ではありません。次に、リポジトリ上部の navigation で **Issues** を選択します。
2. issue 番号を前提にせず、タイトルで次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue から agent session を開始できます。最初の小さな変更を完了した後、フィルタリング issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。他のリポジトリの作業項目を確認するには、そのリポジトリも app に追加してください。

## クイックチャットを試す

app に慣れるには、*app 自体*について質問してみましょう。**クイックチャット**を使うと、branch や worktree を作成せずに質問やブレインストーミングができます。session を必要としない、短時間の質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選択し、新しい chat を開きます。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選択して最初の chat を開始します。開始後に **Chats** が表示されます。
2. app 自身の session の動作について質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話 view で回答を読みます。各 session が専用の git worktree で動くため、変更を競合させずに複数の agent を並行して実行できることが分かります。会話はそのまま続けることも、新しい chat を開始することもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して workspace を確認しました。次のことを学びました。

- app をインストールして GitHub にサインインする。
- GitHub repository から project を追加する。
- workspace の使い方を確認し、**Issues** で用意されたバックログを見つける。
- クイックチャットで短い質問をする。

次は[最初の agent session を開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app で agent session を使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
