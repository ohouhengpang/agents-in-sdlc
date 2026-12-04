---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習では、ユーザー体験の改善や機能の追加を目的とする 3 つのタスクを Copilot cloud agent に割り当てました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェント ページ][agents-page]があります。この mission control では、open pull request (PR) があるすべてのエージェント タスクを確認できます。エージェントの作業を調べたり、実行中のセッションに方向を示したりできます。

このレッスンでは、次のことを行います。

- エージェント ページを確認し、cloud agent のタスクを監視する。
- 実行中のセッションに指示を追加し、機能を増やすよう依頼する。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているところなので、ライト モードも含めるのが合理的です。エージェントの作業を導き、ハイ コントラスト モードとライト モードの両方を追加します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン領域と左側の領域に表示されるタスクの一覧を確認します。次のようなタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した作業を確認します。次のような処理が含まれます。
   - リポジトリからコードを checkout する。
   - Copilot が作業する環境を作成する。
   - MCP server をセットアップする。
   - 割り当てたタスクを完了するための各種処理を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実行方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認してください。PR と変更された file を確認して、作業を監視できます。

## cloud agent の作業を誘導する

実行中のタスクを確認できました。次は、ハイ コントラスト モードと一緒にライト モードも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。表示されるタイトルは Copilot が使う名前や現在の作業状況によって異なります。

    ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業を開始したことが表示されるまで数分待ちます。次のようなメッセージが表示されたら作業開始の合図です。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のエージェント ページで、実行中のセッションへの追加指示ダイアログが強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を確認し、作業に含める様子を確認します。

## Copilot に作業を続けてもらう

前回と同じように、Copilot が更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が終わると、新しい要望が計画に反映されます。

この処理にも数分かかります。待っている間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。mission control で実行中・完了済みのタスクを追跡し、作業内容をレビューして、進行中のタスクに指示を追加できます。

次のことを行いました。

- mission control とエージェント ページで cloud agent のタスクを監視した。
- 実行中のセッションに指示を追加し、機能を増やすよう依頼した。

Copilot がアクセシビリティ機能を完成させたら、次は [Copilot が作成した pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
