---
title: "第 0 课 - 先决条件"
description: "创建 Tailspin Toys 的副本，并为 Copilot CLI 研讨会准备 GitHub Codespace。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开始 Copilot CLI 课程前，需要完成一些准备工作。您将创建 Tailspin Toys 存储库的个人副本，并启动一个 [codespace][codespaces]。下一课会使用其中的集成终端安装并运行 Copilot CLI。

本课将完成以下任务：

- 从模板创建 Tailspin Toys 项目的个人副本。
- 创建 Codespace 并确认项目已准备就绪。

## 设置实验存储库

您将在 Tailspin Toys 项目的个人副本中工作。现在从 [Tailspin Toys 模板存储库][tailspin-template]创建副本。新存储库包含实验所需的全部文件。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，然后选择 **Create a new repository**，创建自己的存储库副本。
3. 如果您正在参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可在您有权使用 GitHub Copilot 的组织中创建存储库。
4. 记下刚创建的存储库路径（`organization-or-user-name/repository-name`），稍后会在研讨会中用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动创建一组 GitHub 议题作为待办事项。整个研讨会都会使用这些议题，无需自行创建。

请使用工作坊模板的全新副本。它包含存储库指令、应用程序代码、测试、`quality-checks` 技能，以及本课程要使用的待办事项。如果使用的是较旧副本，请与导师确认所需文件都已包含。

## 创建 Codespace

接下来使用 Codespace 完成本研讨会。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让您直接在浏览器中编写、运行和调试代码。它是一个功能齐全的编辑器，支持多种编程语言、扩展和工具。

1. 打开刚创建的存储库。
2. 选择 **Code**。
3. 选择 **Codespaces** 选项卡，然后选择 **Create codespace on main**。
4. 等待 Codespace 设置完成。模板会自动安装项目依赖项、Playwright Chromium 和本地数据库。
5. 如果系统询问 **Do you trust the authors of the files in this folder?**，请选择 **Trust Folder & Continue**。
6. 在存储库根目录中打开终端并启动应用：

   ```bash
   npm run dev
   ```

7. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**，并确认 Tailspin Toys 网站可以加载。
8. 返回终端，按 <kbd>Ctrl</kbd>+<kbd>C</kbd> 停止开发服务器。

## 总结和后续步骤

环境已准备就绪！本课中，您：

- 从模板创建了 Tailspin Toys 项目的个人副本。
- 创建了 Codespace 并确认项目已准备就绪。

接下来，在 Codespace 中[安装 GitHub Copilot CLI][next-lesson]，并使用 GitHub 账户完成身份验证。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 快速入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
