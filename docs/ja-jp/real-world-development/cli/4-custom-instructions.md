---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリ instruction を確認し、ドキュメント標準を追加して、フィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定のやり方で進める必要があるタスクでは、Copilot がそのガイダンスを参照できるようにします。[instruction file][instruction-files] には、必要なコードだけでなく、どのように構成すべきかも記載できます。フィルタリング機能を実装したので、Copilot が利用した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- repository instruction とパス単位の instruction file がエージェントにどのように適用されるかを確認する。
- コーディング標準に従うよう instruction file を更新する。
- instruction file がコードに及ぼす影響を確認する。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- コメントにはコードの内容を繰り返さず、目的や分かりにくい決定の理由を説明する。
- `db/` と `src/lib/` の export 関数には、引数に注入可能な `db` がある場合はそれも含めて、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付ける。
- 再利用可能な Astro component には `Props` の契約を文書化し、関連コードが変更されたらコメントも最新に保つ。
- 既存の format と lint のガイダンスを維持する。

instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に伝えます。

## Instruction file

custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させられます。好みのコーディング規約、ライブラリ、含めたいコメントの種類などを指定でき、より関連性の高い提案やコード スニペットを得られます。instruction はリポジトリ全体にも、特定のファイル種別向けにも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られます。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定の言語、ファイル種別、タスク向けのガイドラインに使います。

> [!NOTE]
> ほかの instruction 形式や対応状況は、環境によって異なります。形式に依存する前に、[カスタム instruction のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

スターター プロジェクトには、すでに instruction file がいくつか含まれています。コードに変更を加える前に、現在の指示とその影響を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、test などに関する instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instruction を適用するファイルを指定する glob パターンです。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction file やプロジェクト ファイルへのリンクを確認します。

## チームのガイダンスに合わせて instruction file を更新する

すでにある instruction file はよい出発点ですが、追加したい規則があります。新しく生成する TypeScript に TSDoc comment が含まれるよう、`copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 次の Markdown をセクションの最後に追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は、会話を開始するときにリポジトリ instruction を読み込みます。instruction を保存した後、フィルタリングの会話を終了して再開すると、機能のコンテキストを保ったまま新しいガイダンスを読み込めます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチをチェックアウトした状態から、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   確認が求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript file を確認します。追加された TSDoc comment がコードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、新しい標準を機能に適用しました。このレッスンでは次のことを行いました。

- repository instruction とパス単位の instruction file がエージェントにどのように適用されるかを確認した。
- コーディング標準に従うよう instruction file を更新した。
- instruction file がコードに及ぼす影響を確認した。

次は、[quality-checks skill をカスタマイズして実行し][next-lesson]、lint と test が一貫して実行されるようにします。

## リソース

- [Copilot CLI 用のカスタム instruction を追加する][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
