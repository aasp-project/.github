<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/aasp-lockup-dark.svg">
  <img src="brand/aasp-lockup-light.svg" width="112" alt="AASP">
</picture>

# AASP · Agent as an App

**Build agent applications that people can observe, interact with, and take over.**

[简体中文](README.zh-CN.md) · Public Preview v0.1.0

**AASP** (Agent Application Specification) is an open specification for people and agents to work in the same running application. You can inspect a proposed change, decide what to keep and check what the application saved.

[Preview files](https://github.com/aasp-project/aasp/releases/tag/preview-0.1.0) · [Read the specification](https://github.com/aasp-project/aasp) · [Build a first app](https://github.com/aasp-project/aasp-sdk-typescript)

![You keep Tuesday. The agent suggests Wednesday. Both see the same task, still due Tuesday.](brand/shared.svg)

> When available, choose `AASP-Public-Preview-0.1.0.zip` under release assets. Verify its SHA-256 before extracting. GitHub’s automatic source ZIP omits the assembled kit.

## What does taking over look like?

Your deadline is Tuesday. The agent suggests Wednesday. You keep Tuesday and finish the edit yourself. The agent can read the saved result the next time it checks the task. Taking over means the app lets you continue the work within your permissions. Stopping a conversation does not undo an action that already completed.

[Follow the change in Todo](https://github.com/aasp-project/aasp/blob/main/docs/tour.md)

With the verified main ZIP, open `TRY.html` locally. Save Tuesday, submit the old proposal and watch it fail. Then approve a fresh edit and deliberately lose the reply. Can you prove the date changed without sending it twice?

## Explore the repositories

| Repository | Start here |
|---|---|
| [aasp](https://github.com/aasp-project/aasp) | Read Core and the profiles |
| [aasp-sdk-typescript](https://github.com/aasp-project/aasp-sdk-typescript) | Build a switch or attach a client |
| [aasp-host](https://github.com/aasp-project/aasp-host) | Run the local applications |
| [aasp-dsh](https://github.com/aasp-project/aasp-dsh) | Integrate with DSH Web |
| [aasp-todo](https://github.com/aasp-project/aasp-todo) | Check a conflicting edit |
| [aasp-research-workspace](https://github.com/aasp-project/aasp-research-workspace) | Verify a citation |
| [aasp-conformance](https://github.com/aasp-project/aasp-conformance) | Test an implementation |

Use the verified main ZIP for the offline demo. A source checkout omits the assembled kit. Try the SDK Counter with one attached view. For a second view, open the SDK lab in the main ZIP. For the optional FrameInk sample, pair `AASP-FrameInk-Source-0.1.0.zip` with that main ZIP and compare the excerpt with its source at 00:04.

[Feedback](https://github.com/aasp-project/aasp/blob/main/docs/feedback.md)
