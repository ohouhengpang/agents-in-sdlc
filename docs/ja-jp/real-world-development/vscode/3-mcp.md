---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

agent mode でフィルタリング機能を作成しました。pull request を開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP server が Copilot に tool を追加する方法を学ぶ。
- Playwright MCP server を workspace に追加する。
- ブラウザーでフィルタリング機能を手動でテストするよう Copilot に依頼する。
- ブランチを公開し、フィルタリング作業の pull request を作成する。

## Model Context Protocol (MCP) とは

Copilot は、エディターの外にアクセスできると、agent mode の機能をさらに活用できます。Model Context Protocol (MCP) はそのための標準的な方法です。エージェントが外部 tool やサービスと通信できます。

![agent mode の内部と、コンテキスト、LLM、tool（MCP server や VS Code 拡張機能が提供する tool を含む）とのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI agent が外部 tool やサービスと通信するための仕組みです。MCP を使うと、AI agent はリアルタイムで外部 tool やサービスとやり取りできます。これにより、最新の情報（resources）にアクセスし、ユーザーに代わって操作（tools）を行えます。

tool と resource には MCP server を通じてアクセスします。MCP server は AI agent と外部 tool / service をつなぐ橋渡し役です。既存の API や NPM package などのローカル tool との通信を管理します。各 MCP server は、AI agent が利用できる別々の tool と resource のセットを表します。

よく使われている MCP server には、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスします。AI agent は新しいリポジトリの作成、既存リポジトリの更新、issue や pull request の管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。AI agent は Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

ほかにも、さまざまな tool や resource を提供する MCP server があります。GitHub は、エコシステム内での発見や貢献を促進するために [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP server をプロジェクト内の他の依存関係と同じように扱ってください。使用する前にソース コードを慎重に確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server だけを使用し、機密性の高い resource や操作にアクセスさせる場合は注意してください。
## MCP の設定を確認する

`.vscode/mcp.json` file で、この VS Code workspace で利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` server が設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` の設定はプロジェクト テンプレートに含まれています。前の演習で Copilot がバックログの issue を読み取れたのは、この設定のおかげです。[リモート GitHub MCP server][remote-github-mcp-server] を使用するため、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot が初めて tool を使うときに GitHub 認証を行います。

## Playwright MCP server を追加する

次に、2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は Copilot が操作できるブラウザーを提供するため、機能をテストするのに役立ちます。

1. `.vscode/mcp.json` に `github` と並べて `playwright` entry を追加します。file は次のようになります。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. file を保存します。

リモートの `github` server とは異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は Playwright に画面を表示せずブラウザーを実行させます。Codespace には表示用デスクトップがないため、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトは end-to-end test にすでに Playwright を使っているため、必要なブラウザーもインストール済みの場合がほとんどです。Copilot が後でブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行してから再試行します。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が server の tool を初めて使うときに server を起動し、信頼するかどうかを確認します。

1. `.vscode/mcp.json` で `playwright` entry の上に **Start** 操作が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code で server を信頼するよう求められたら、設定を確認して、起動を許可します。

手動での起動は省略できます。その場合、次の手順で Copilot が初めて tool を使うときに VS Code が server を起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] により、Copilot は実際のブラウザーを操作できます。自分でアプリを操作して確認する代わりに、エージェントにページを開かせて移動し、filter を適用して結果を読み取らせ、その内容を要約させます。会話を離れずに機能の動作を確認できます。

Playwright MCP server は、スクリーンショットではなくページの [accessibility tree][playwright-mcp-server] を使います。エージェントは、支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を扱います。そのため、機能の簡単な確認がアクセシビリティの軽い確認にもなります。

server を接続し、アプリを起動したら、次の prompt で作成したフィルタリング機能をテストするよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server 経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ条件に照らし合わせて報告を読み、問題があれば質問したり、pull request を開く前にコード修正を依頼したりします。

> [!NOTE]
> test を実行するには、アプリが `http://localhost:4321` で動作している必要があります。dev server を停止した場合は、prompt を送信する前に再起動します。Copilot が Playwright MCP server を初めて使う際、ブラウザーをダウンロードする場合があります。ブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
## ブランチを公開して pull request を作成する

機能が動作することを確認できたら、チームがレビューできるように pull request (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace で **Source Control** パネルに移動し、Copilot が加えた変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを選択し、commit message を生成します。

   ![Copilot が変更した内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリに push します。

## pull request を作成する

github.com や GitHub command-line interface (CLI) を使って pull request を作成できます。ここでは GitHub Copilot に作成を依頼します。Copilot は関連 issue を検索し、その issue に関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. agent picker で **Agent** が選択されていることを確認します。Copilot が GitHub tool を使えるようにします。
3. 次の prompt で PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めて操作を行うために **Continue** を求めたら、必要に応じて選択します。GitHub tool を初めて使う場合は GitHub への認証が求められることがあります。画面の案内に従ってください。
5. Copilot が issue を検索し、適切なものを見つけて PR を作成する様子を確認します。
6. Copilot が作成したリンクを選択して PR を確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) と MCP server が Copilot に tool を追加する方法を学んだ。
- Playwright MCP server を workspace に追加した。
- ブラウザーでフィルタリング機能を手動でテストするよう Copilot に依頼した。
- ブランチを公開し、フィルタリング作業の pull request を作成した。

MCP server を使って機能を**テスト**しました。Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティのレビューなど、特定のタスクに役立つ[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
