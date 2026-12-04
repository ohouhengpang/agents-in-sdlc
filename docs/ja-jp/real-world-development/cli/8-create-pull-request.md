---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instruction、skill 更新、QA プロファイル、test をまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、test がすべて同じブランチに保存されています。これらを一緒にレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にマージの作業を任せます。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリングと品質確認の一連の作業を同じ会話とブランチで進めました。すべての変更をこの PR にまとめます。

このレッスンでは、次のことを行います。

- Agent Merge と、PR のマージまでの作業を自動化する方法を学ぶ。
- 機能全体の変更と検証の根拠を確認する。
- フィルタリングの PR を作成する。
- レビューの後に Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルタリング機能を進める間に、Copilot を使って計画、実装、検証を行いました。Tailspin Toys は、開発者がマージを許可するタイミングを管理しながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、pull request をマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている項目（失敗した継続的インテグレーション (CI) check の修正、レビュー コメントへの対応、必要に応じた rebase など）に取り組みます。リポジトリで許可されていれば、GitHub の auto-merge も有効にします。

これまでは自分で **Merge pull request** を選択しました。Agent Merge にその作業を任せることもできますが、有効にする前に成果物をレビューして、マージしてよい状態か判断してください。

## Agent Merge を使って PR を管理する

すべてのコードを作成したので、まとめてレビューし、PR を作成して、残りの流れを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントのダイアログを開きます。
3. 一覧から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使って新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot は PR の継続的インテグレーションを監視します。すべて成功したら、マージを実行します。
7. Copilot が「PR #14 was squash-merged successfully.」のようなメッセージを表示したことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、merge queue、リポジトリ設定、権限の不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されていればレビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コードの生成、test と機能の検証、pull request の処理など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、PR のマージまでの作業を自動化する方法を学んだ。
- 機能全体の変更と検証の根拠を確認した。
- フィルタリングの PR を作成した。
- レビューの後に Agent Merge を有効にし、PR がマージされたことを確認した。

次は、[Copilot CLI の便利なスラッシュ コマンド][next-lesson]を確認し、コンテキスト、モデル、共有、cloud agent への任意の委任について学びます。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
