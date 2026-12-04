---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云代理分别处理了三项任务，目标都是改善用户体验并添加功能。云代理虽然设计为异步、自主运行，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，你可以查看所有创建了未关闭拉取请求（PR）的代理任务，了解它执行的操作，甚至引导正在运行的会话。

本课将学习如何：

- 探索代理页面，监控云代理任务。
- 引导正在运行的会话，要求添加额外功能。

## 场景

将高对比度模式任务分配给代理后，团队意识到现在也是添加浅色模式的好时机。既然正在更新网站样式并添加切换功能，将这项功能一并纳入实现很合理。你希望引导代理，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云代理任务

先查看分配给 Copilot 云代理的所有任务的当前状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。应能看到你分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 已执行的工作。这些操作可能包括：
    - 从仓库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成所分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和采用的方法而异。

4. 另外留意右侧出现的拉取请求（PR）窗格。你可以在此查看 PR 和更改的文件，以便进一步监控。

## 引导云代理

现在已经了解正在执行的任务，接下来要求 Copilot 在处理高对比度模式的同时，也添加浅色模式。

1. 选择描述添加高对比度模式的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示已完成设置并开始工作。看到类似下面的消息时，就说明已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中的云代理任务截图，其中突出显示了 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！你发送消息时，它会先完成正在执行的具体步骤，然后将新请求纳入后续工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本课探索了 Copilot 代理页面，它是监控和引导 GitHub Copilot 云代理任务的中心枢纽。通过这个任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查代理正在执行的工作，甚至重新引导正在运行的任务以调整范围或提供更多指导。

本课探索了以下内容：

- 探索任务控制中心和代理页面，监控云代理任务。
- 重新引导正在运行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能，接下来我们将[迭代优化 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代优化 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
