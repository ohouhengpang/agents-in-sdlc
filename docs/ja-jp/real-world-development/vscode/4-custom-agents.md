---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや領域に合わせて、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown file でエージェントを定義すると、特定の作業を効果的に進めるための重点的な instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に与えられます。チームの専門知識を再利用可能なエージェントとして定義することもできます。たとえば、[WCAG][wcag] への準拠を確認するアクセシビリティ エージェント、安全なコーディングのプラクティスに従うセキュリティ エージェント、一貫した test pattern を保つテスト エージェントなどです。

カスタム エージェントは、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には少なくとも `name` と `description` を含む YAML frontmatter があり、その後にエージェントの振る舞い、専門性、instruction を定義する Markdown prompt が続きます。

### カスタム エージェントと agent skill の違い

カスタム エージェントと[agent skill][agent-skills-concept]には、概念的に重なる部分があります。どちらも主に Markdown file で定義され、AI に作業の進め方を伝えます。分かりやすい区別は、**カスタム エージェントは作業者、skill は tool** ということです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業を進める際に skill（場合によっては他のエージェントも）を調整するよう設計されています。このラボのアクセシビリティ用カスタム エージェントは、アクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その際、pull request workflow 用や test の実行・管理用の skill を使うこともできます。

> [!NOTE]
> カスタム エージェントを作成する唯一の「正しい」方法はありません。AI を使う場合と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
## シナリオ

Tailspin Toys は、自社のクラウドファンディング プラットフォームを、視覚能力や好みにかかわらず、すべてのユーザーが使えるようにしたいと考えています。最近のユーザー フィードバックでは、現在のダーク テーマはテキストと背景色のコントラストが不十分で、読みにくい場合があると指摘されました。このアクセシビリティ上の課題に対応するため、デザイン チームは、ユーザーがオン / オフを切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装します。機能を生成するためにカスタム エージェントを使いましょう。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタム エージェントを確認する。
- Copilot Chat でアクセシビリティ エージェントを使い、ハイ コントラスト モードを実装する。

## アクセシビリティ用カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントはすでに用意されています。Copilot をどのように導くのか理解するために、内容を確認しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティの作業用に `main` から新しいブランチを作成します（Exercise 3 のフィルタリング PR とは分けて作業します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成する際の中核的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴や間違い。
## Copilot Chat でカスタム エージェントを使う

VS Code の Copilot Chat ビュー下部にある agent picker には、`.github/agents` に定義されたすべてのカスタム エージェントが表示されます。カスタム エージェントを選択すると、その instruction と tool の範囲で会話できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

1. agent picker で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部にある agent picker を選択します（既定では **default** が選択されています）。
3. 一覧から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ エージェントに送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調べ、変更を提案して、プロジェクト file を編集します。編集は file path と差分とともにチャット内に表示されます。
6. エージェントが変更した file が増えると、**Files changed** の表示も更新されます。

> [!NOTE]
> 処理には数分かかる場合があります。Copilot は実際のリポジトリを変更しながら、Astro component、CSS、関連 test などの既存 file を編集します。

次の演習では、作業中のセッションをレビューし、追加の指示を出します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門的な AI アシスタントである [GitHub Copilot のカスタム エージェント][custom-agents]を確認しました。カスタム エージェントを使うと、チームの専門知識や標準を再利用可能な形にまとめ、Copilot を効果的に導けます。

次のことを確認しました。

- カスタム エージェントの定義方法。
- Copilot Chat の agent mode でカスタム エージェントを使う方法。

次は[エージェントの作業を監視して方向を調整します][next-lesson]。作業中の変更をレビューし、同じセッションにライト モードの切り替えを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
