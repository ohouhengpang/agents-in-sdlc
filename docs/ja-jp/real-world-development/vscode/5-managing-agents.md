---
title: "演習 5 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

GitHub Copilot を agent mode で使うと、コードベースの調査、変更の提案、file の編集、コマンドの実行などを自律的に行います。VS Code の Copilot Chat では、その作業が自分のマシンでリアルタイムに実行されるため、tool の呼び出しや file の編集を逐一確認できます。差分をインラインでレビューし、個々の変更を承認または破棄できます。また、エディターを離れずに追加の prompt を送信して、作業を調整・拡張できます。

この演習では、次のことを行います。

- アクセシビリティ エージェントの作業をリアルタイムで監視する。
- 提案された file の編集をレビューし、承認する。
- セッションの途中で指示を追加し、ハイ コントラストに加えてライト モードを追加する。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用カスタム エージェントは、ハイ コントラスト モードを実装しています。作業中にデザイン チームから追加の依頼がありました。既定のテーマが暗すぎると感じるユーザー向けに、ライト モードの切り替えも追加してほしいとのことです。新しい会話を最初から始めるのではなく、既存のセッションを導いて作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調べた file、実行したコマンド、提案した編集など、作業の各段階が表示されます。file の編集は差分と **Keep** / **Undo** の操作とともにチャットに表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. エージェントの作業に合わせてチャットをスクロールし、tool の呼び出しを確認します。file の読み込みや編集、実行を求められたターミナル コマンドが表示されます。
3. エージェントが file を編集すると、差分がチャット内に表示されます。
    - 変更を承認するには **Keep** を選択します。
    - 変更を取り消し、もう一度作業させるには **Undo** を選択します。
4. チャット上部の **Files changed** を開き、セッション中にエージェントが変更した file 全体を確認することもできます。

> [!NOTE]
> tool の呼び出し（たとえばターミナル コマンドの実行）で許可が必要な場合、エージェントは一時停止して **Allow** を表示します。内容を確認し、許可してもよいコマンドだけ承認してください。

5. エージェントがハイ コントラスト モードの実装を終えるまで待ちます。最後に、変更内容をまとめたメッセージが表示されます。

## エージェントにライト モードの追加を依頼する

ハイ コントラスト モードができたら、同じ会話でライト モードの切り替えも追加します。同じチャット セッションを続けることで、エージェントは先ほどの作業で変更した component、スタイルの方針、local storage に保存する方法を把握した状態で作業できます。

1. Copilot Chat の入力欄に次の追加 prompt を送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. エージェントはすでに行った変更を調べ、ライト モードの変更を提案します。
3. 新しい編集を確認し、必要に応じて **Keep** または **Undo** を選びます。
4. エージェントの方針が希望と違う場合（たとえば toggle UI を意図しない形で再構成しようとする場合）は、チャット入力欄の横にある **Stop** ボタンで停止し、補足の prompt を送信します。

> [!TIP]
> 作業中のセッションに指示を追加する方が、新しい会話を始めるより速く進められます。追加 prompt で、変更（「CSS を簡潔にし、selector の重複ではなく CSS variable を使う」）、方向の修正（「3 つ目の toggle は追加せず、既存の設定パネルにライト モードを組み込む」）、対象の拡張（「両方の toggle にキーボード ショートカットも追加する」）を依頼できます。

## 変更された file をレビューする

作業を commit する前に、エージェントが変更した内容を確認します。

1. VS Code で **Source Control** ビューを開きます。
2. エージェントが変更した file の一覧をレビューします。Astro component、スタイル、関連 test などが更新されています。
3. 変更された file をいくつか開き、差分を確認します。カスタム エージェントが推奨するアクセシビリティの手法（ARIA 属性、キーボード操作、セマンティック HTML、local storage への保存）が反映されていることを確認します。
4. 問題がなければ **Source Control** パネルから変更を stage して commit します。変更は[次のレッスン][next-lesson]で公開します。

## まとめと次のステップ

Copilot Chat の agent mode を使い、作業中のセッションを監視して方向を調整しました。各 file の編集を確認し、承認または破棄し、コンテキストを保ったまま追加の prompt で作業を広げました。

このレッスンでは、次のことを確認しました。

- エージェントの作業をリアルタイムで監視する。
- 個々の編集を承認または破棄する。
- 追加 prompt でセッションの途中から方向を調整する。

[次のレッスン][next-lesson]では、アクセシビリティの変更を pull request として公開し、このラボでローカルのカスタム エージェントが作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [agent mode を使う][agent-mode]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
