---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan で方針を合意し、Autopilot で issue からフィルタリングを構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まず、小さな機能をプロジェクトに追加しました。より大きな変更には、より確かなプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って動作し、必要なものを正しい方法で構築できるようにします。ここから数回のレッスンでは、一般的なエージェント主導の開発プロセスに沿って作業します。issue を使って新機能を作り、コードが有効で機能が期待どおりに動作することを確かめ、最後にプロジェクトへマージします。

> [!NOTE]
> 機能の作業を続ける間は、同じ会話とブランチを使います。通常は作業対象ごとに異なるブランチや PR を用意しますが、ここでは中核となる概念に集中するため手順を簡略化します。

このレッスンでは、次のことを行います。

- GitHub issue から Copilot の会話を開始する。
- Plan モードで要件を決める。
- Autopilot モードで新機能を実装する。
- コードをレビューする。
- 転送したブラウザーで機能を手動で検証する。

この後のレッスンでは、リポジトリ instruction を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証を追加して QA エージェントを作成し、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、訪問者がゲームをカテゴリや発行元で絞り込めるようにする必要があります。バックログの issue には機能が記載されていますが、カテゴリを組み合わせる方法など、実装前に合意すべき詳細もあります。Plan モードで決定し、範囲を明確に定めてから Autopilot に実装を任せます。

## 背景

生成 AI を開発に取り入れても、ソフトウェア設計と開発運用の基本は変わりません。一般的な開発フローは次のようになります。

1. 必要な作業を説明する issue を作成する。
2. 実装計画を立てる。
3. コードを作成してレビューする。
4. test を実行して検証する。
5. 新しい機能を手動で検証する。
6. pull request (PR) を作成する。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージする。

> [!NOTE]
> チームや組織によって具体的な手順は異なりますが、ほとんどの場合は上記の流れを調整したものです。

この標準的な方法に従うと、AI が生成したコードが要件を満たし、手作業で書いたコードと同じレビュー プロセスを通ることを確認できます。

## 会話モード

**会話モード**は、エージェントにどれくらいの自律性を与えるかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すと、モードを切り替えられます。

- **Interactive**: エージェントと一緒に作業します。エージェントは変更を提案し、次に進む前に入力を待ちます。
- **Plan**: エージェントがまず計画を作成します。プロジェクト ファイルの編集はできません。
- **Autopilot**: エージェントが自律的にコードを書き、test を実行し、タスクが完了するまで反復します。

まず Plan モードで計画を確認し、次に Autopilot で実装します。

## issue から開始する

フィルタリングの作業を始める前に、Codespace とリポジトリを準備します。

1. Codespace に戻ります。停止中の場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue を prompt に追加し、**Session** タブに戻ります。

prompt の先頭に `#7`（または同様の番号）が追加されます。`#` を使うと、GitHub 上の issue や pull request (PR) をコンテキストに追加できます。

## フィルタリング機能を計画する

計画を立てると、機能の実装やタスクの実行を Copilot に任せる前に、進め方を決められます。複雑な作業では、時間をかけて計画することをお勧めします。Copilot はプロジェクトを調べ、最適な方法を検討します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。prompt の下にあるモード表示が **Plan** であることを確認します。
2. 前の手順で追加した issue の後に、次の prompt を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査して計画を作成します。

3. どのようにフィルタリングするかについて質問された場合は、希望に応じて回答します。決まった正解はありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して全体を表示します。
5. 計画を読みます。
6. 決めた内容と合わない箇所があれば、Copilot に計画の修正を依頼します。

## Autopilot を承認する

計画の確認が完了したら、Autopilot を使って実装します。Autopilot を使うと、Copilot は問題が解決したと判断するまで作業を繰り返します。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みバージョンに表示される同様の項目を選択します。
2. prompt の下にあるモード表示が **Autopilot** であることを確認します。
3. Copilot が計画に沿ってコードを生成し、test を実行する様子を確認します。

> [!NOTE]
> 承認すると、すぐに実装が始まる場合があります。先に計画をレビューしてください。依存関係が見つからない、またはポートが競合していると報告された場合は、check が完了したと判断する前にセットアップの問題を解決してください。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同じようにマージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルタリングの実装と test を確認します。
3. issue と計画時に決めた内容に照らし合わせます。
4. レビューが終わったら <kbd>Esc</kbd> を押して diff 表示を閉じます。
5. プロジェクトの check 結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新しい機能を試す

コードを確認しただけでなく、実際に動くことも確かめます。前のレッスンと同じようにアプリを起動し、Codespaces で転送したポートを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら、**Open in Browser** を選択します。
3. 計画で決めたとおりに、カテゴリ、発行元、およびその組み合わせで絞り込めることを試します。
4. リセットと結果が空の場合の動作が、issue と合意した内容に一致することを確認します。
5. Codespace に戻り、起動した開発サーバーを停止するよう Copilot に依頼します。

## まとめと次のステップ

会話モードを切り替えながら、機能を構築してレビューしました。このレッスンでは、次のことを行いました。

- GitHub issue から Copilot の会話を開始した。
- Plan モードで要件を決めた。
- Autopilot モードで機能を実装した。
- コードをレビューした。
- 転送したブラウザーで機能を手動で検証した。

次は、[カスタム instruction を使って][next-lesson]、コードが文書化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
