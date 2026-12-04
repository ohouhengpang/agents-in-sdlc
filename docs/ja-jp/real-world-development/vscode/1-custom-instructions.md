---
title: "演習 1 - カスタム instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定のやり方で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、その情報にアクセスできるようにします。Copilot にコンテキストを伝える方法はいくつかあります。その中でも重要なのが、コード生成に関するガイダンスを提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- repository custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認する。
- *現在の* instruction を使って、フィルタリングに必要な最初のデータ部分（publishers helper）を作成する。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する。
- 同じ prompt をもう一度実行し、生成されたコードが新しい標準に従う様子を確認する。
- instruction の更新と filtering の一部を `main` に commit し、次の演習で更新したガイダンスを使えるようにする。

> [!CAUTION]
> 生成されたコードが設定した標準から外れる場合があります。Copilot は確率的に動作します。この演習の目的は、instruction を更新した後に振る舞いが変化する傾向を確認することであり、出力を 1 文字ずつ一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データ レイヤーには必ず unit test を用意する。
- UI はダーク モードで、モダンな印象にする。
- ドキュメントを TSDoc の doc comment としてコード内に追加する。
- 各 file の先頭に、file の役割を説明するコメント ブロックを追加する。

instruction file を使ってこれらのプラクティスを伝え、Copilot が要件に沿ってタスクを実行できるようにします。

### Custom instruction

custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させられます。コーディング規約、ライブラリ、含めたいコメントの種類などを指定することで、より関連性の高い提案やコード スニペットを得られます。instruction はリポジトリ全体にも、特定の file 種別にも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。この file には、技術スタック、作成中のものの概要、ベスト プラクティス、その他の全体的なガイダンスなど、ほとんどの chat リクエストに関連するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` file は、特定の言語、file 種別、タスク向けの instruction を提供します。TypeScript や Astro などの言語別ガイドラインや、UI component の作成、unit test の追加など、タスク別のガイダンスを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と、`applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準に基づく instruction file][custom-instructions-support] もサポートしています。

### instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく話すのは、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれる例は、一般的な方法を示しています。

- `copilot-instructions.md` には、開発中のものの説明、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載する。
- `*.instructions.md` file は、unit test、Astro component、データ レイヤーなどの file 種別や、特定のタスク向けの指示に使う。
- 自然な言葉で、明確なガイダンスを書く。コードのよい例と、避けるべき例を示す。

instruction file の作成にも AI の使い方にも、唯一の正解はありません。試しながら、プロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、充実した instruction file のセットを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの file があります。
>
> Copilot に instruction file を作成してもらうこともできます。各環境での操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。必要な場合は、利用中の環境向けのレッスンで説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## このプロジェクトのカスタム instruction file を確認する

このリポジトリに用意された instruction file を確認します。中核となる `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` file があります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. project の簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro file、Drizzle データ レイヤー、test などに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instruction を適用する file を指定する glob パターンです。たとえば、`**/*.test.ts` に一致する任意の TypeScript test file が対象です。
5. このプロジェクトで unit test を作成するための instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの他の instruction file や、プロジェクト内の既存 file へのリンクを確認します。大きな instruction を小さく再利用しやすい file に分け、コード生成時に参考になる例を Copilot に示せます。ここに記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment と file コメント ヘッダーの規則を追加します。
## 変更用ブランチを作成する

作業用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. Codespace 内で新しいターミナルを開くには、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

まず現在の instruction file を使って prompt を送り、その後 file を更新して同じ prompt を再送信します。こうすることで、カスタム instruction の影響を確認できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

1. 前の演習で開いた editor tab をすべて閉じ、Copilot が必要なコンテキストだけを読み込めるようにします。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に示します。
3. Chat ビューの agent picker で **Agent** を選択し、Copilot が file を編集できるようにします。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認してコードを更新します。helper file と test file など、複数の file が変更されることがあります。
6. 提案された helper が型付き関数であり、最初の引数に `db` client を受け取り、型付きの publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc の doc comment と file レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、instruction がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction を更新した後、より一貫して規則に従うことが重要です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を与える file です。コード提案の質を高めるため、リポジトリのコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準は記載されていますが、コード内ドキュメントに関する規則はないため、先ほど生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に次の Markdown 行を追加し、file コメント ヘッダーと TSDoc doc comment を Copilot に追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス向けのリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、file 種別、タスク向けの `*.instructions.md` にも作成できます。ここで追加した doc comment の規則のような、プロジェクト全体の標準を置くには、リポジトリ レベルの file が適しています。
## prompt を再実行して変化を確認する

instruction に doc comment の規則を追加したので、先ほど生成した publishers file を更新するよう Copilot CLI に依頼します。同じ標準が再生成を導きます。

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot に対象 file を伝えます。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、次のような TSDoc doc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

6. 更新した file はそのまま残します。次の演習では、これを最初のデータ部分として使います。

## instruction と変更を commit してブランチを push する

1. ターミナルで変更された file を確認します。

   ```bash
   git status
   ```

2. instruction の更新と helper を stage します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に test などの補助的な変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したら、バックログのドキュメント標準に関する issue と関連付けた pull request を作成します。手動で行う代わりに、すでにプロジェクトに接続されている GitHub tool を使って Copilot に依頼できます。Copilot に issue を探させ、issue を閉じる PR を作成し、マージを依頼します。

> [!NOTE]
> この演習では、Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは GitHub tool がすでに設定されているため、追加のセットアップは不要です。Copilot が初めて tool を使用するときに、VS Code で GitHub へのサインインが求められることがあります。画面の案内に従ってください。後の演習では、この接続の仕組みである Model Context Protocol について説明します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新と新しい publishers helper の土台の両方を説明し、現在のブランチから PR を作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成するために操作の許可を求めたら、内容を確認して適切に **Allow** を選択します。
5. PR が作成されたら、次の prompt でマージを依頼し、ローカル ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub の操作や shell command の許可を求められたら、内容を確認して適切に **Allow** を選択します。

GitHub Copilot の助けを借りて、pull request を作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の instruction を使ってコード生成用の prompt を送り、その結果を確認した。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加した。
- 同じ prompt を再実行し、提案されたコードが新しい標準に従う様子を確認した。
- instruction の更新と helper の土台を `main` に commit し、次の演習で作業を続けられるようにした。

次は [agent mode][next-lesson] で instruction を使い、新しい機能をコードベース全体に追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの個人用カスタム instruction][personal-instructions]
- [Copilot 向けのカスタム instruction をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
