---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot といくつかのタスクに取り組みました。Copilot にコードのドキュメントを追加させ、デザイン チームが反復できる関連ゲーム機能を作らせ、ハイ コントラストとライト モードを含むアクセシビリティ機能を実装させました。コードの変更内容を確認し、必要であれば Copilot にフィードバックを送って改善しましょう。

### シナリオ

これまでに何度も説明したとおり、生成 AI を利用してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。チーム全体にレビューを依頼する前に、GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能の変更を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は監視されずに非同期でタスクを実行するため、安全性を維持するためのセキュリティ制約があります。

- Copilot はリポジトリへの読み取りアクセスだけを持ち、書き込みできるのは作業に使用するブランチ**のみ**です。
- cloud agent は GitHub Actions 内で動作し、作業用の独立した一時環境を作成します。
- GitHub Actions workflow の実行には、人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP server も対象です。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した pull request (PR)、つまりコードにドキュメントを追加した変更を確認します。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR を開くと、GitHub Copilot が firewall によってブロックされたという警告が表示されることがあります。Copilot は MCP server などの外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent の firewall を設定または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。Copilot が作業を終えるまで待ってください。数分かかることがあります。休憩を取るか、これまでに学んだことを振り返りましょう。

4. 準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc doc comment やその他のドキュメントが追加されたコードを確認します。実際の変更内容は状況によって異なります。

   Exercise 2 で確認したカスタム instruction file の影響として、TSDoc doc comment、TypeScript の規約、ファイル コメント ヘッダーが反映されていることを確認します。

6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. 一部の workflow が承認待ちになっていることを示す表示を探します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. pull request の checks セクションに workflow がキューされたことを確認します。問題がなければ、単一の Astro アプリのプロジェクト check が成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot と pull request で行うやり取りは、一方通行ではありません。チームの他のメンバーと同じように、PR のコメントやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、修正するためのセッションを開始します。結果は一意に決まらないため、必ず期待どおりになる prompt を指定することはできません。たとえば、次のような変更を依頼できます。

- 各コード file の先頭に、file の役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. **@copilot** をユーザーと同じようにメンションし、生成されたドキュメントを変更するようコメントを追加します。上記の例から選ぶか、コードベースのドキュメントについて別の変更を依頼します。
2. **View Session** を選択して、Copilot が作業する様子を確認します。Copilot が変更用の新しいセッションを始めることに注目してください。
3. **Back to pull request** を選択すると、pull request に戻ります。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、pull request に新しい commit が表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで反復を続けてください。準備ができたら、draft PR をレビュー可能な状態にして `main` ブランチにマージします。

![PR をレビュー可能な状態にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次は、ゲーム詳細ページに関連ゲームを表示する issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. 一部の workflow が承認待ちになっていることを示す表示を探します。
7. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションで workflow が実行され、単一の Astro アプリの project check が成功したことを確認します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動し、ターミナルで次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前回と同じように、Copilot cloud agent に追加の変更を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc doc comment を追加したりできます（この issue を割り当てた時点では、カスタム instruction の更新前だったことを思い出してください）。**Conversation** タブでコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントを使って実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から追加を依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。Copilot が作業を終えるまで待ってください。数分かかる場合があります。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点に注意します。
   - モードを切り替える UI component
   - ユーザー設定を維持するための local storage の使用
   - ハイ コントラストとライト モード向けの CSS またはスタイルの変更
   - アクセシビリティ属性（ARIA label、キーボード操作など）
   - モード切り替えを管理する JavaScript / TypeScript のコード

6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. 一部の workflow が承認待ちになっていることを示す表示を探します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow が実行され、単一の Astro アプリの project check が成功したことを確認します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルで次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

その後、アプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードの切り替えをテストします。ページを再読み込みしても設定が維持されることを確認してください。

アクセシビリティ用カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot の機能実装を支援したことを確認できました。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

バックログの実作業をエージェントに任せ、自分は他の作業に移ると、cloud agent の利点を活かせます。この習慣を身につけるために、リポジトリに issue をいくつか追加して Copilot に割り当ててみましょう。たとえば、次のような案があります。

- ゲーム詳細ページに支援者向けの関心フォームを作る。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンでは、次のことを行いました。

- このリポジトリに用意されたカスタム instruction file を確認し、後から cloud agent の出力に反映されることを確かめた。
- Copilot cloud agent に issue を割り当て、非同期で環境をセットアップして計画し、実行する様子を確認した。
- アクセシビリティ用カスタム エージェントを作成して使い、ハイ コントラストとライト モードの切り替えを追加した。
- Copilot agents ページを mission control として使い、アクセシビリティ セッションを監視して方向を調整した。
- Copilot の pull request をレビューして反復し、`@copilot` に変更を依頼して workflow を承認した。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。他のハーネスで今回の内容をさらに広げられます。

- 🖥️ **[VS Code ハーネス][vscode-harness]** — IDE で Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス][cli-harness]** — ターミナルから Plan と Autopilot モード、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge を使って、レビュー済みの変更を 2 つリリースします。オプションの `/delegate` を使えば、cloud agent にも引き継げます。

自分のリポジトリで、次の案を試してみましょう。

- リファクタリングや test coverage の issue を cloud agent に割り当てる。
- 別の分野向けのカスタム エージェントを作る。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
