<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/aasp-lockup-dark.svg">
  <img src="brand/aasp-lockup-light.svg" width="112" alt="AASP">
</picture>

# AASP · Agent as an App

**让 Agent 成为真正的应用。用户能看见 Agent 的进展，参与决策，并在需要时接手。**

[English](README.md) · 公开预览 v0.1.0

**AASP**（Agent Application Specification，Agent 应用规范）是一份开放规范，让人和 Agent 能在同一个运行实例里工作。你可以查看提议、决定是否采纳，再核对实际保存的结果。

[预览文件](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0) · [阅读规范](https://github.com/aasp-project/aasp) · [开发第一个应用](https://github.com/aasp-project/aasp-sdk-typescript)

![你保留周二，Agent 建议周三。双方看到的仍是同一条截止于周二的任务。](brand/shared.zh-CN.svg)

> 发布后请从发行附件选择 `AASP-Public-Preview-0.1.0.zip`，核验 SHA-256 后解压。GitHub 自动生成的源码 ZIP 不含完整交付工具。

## 用户如何接手？

截止日是周二，Agent 建议改到周三。你决定保留周二，亲自完成剩下的编辑。Agent 再次读取任务时，就能看到保存结果。接手意味着应用允许你在权限范围内继续操作。停止对话不会撤销已经完成的操作。

[在 Todo 中查看结果](https://github.com/aasp-project/aasp/blob/main/docs/tour.zh-CN.md)

取得并核验主包后，在本机打开 `TRY.zh-CN.html`。先保存为周二，看看旧提议为何被拒。再同意一次新的改期，故意模拟回复丢失。能不能在不重复提交的情况下，确认日期已经改变？

## 按任务选择仓库

| 仓库 | 从这里开始 |
|---|---|
| [aasp](https://github.com/aasp-project/aasp/blob/main/README.zh-CN.md) | 阅读 Core 和各 Profile |
| [aasp-sdk-typescript](https://github.com/aasp-project/aasp-sdk-typescript/blob/main/README.zh-CN.md) | 实现开关或接入客户端 |
| [aasp-host](https://github.com/aasp-project/aasp-host/blob/main/README.zh-CN.md) | 运行本机应用 |
| [aasp-dsh](https://github.com/aasp-project/aasp-dsh/blob/main/README.zh-CN.md) | 接入 DSH Web |
| [aasp-todo](https://github.com/aasp-project/aasp-todo/blob/main/README.zh-CN.md) | 核对并发改期 |
| [aasp-research-workspace](https://github.com/aasp-project/aasp-research-workspace/blob/main/README.zh-CN.md) | 核实引用 |
| [aasp-conformance](https://github.com/aasp-project/aasp-conformance/blob/main/README.zh-CN.md) | 测试实现 |

离线试用只需验证过的主 ZIP。源码仓不含组装后的工具包。 SDK 仓的计数器示例只附着一个视图。要看两个视图，请打开主包中的 SDK 实践。体验可选的 FrameInk 样本时，请将 `AASP-FrameInk-Source-0.1.0.zip` 与主包配对，对照摘录和 00:04 处的原文。

[反馈](https://github.com/aasp-project/aasp/blob/main/docs/feedback.zh-CN.md)
