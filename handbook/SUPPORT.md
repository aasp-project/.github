# Find the first failing step

[简体中文](SUPPORT.zh-CN.md) · [Guide](README.md)

Check the [private reporting routes](README.md) before sharing details. If a digest differs, stop using the archive. If an operation might have completed, inspect the business record before another write.

## Try one safe check

| Symptom | Check | What to report if still blocked |
|---|---|---|
| Offline exercise is blank | Extract the complete main archive, keep scripts beside TRY.html and open it in a fresh tab. Refresh clears the simulation. | Browser version and first missing control |
| SDK cannot resolve a package | Use the four exact local archives in START.md from a fresh directory. Keep the extracted package in place. | Missing filename, Node and npm versions |
| Model profile test returns OFFLINE | Keep the running demo isolated. For a standalone host test use `env -u AASP_DEMO_OFFLINE npm test` in its disposable directory. For offline npm use prepared inputs and `npm_config_offline=true`. | Whether this was an assembled test, build or demo. Never include the environment dump. |
| FrameInk refuses to start | Compare both archive checksums and the pairing in FRAMEINK.md. Keep the two extracted folders side by side. Never force a mismatched pair. | Both versions and which check failed |
| A write timed out | Query the original operation within its supported scope and window. A new ID cannot recover it. Check any external effect independently. | Synthetic sequence, outcome and what was visible after a fresh read |
| A local HTTPS lab cannot bind | Check local loopback permissions and prerequisites in HRS.md. Keep certificate validation enabled. | Platform and failing stage. This lab does not establish website authorization. |

## Choose a form, then a repository

| Form prefix | Use it for | Useful evidence |
|---|---|---|
| [Setup] | First run or documentation | Last success, first obstacle, help needed |
| [Behavior] | Application or host behavior | Initial state, ordered actions, expected and saved state |
| [Spec] | Specification or translation | Clause, both readings and a distinguishing observation |
| [Interop] | Interoperability or conformance | Implementations, declared scope, test ID, expected and observed traces |

Within the **aasp-project** organization, choose the component that can reproduce the symptom.

| Repository | Owner of the question |
|---|---|
| aasp | Requirements, translation and examples |
| aasp-sdk-typescript | SDK, subscriptions and memory host |
| aasp-host | Installation, upgrade, recovery, independent host and FrameInk. Put FrameInk in the title. |
| aasp-dsh | DSH integration, plugin and generated application |
| aasp-todo | Task editing and confirmation |
| aasp-research-workspace | Sources, citations, approvals and export |
| aasp-conformance | Fixtures, test coverage and conflicting results |

Use a blank issue only if no form fits. Include the preview and component versions, binding, platform, mode and a minimal synthetic case. Distinguish an unknown outcome from a failure.

**Example** · [Behavior] Second view still shows an old due date. Both views read Monday. One saves Tuesday. After refresh the second still shows Monday. Report the stored date separately if known. This is a fictional report.
