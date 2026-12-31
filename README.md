# Roger's Spaceport

**在 Windows 上带一支 AI 团队做项目。** 你把目标交给负责人，资料员和撰稿员可以同时开工，检查员独立复核。打开项目群，就能追到每份结果的负责人、证据和修改记录。

[**下载 Windows x64 安装包**](https://github.com/Rrrrr2026/Spaceport-Releases/releases/latest)　·　[首次使用](#首次使用)　·　[版本变化](#版本变化)　·　[English](#english)

Windows 10 / 11 x64　｜　简体中文 · English　｜　一个安装包，自带 Python　｜　模型账号另配

![社区图书角项目群。左边是七位成员，中间是负责人的分工和检查员的建议，右边是项目看板](media/project-1.34.0.png)

*1.34.0 安装版界面。下文的项目消息、工作流和示例岗位使用虚构数据。首次打开时有示例团队，项目群需要自己新建。*

## 从一个问题到一份交付

假设你在筹备社区图书角。两本《星空观察》名字相同，编号分别是 **A-017** 和 **A-018**。如果志愿者借出第一本，系统怎样拦住重复扫码，同时让第二本照常借出？

在项目群里可以这样交代工作。

> 请为社区图书角做一份一页的借还操作清单。资料员核对 A-017 和 A-018 两本同名书，撰稿员同时写操作说明。请另一位成员验证重复借出和重复归还，列出测试结果。有问题就退回修订，最后由负责人汇总。只用虚构记录，不对外发送。

**先分工。** 项目消息默认交给负责人。要看原始依据，可以直接 `@资料员`。只想和负责人讨论时，发送前选「仅本人」。

**再复核。** 如果只按书名判断，借走 A-017 会连 A-018 一起锁住。检查员把问题退给资料员，按单册编号修正，再检查同一册重复借出、另一册正常借出、重复归还三种情况。

**最后验收。** 你可以要求负责人把规则、验证结果和未解决事项放进同一份清单。以后流程有变化，打开项目看板就能找到相关步骤。

![工作流画布有五个节点。资料核对与说明撰写并行，复核通过后交付，未通过可按连线返工](media/workflow-1.34.0.png)

*示例画布中两个分支在检查员处汇合。蓝线通往交付，橙色虚线把有问题的编号退回核对，最多两轮。*

## 你能用它做什么

| 工作 | 在 Spaceport 里怎么做 | 你可以检查什么 |
| --- | --- | --- |
| 持续研究一个专题 | 把材料和问题放进项目，指定负责人，按期补充资料 | 上次的依据、这次的变化和仍待核实的结论 |
| 起草并复核方案 | 给起草和复核岗位分别选模型，指定复核方式与轮次 | 对方看的是哪一版、给了什么意见、作者改了哪里 |
| 重复执行同一流程 | 在画布上连线，设置并行、条件、循环、返工和验收标准 | 每一步的负责人、进度、产出和阻塞 |
| 同时跟进多个项目 | 按 `Ctrl+K` 搜项目、团队或岗位，按 `Alt+H` 打开工作状态 | 哪些人在忙、哪些事项等你处理、已有用量回执 |
| 控制工作量 | 发送前看协作范围与调用预算，按岗位比较质量、退修率、耗时和已报告的 Token | 哪种分工适合下次任务、哪些统计还缺样本 |

### 岗位可以长期保留，模型可以更换

**岗位**保存职责、工作记录和可用的资料。**模型**负责本次推理。比如，研究负责人换了模型，原岗位的历史和项目关系仍在本地。新任务按权限检索相关内容，能用到哪些记录还取决于资料、客户端和上下文限制。

**团队**按任务组织。简单问题可以直接问一个岗位。复杂目标可以由现有成员分工，在各自的会话里并行推进。项目内的协作限定在项目成员中。组织架构的「按任务」视图可以查看实际分工。

<details>
<summary>查看岗位设置和独立复核界面</summary>

![英文深色界面中的组织架构和岗位设置。主模型、推理强度和复核模型分别配置](media/roles-en-1.34.0.png)

![内置互审演示。第一版漏掉重复操作，复核人提出建议，原作者交回第二版](media/review-1.34.0.png)

图中的模型名称只展示设置方式。可用模型与档位以你接入的客户端和账号为准。

</details>

### 从对话到文件

- **整理资料。** 把文件或截图拖进对话，告诉岗位要检查什么。选中回复中的一段，点「引用」继续追问，或在侧聊里单独讨论。
- **使用工具。** 岗位可按任务选择已接入的工具、技能或 MCP 服务。部分公开查询支持在来源不可用时改用已经核验的替代来源。指定来源、需要登录或有费用时，应先确认可用条件。
- **追溯交付。** 从消息打开任务时间线，查看工具回执、复核意见和产出文件。要复用一套分工，可以在共享看板中设计或导入工作流。

### 需要你做决定时

- **项目群**里可以回复工作流请示，继续被暂停的步骤。点开执行过程，查看工具操作和回执。
- **决策室**默认列出待办。正式议题可归档、恢复、放弃或移入回收站。放弃会停止对应流程，删除议题不会撤销已发生的外部操作。
- **权限弹窗**里可以对列明的本地操作选择一次、本任务、当前项目或当前岗位，也能撤销持续批准。账号、付费和外部操作需要另外核对。

## 首次使用

1. 打开 [最新发布页](https://github.com/Rrrrr2026/Spaceport-Releases/releases/latest)，在 **Assets** 下载 `Spaceport-Setup-版本号-win-x64.exe` 和 `SHA256SUMS.txt`。GitHub 的 **Source code** 压缩包只包含这个发布仓库的内容。安装请选择 `.exe`。
2. 核对下方的安全提示。运行安装程序，选中文或英文。需要 .NET Framework 4.8 和 WebView2。缺少 WebView2 时，交互安装需要联网获取运行时。
3. **先试用，不需要模型账号。** 保持客户端连接关闭，点「决策室」里的「看互审演示」。打开 V1，读检查意见，再看 V2 对重复操作做了哪些修改。这段演示不会调用模型。
4. **开始真实任务。** 准备已安装、已登录的兼容 AI 客户端。点左上角版本号，在「关于与更新」里选「连接设置」，允许连接后重开。到「岗位中心」选择岗位和可用模型，再新建项目、确认成员与负责人。发送前先看调用预算和资料范围。

> **下载安全**　1.34.0 安装程序未签名，Windows 可能提示未知发布者。请从本仓库的 Releases 下载。在安装包所在文件夹打开 PowerShell，运行 `Get-FileHash -Algorithm SHA256 .\Spaceport-Setup-1.34.0-win-x64.exe`，与同一版本的 `SHA256SUMS.txt` 核对。版本不同时替换文件名。来源不明或摘要不符时请勿运行。

## 版本变化

[**1.34.0 完整升级说明**](https://github.com/Rrrrr2026/Spaceport-Releases/releases/tag/v1.34.0)　·　[所有公开版本](https://github.com/Rrrrr2026/Spaceport-Releases/releases)

| 版本 | 使用上的变化 |
| --- | --- |
| 1.34.0 | 一个中英文 Windows 安装包。点左上角版本号手动检查更新，下载后校验大小和 SHA-256。 |
| 1.33.0 | 决策室打开就能看待办。已办事项可以归档，误删的议题可恢复。 |
| 1.31.0 至 1.32.0 | 快速切换和桌面工作状态面板。回复请示时，切换窗口后能接着写。 |
| 1.30.0 至 1.30.1 | 支持限定范围的持续批准，按近期反馈调整模型选档。账号额度改为手动刷新。 |
| 1.28.0 至 1.29.0 | 现有岗位可按目标组队、并行补核，并按任务类型比较交付表现。 |

早期版本用于说明功能沿革。可直接下载的 Windows 安装包以 Releases 列表为准。

**已经用安装版？** 在「关于与更新」点「检查更新」。如有新版，选择下载，等待核验完成。保存工作并退出已安装版，再自行运行新安装包。升级和正常卸载均保留当前 Windows 用户的工作资料。

**正在用源码版？** 安装版会建立独立工作区。它不会自动导入原目录的聊天、项目或客户端设置。请先备份，保留原工作目录。

[查看中文更新窗口](media/updates-1.34.0.png)　·　[View the update screen in English](media/updates-en-1.34.0.png)

## 接入、费用与数据

| 常见问题 | 答案 |
| --- | --- |
| 能接哪些模型？ | 支持配置 Codex、Claude Code、Antigravity 等兼容客户端，也可配置受支持的外部命令行或 API。客户端、模型、订阅和 API 额度需自行准备。 |
| 所有工具都已安装吗？ | 内置工具和插件目录有不同的运行条件。MCP 服务、技能、浏览器渲染、部分 Office 操作、向量检索和语音可能还需要独立组件、账号或授权。 |
| 数据放在哪里？ | 安装版的工作资料保存在当前用户的 `%LOCALAPPDATA%\RogersSpaceport\Profile`。检查更新只查询公开版本信息。调用模型或联网工具时，相关任务内容可能交给所选服务。 |
| 怎么减少不必要的调用？ | 普通问答关闭复核，复杂任务先看预算。查看工作状态不会刷新订阅额度，需要新读数时手动刷新。 |

---

## English

**Roger's Spaceport is a Windows workspace for running projects with a team of AI agents.** Give the project lead a goal, let specialists work in parallel, and ask a separate reviewer to check the result. The project keeps the discussion, decisions and deliverables together.

[**Download for Windows x64**](https://github.com/Rrrrr2026/Spaceport-Releases/releases/latest) · [What's new in 1.34.0](https://github.com/Rrrrr2026/Spaceport-Releases/releases/tag/v1.34.0) · [All releases](https://github.com/Rrrrr2026/Spaceport-Releases/releases)

![Dark mode. A role has its own reporting line, primary model, reasoning level and review settings](media/roles-en-1.34.0.png)

*Screens from version 1.34.0 use a fictional starter team and sample data. Model names illustrate configuration. Availability depends on your provider.*

### A first project

Two books have the same title. If a volunteer checks out copy **A-017**, a second scan should be blocked, but **A-018** should still be available. Try this request in a project after connecting a model.

> Create a one-page lending guide. Have one member check the copy IDs while another writes the instructions. Ask a separate reviewer to test duplicate loans and returns. Revise any failed checks, then give me the guide and the test results. Use fictional records only and send nothing externally.

Use the project chat to follow the lead's report or mention a member directly. On the [workflow canvas](media/workflow-1.34.0.png), bring both branches together for review. Set the acceptance criteria and a limit on rework. If a step needs your decision, reply in the project to continue.

### What stays with the team

- **Roles and memory.** Keep responsibilities, project membership and work history when you change the model behind a role. Relevant records are retrieved within the available context and permissions.
- **Planning and review.** Keep a question with one role or let existing members form a task team. Set a call budget, review method and number of rounds. Compare turnaround, revisions and reported token usage.
- **Projects and decisions.** Follow tasks and evidence in a shared board. File completed decisions, restore items from Trash, or abandon work after checking which steps will stop.
- **Everyday controls.** Use `Ctrl+K` to find a project, team or role. Press `Alt+H` to see active work and pending requests. Refresh account quotas manually. Scoped local approvals can be revoked.

### From chat to a deliverable

Attach a file or screenshot to a task. Select a passage to **Quote** it in the current draft or **Ask in side chat**. A role can use a configured tool, skill or MCP service. Check the task timeline for tool results and output files, then save recurring steps as a workflow on the shared board.

### Install, try and update

1. In **Assets**, choose the `Spaceport-Setup-…-win-x64.exe` installer and the matching `SHA256SUMS.txt`. Version 1.34.0 is unsigned. Verify the source and SHA-256 before running it. Do not run a file with a mismatched checksum.
2. Select English or Simplified Chinese. Windows 10 or 11 x64, .NET Framework 4.8 and WebView2 are required. Python is bundled. Interactive setup needs internet access if WebView2 is missing.
3. Leave client access off and open **Decisions**. Choose **Review example** to see a draft, critique and revision without making a model call.
4. For real work, configure a compatible client. Click the version badge, open **Client access** and restart after opting in. Select a model in **Roles** and create a project. Use **Check for updates** in [About & updates](media/updates-en-1.34.0.png) for future versions.

The updater checks file size and SHA-256. Save your work and exit Spaceport before running the new installer yourself. Upgrades and normal uninstall keep your local profile. Source checkouts have separate data and are not imported automatically.

Bring your own Codex, Claude Code, Antigravity or other supported CLI or API connection. Some tools need separate runtimes, accounts or permissions. Projects are kept locally. A model or connected tool may receive relevant task material and charge for usage. Checking for updates does not send your projects or chats.
