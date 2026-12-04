---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキストの管理、モデルの選択、セッション共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

多くの CLI tool と同様に、GitHub Copilot CLI には便利なスラッシュ コマンドが用意されています。これらのコマンドを使うと、Copilot の詳細な機能、内部情報、追加の設定を利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、さらに便利なコマンドを確認しましょう。

このレッスンでは、次のことを行います。

- `/context` と `/compact` で、Copilot が会話のコンテキストを管理する方法を確認する。
- `/model` で利用可能なモデルを確認する。
- `/share` でセッションを export または共有する方法を学ぶ。
- 並行作業、worktree、cloud agent への委任に使う任意のコマンドを確認する。

## シナリオ

CLI の中核的なワークフローを終えたので、追加の機能であるコンテキストの管理、モデルの切り替え、セッションの共有、[Copilot cloud agent][about-cloud-agent] への委任を確認します。

## Copilot CLI のコンテキストを確認する

大きなタスクや複雑なタスクに取り組むと、モデルの context window の上限に近づくことがあります。Copilot CLI は必要に応じて会話を自動的に compact します。また、スラッシュ コマンドを使ってコンテキストを確認したり、自分で compact したりできます。

1. Codespace に戻り、Copilot CLI が起動していない場合はリポジトリのルートから起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在の token 使用量、システム instruction、tool、メッセージ、空き領域に分割されたコンテキストを確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> context window がいっぱいに近づくと、Copilot CLI は自動的にコンテキストを compact します。`/compact` を使うと、そのタイミングを自分で選べます。無関係なタスクに切り替えるときは、`/clear` または `/new` を使って新しい会話を始めてください。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示して選択できます。

1. 次のコマンドを入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用量に関する情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、得られた知見を共有すると、AI tool の活用方法を改善できます。`/share` を使うと、セッションを Markdown または HTML ファイルに export したり、共有可能なリンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みバージョンに表示される `/share` のオプションを確認します。
2. セッションを共有する場合は、たとえばローカルの Markdown file に export する `/share file` など、目的に合った方法を選択します。
3. export した内容を誰かに送ったり公開したりする前に確認します。セッションの export には prompt、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## オプション: 作業を拡張したり、委任したりする

ワークショップの中核部分は完了しました。Copilot CLI には、大きなタスクに役立つコマンドもあります。

- `/fleet` は、独立したサブタスクを subagent に割り当て、並行して実行できます。
- `/worktree` は、別のタスク用に分離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信できます。cloud agent は非同期に作業し、pull request を作成する場合があります。

これらのコマンドは追加の worktree やリモート作業を発生させることがあるため、任意の演習です。試す場合は、範囲の明確な新しいタスクから始め、通常のワークフローに沿って結果をレビューしてください。非同期エージェントの作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュ コマンドを使うと、設定を調整したり、セッションを共有したり、内部で起きていることを確認したりできます。このレッスンでは次のことを行いました。

- `/context` と `/compact` で、Copilot が会話のコンテキストを管理する方法を確認した。
- `/model` で利用可能なモデルを確認した。
- `/share` でセッションを export または共有する方法を学んだ。
- 並行作業、worktree、cloud agent への委任に使う任意のコマンドを確認した。

ほかにも多くのスラッシュ コマンドや機能があります。最後に[学んだことを振り返り][next-lesson]、Copilot CLI の学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
