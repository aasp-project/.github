<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/aasp-lockup-dark.svg">
  <img src="brand/aasp-lockup-light.svg" width="112" alt="AASP">
</picture>

# Agent as an App

**AASP（Agent Application Specification）** 让人和 Agent 在同一个应用实例中协作。你可以查看建议、直接修改同一条记录，并随时接手工作。

**[公开预览 v0.1.0](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0)** · [npm](https://www.npmjs.com/package/@aasp/application) · [English](README.md)

**开发**　[规范](https://github.com/aasp-project/aasp) · [SDK](https://github.com/aasp-project/aasp-sdk-typescript) · [宿主](https://github.com/aasp-project/aasp-host)

**实践**　[Todo](https://github.com/aasp-project/aasp-todo) · [Research](https://github.com/aasp-project/aasp-research-workspace) · [符合性](https://github.com/aasp-project/aasp-conformance)

## 最终保存的是哪一天？

Agent 建议改到周三。你选择保留周二，再提交旧建议。应用会拒绝过期建议，保留你刚保存的日期。

![人工改期前后的共享任务](brand/shared.zh-CN.svg)

下载[主包](https://github.com/aasp-project/aasp/releases/download/preview-0.1.0/AASP-Public-Preview-0.1.0.zip)，核对 [SHA-256](https://github.com/aasp-project/aasp/releases/download/preview-0.1.0/SHA256SUMS)，解压后打开 `TRY.zh-CN.html`。无需 API Key。GitHub 自动生成的源码 ZIP 不含演示。

## 从应用看协议

| 示例 | 观察重点 |
|---|---|
| [Todo](https://github.com/aasp-project/aasp-todo) | 在建议等待批准时改期，检查最后保存的是哪一天。 |
| [Research Workspace](https://github.com/aasp-project/aasp-research-workspace) | 把试点规模从 12 个团队改为 14 个团队，核对旧引用为何过期，再批准新报告。 |
| [FrameInk](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0) | 从引用回听第 4 秒的原句。需搭配主包和可选的 macOS 源码包。 |

## 开发第一个应用

```sh
npm install @aasp/application@preview @aasp/client@preview @aasp/memory-host@preview
```

参照 [SDK 快速开始](https://github.com/aasp-project/aasp-sdk-typescript/blob/main/README.zh-CN.md) 切换开关，读回 `true`。当前 `preview` 和 `latest` 均指向预览版。

[规范导览](https://github.com/aasp-project/aasp/blob/main/README.zh-CN.md) · [DSH Web](https://github.com/aasp-project/aasp-dsh) · [反馈](https://github.com/aasp-project/aasp/blob/main/docs/feedback.zh-CN.md)


代码 · [MIT](https://github.com/aasp-project/aasp/blob/main/LICENSES/MIT.txt)　文档 · [CC BY 4.0](https://github.com/aasp-project/aasp/blob/main/LICENSES/CC-BY-4.0.txt)
