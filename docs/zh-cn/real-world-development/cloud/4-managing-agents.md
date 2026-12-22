---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体处理了三个任务，以改善用户体验并添加功能。云智能体虽然可以异步自主运行，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有包含未关闭拉取请求 (PR) 的智能体任务，了解已执行的操作，还可以引导正在进行的会话。

本课将学习如何：

- 浏览智能体页面，监控云智能体任务。
- 在运行中的会话内提供指导，请求增加功能。

## 场景

将高对比度模式任务分配给智能体后，团队发现同时添加浅色模式也很合适。网站样式和切换功能正在更新，因此顺便加入这项功能很合理。你将引导智能体，让它除了高对比度模式之外，也实现浅色模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 前往 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。列表应显示你分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 具体显示的步骤因 Copilot 工作进度和采用的方案而异。

4. 还要查看右侧显示的拉取请求 (PR) 窗格。在此处可以查看 PR 和已更改文件，以便进一步监控。

## 引导云智能体

了解当前正在执行的任务后，请求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。具体标题因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务屏幕截图，其中突出显示了“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 执行工作

与之前一样，Copilot 将开始处理更新后的任务！收到消息时，它会先完成当前步骤，然后将新请求加入工作流程。

如前所述，这需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。借助这个任务控制中心，可以跟踪所有活动和已完成的任务、审查正在执行的工作，还可以重定向正在运行的任务以调整范围或提供额外指导。

本课探讨了以下内容：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在运行的会话，请求增加功能。

Copilot 正在完成无障碍功能。接下来，[迭代优化 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
