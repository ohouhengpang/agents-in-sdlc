---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定のやり方で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、その情報にアクセスできるようにしておく必要があります。[instruction file][instruction-files] を使うと、Copilot に「何を」してほしいかだけでなく、「どのように」進めてほしいかも伝えられます。

この演習では、次のことを行います。

- repository custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認する。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では prompt の変更前 / 変更後を比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのは困難です。cloud agent がこの instruction file を使った結果は、後半の演習で作成された pull request をレビューするときに確認します。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- ドキュメントは TSDoc の doc comment としてコード内に追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に伝えます。

### Custom instruction

custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させられます。これにより、より関連性の高い提案やコード スニペットを得られます。好みのコーディング規約、ライブラリ、含めたいコメントの種類などを指定できます。instruction はリポジトリ全体にも、特定のファイル種別向けのタスク レベルにも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。このファイルには、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルの情報を記載します。たとえば、技術スタック、開発中のものの概要、ベスト プラクティス、全体に適用するガイダンスなどです。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語別ガイドラインや、UI component の作成、unit test の追加など、タスク別のガイダンスを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準に基づく instruction file][custom-instructions-support] もサポートしています。

### instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく話すのは、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれる例は、一般的なアプローチを示しています。

- `copilot-instructions.md` には、何を開発しているか、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルは、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関する具体的な指示に使います。
- 自然な言葉で、明確なガイダンスを書きます。コードのよい例と、避けるべき例を示します。

instruction file の作成にも AI の使い方にも、唯一の正解はありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、充実した instruction file のセットを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction file を作成してもらうこともできます。各環境での操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。必要な場合は、利用中の環境向けのレッスンで説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## このプロジェクトのカスタム instruction file を確認する

このリポジトリに用意されている instruction file を読んでみましょう。中核となる `copilot-instructions.md` と、各種タスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらの内容は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、test などに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instruction を適用するファイルを決める glob（リポジトリのルートからの相対パス）です。この場合、`**/*.test.ts` などに一致する TypeScript の test file が対象です。
5. このプロジェクトの unit test 作成に特化した instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction を小さく再利用しやすいファイルに分け、コード生成時に参考にできる例を示せます。ここに記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーの規則を追加します。
## リポジトリ全体に適用する標準を追加する

次に行う編集は、この演習で唯一の編集です。コード内に TSDoc の doc comment とファイル コメント ヘッダーを追加するよう、プロジェクト全体の規則を設定します。後の演習で割り当てる issue に取り組むとき、cloud agent がこの規則を使います。

編集する前に、作業用のブランチを作成します（cloud agent は issue の対象ブランチにある instruction を読み取りますが、ここでは変更をきちんと commit します）。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝えるためのファイルです。コード提案の質を高めるために、リポジトリのコーディング標準を文書化しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントの規則はありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリ レベル（`.github/copilot-instructions.md`）に置いて全体に適用することも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` として作成することもできます。今回追加した doc comment の規則のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。
## instruction の更新を commit、push、マージする

Copilot cloud agent は、issue の対象ブランチからブランチを作成します。次の演習で Copilot に issue を割り当てると、`main` から分岐します。そのため、cloud agent が instruction を読み取れるよう、変更を `main` にマージする必要があります。

1. stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けた pull request を作成し、マージします。次の演習で issue を割り当てるとき、cloud agent はこの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` への直接作業も可能です。その場合はブランチの作成と push を省略し、`main` に直接 commit できます。ここでは実際のプロジェクトでの手順を想定しています。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用される標準を追加しました。残りのハーネスで cloud agent が作成する pull request に、その標準が反映されます。

次に、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instruction をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
