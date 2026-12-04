---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスを使ったり、Copilot で追加の自動化を利用できるようにしたりする必要があります。MCP server を使うと、Copilot CLI に組み込まれていない tool やサービスも利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を理解する。
- Playwright MCP server がまだ利用できない場合は追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を試す。

## シナリオ

unit test と end-to-end test は重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot が Web サイトをユーザーと同じように操作できるようにすると、変更が期待どおりに動作するかどうかを、より確実に確認できます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] を使うと、AI agent が外部ツールやサービスと通信できます。MCP によって、AI agent は最新の情報にアクセスし、ユーザーに代わって操作を実行できます。

これらのツールやリソースには MCP server を介してアクセスします。各 MCP server は、AI agent が利用できる tool と resource のセットを表します。

よく使われている MCP server には、次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスします。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を提供します。

ほかにも多くの MCP server が利用できます。GitHub は、エコシステム内での発見や貢献を促進するために [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server は、プロジェクト内のほかの依存関係と同じように扱ってください。使用する前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、追加して Copilot がユーザーと同じように Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI ですでに Playwright MCP を設定している場合は、このセットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力して <kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押して server type が **STDIO** であることを確認し、<kbd>Tab</kbd> を押します。
5. **Command** の入力欄に次の内容を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP の画面を閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

先ほどは機能が期待どおりに動作することを手動で確認しました。次は Copilot が利用できる Playwright MCP server を使って、同じ確認を行います。

1. 次の prompt を使って、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常は MCP server を明示的に指定しなくても、Copilot が自分で選択します。ただし、使用する tool が分かっている場合は prompt で指定すると、結果が安定し、token の消費も減らせます。

2. Copilot がブラウザーで機能を確認するための操作を表示する様子を見ます。
3. 報告を読み、すべてが期待どおりに動作することを確認します。

Copilot がアプリを起動して Playwright で操作し、最後にサーバーを停止して結果を報告します。

## まとめと次のステップ

おめでとうございます。Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を確認できました。このレッスンでは、次のことを行いました。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を学んだ。
- Playwright MCP server がまだ利用できない場合に追加した。
- エージェントにブラウザーを操作させ、フィルタリング機能を試した。

次は、skill とブラウザー tool をまとめて専門的な役割として使う、[QA カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
