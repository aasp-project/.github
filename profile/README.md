<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/aasp-lockup-dark.svg">
  <img src="brand/aasp-lockup-light.svg" width="112" alt="AASP">
</picture>

# Agent as an App

**AASP** (Agent Application Specification) lets you and an agent work in the same app. Inspect a suggestion, change the record yourself and see what the app actually saved.

**[Public Preview v0.1.0](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0)** · [npm](https://www.npmjs.com/package/@aasp/application) · [简体中文](https://github.com/aasp-project/.github/blob/main/profile/README.zh-CN.md)

**Build**　[Specification](https://github.com/aasp-project/aasp) · [TypeScript SDK](https://github.com/aasp-project/aasp-sdk-typescript) · [Host](https://github.com/aasp-project/aasp-host)

**Explore**　[Todo](https://github.com/aasp-project/aasp-todo) · [Research](https://github.com/aasp-project/aasp-research-workspace) · [Conformance](https://github.com/aasp-project/aasp-conformance)

## Which date wins?

The agent suggests Wednesday. Keep Tuesday in the demo, then try the old suggestion. The application rejects it and keeps your edit.

![The same task before and after a human edit](brand/shared.svg)

Download the [main ZIP](https://github.com/aasp-project/aasp/releases/download/preview-0.1.0/AASP-Public-Preview-0.1.0.zip), check its [SHA-256](https://github.com/aasp-project/aasp/releases/download/preview-0.1.0/SHA256SUMS) and open `TRY.html` after extraction. No API key required. The automatic GitHub source ZIP omits the demo.

## Explore the examples

| Example | What to check |
|---|---|
| [Todo](https://github.com/aasp-project/aasp-todo) | Change a due date while a suggestion awaits approval. Which date survives? |
| [Research Workspace](https://github.com/aasp-project/aasp-research-workspace) | Revise the pilot count from 12 to 14. Recheck the old citation before approving the new report. |
| [FrameInk](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0) | Replay a source quote at 00:04. Use the optional paired macOS source ZIP with the main ZIP. |

## Build your first app

```sh
npm install @aasp/application@preview @aasp/client@preview @aasp/memory-host@preview
```

Run the [SDK quick start](https://github.com/aasp-project/aasp-sdk-typescript/blob/main/README.md) to flip a switch and read back `true`. Both `preview` and `latest` currently install preview builds.

[Specification guide](https://github.com/aasp-project/aasp/blob/main/README.md) · [DSH Web](https://github.com/aasp-project/aasp-dsh) · [Feedback](https://github.com/aasp-project/aasp/blob/main/docs/feedback.md)


Code · [MIT](https://github.com/aasp-project/aasp/blob/main/LICENSES/MIT.txt)　Documentation · [CC BY 4.0](https://github.com/aasp-project/aasp/blob/main/LICENSES/CC-BY-4.0.txt)
