---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの単純な変更でも、通常は複数の file を更新し、test を実行するなどの作業が必要です。開発者は必要な file を探して変更し、test を実行して問題を調査し、更新し忘れた file を見つけて再び変更します。この作業は何度も繰り返されます。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内で、より自律的に作業できるように設計されています。開発者と同じように既存のプロジェクト構造を調べ、必要な変更を行い、test などの task を実行して、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加してみましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。agent mode は IDE 内で作業し、素早くフィードバックを得て対話できるようにします。cloud agent はチームの一員のように非同期で作業し、issue と pull request を介して連携します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連 file を特定し、複数 file にわたる変更を行う方法。
- GitHub Copilot Agent Mode を使って UI とデータ レイヤーの両方に新機能を実装する方法。
- Copilot Agent Mode が生成した変更と test をレビューし、コードベースにマージする前に確認する方法。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリや発行元で絞り込めるようにします。前の演習では publishers helper を追加しました。今回は Copilot Agent Mode を使い、残りのデータ レイヤー、UI、test の作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、詳細を表示できます。このサイトは単一の Astro アプリで、build 時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。独立した backend API や client-side UI framework はありません。再利用可能な data-access helper は `src/lib/` に置き、操作性は標準の DOM API を使う小規模で範囲の限定された Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` task を使うと、単一の Astro dev server を簡単に起動できます。GitHub Codespace で次の手順を実行してください。

1. Codespace に戻ります。前の演習の後であれば、`main` ブランチにいるはずです。
2. Codespace 内で新しいターミナルを開くには、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server が起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くように求めるダイアログが表示された場合は、**x** を選択して閉じてください。

5. ターミナルに表示された Astro server のアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Codespace で Web server を公開する非公開 tunnel です。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: タイトル、画像、説明とともにボードゲームを一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなど、詳しい情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

最初の Web サイトは動作しますが、新しい機能を追加したいと考えています。まずバックログを確認します。テンプレートからプロジェクトを作成すると、issue のバックログも自動的に作られます。GitHub Copilot に内容を表示してもらいましょう。

1. Chat ビューの agent picker で **Agent** を選択します。Agent は自律的に計画を立て、複数 file の変更、ターミナル コマンドの実行、tool の呼び出しを行います。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順に含めています。結果をそろえて学習しやすくするためですが、LLM は確率的に動作するため、説明と異なる提案が表示されることがあります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot は異なる MCP command を使う場合がありますが、タスク自体は完了できます。

3. 次の prompt を Copilot に送り、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示する command を実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーにとって有用な順に issue を優先順位付けしたことを確認してください。

## instruction file を確認する

コード生成をエージェントに依頼する前に、Copilot にコンテキストを与える instruction file を確認します。ここでは、Web サイトに機能を追加する方法を説明する [user interface (UI)][ui-instructions] file を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の進め方に関するガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - component の設計、test のしやすさ、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle などの file 種別ごとの instruction へのリンク。

> [!TIP]
> instruction file から、他の instruction file やプロジェクト内の file を参照できます。パスは instruction file からの相対パスです。これにより、ガイダンスを再利用し、大きな instruction を小さな単位に分け、Copilot が参考にできる例やテンプレートを示せます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作を確認する test を追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

さらに、コードベースにマージする前に test を実行し、すべて成功することを確認する必要があります。Copilot Agent Mode にこれらの作業を任せましょう。

1. 既存の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して instruction file を追加します。

   ![UI instruction file を選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent picker で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次の prompt で Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot はプロジェクトを調べ、機能に関係する file を探します。データ レイヤー helper、UI、test を見つけて file を更新し、test を実行します。

   ![Copilot がプロジェクト file を調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、file の更新、test の実行などを行うため、数分かかる場合があります。作業中、エディターに **Keep** と **Undo** のボタンが表示されることがあります。作業が終わると、変更ごとに **Keep** または **Undo** を選べるようになります。処理中に選択する必要はありません。

7. Copilot から求められたら **Continue** を選び、test を実行します。

   ![Copilot Chat pane に test の実行確認ダイアログが表示された画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、test が失敗したりすることがあります。問題ありません。Copilot は task が完了し、エラーがないと判断するまで、コード生成と test を繰り返します。

   ![Copilot Agent Mode の Chat セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や他の AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作を確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに機能を追加しました。次のことを確認しました。

- GitHub Copilot Agent Mode が UI とデータ レイヤーに新機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調べ、関連 file を見つけて、複数 file の変更を連携させる方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更と test をレビューする方法。

次は、[Playwright MCP server で機能をテストし][next-lesson]、pull request を作成します。

### ボーナス演習 — ページ分割を実装する

ゲームの一覧が増えると、ページ分割が必要になります。この演習で学んだ内容を使い、Copilot にサイトのページ分割を実装させましょう。次の点を検討してください。

- 既存の instruction file を使うなど、ベスト プラクティスに従う。
- ページ分割の方法を決める。ユーザーがページ サイズを選べるようにするか、値を固定するかを検討する。
- 希望する実装に必要な情報を Copilot に伝える prompt を作成する。
- Copilot に変更や追加のコンテキストを伝え、反復が必要な場合があります。これは Copilot を使うときの通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
