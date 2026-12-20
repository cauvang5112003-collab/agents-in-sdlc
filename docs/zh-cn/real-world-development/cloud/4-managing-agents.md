---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体承担了三个不同任务，改善用户体验并添加功能。云智能体会异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心中，可以查看所有拥有未关闭拉取请求（PR）的智能体任务、探索已执行的操作，甚至引导正在进行的会话。

在本课中，你将：

- 探索智能体页面并监控云智能体任务。
- 引导正在进行的会话，让智能体添加额外功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到现在也是添加浅色模式的好时机。由于网站样式和切换功能正在更新，加入这项功能很合理。你将引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主窗格和左侧窗格中的任务列表。你应该会看到分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤取决于 Copilot 当前的工作状态和采用的方案。

4. 还要留意右侧出现的拉取请求（PR）窗格。可以在其中查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在你已查看当前活动任务，让 Copilot 在实现高对比度模式的同时也添加浅色模式切换开关。

1. 选择负责添加高对比度模式的会话。确切标题可能会因 Copilot 采用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。看到类似下方的消息时，就表示已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的云智能体任务屏幕截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。发送提示时，它可能正在执行某个步骤；完成该步骤后，它会将新请求纳入后续工作。

这同样需要几分钟。此时可以暂停一下，回顾至今的学习和探索内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。在此任务控制中心中，可以跟踪所有活动和已完成任务、审查正在进行的工作，甚至重定向进行中的任务以调整范围或补充指导。

你探索了以下内容：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能，现在可以[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
