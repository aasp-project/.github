# Propose a change that two implementations can test

[简体中文](PROPOSALS.zh-CN.md) · [Guide](README.md)

Use **[Spec]** in **aasp** for competing readings. If the wording is clear and a driver rejects a valid implementation, use **[Interop]** in **aasp-conformance**. Link the two if necessary. A failing reference test alone cannot redefine the contract.

## Copy into the relevant form

- Distribution, part, clause ID, exact sentence and corresponding translation
- Initial state, declared capabilities, binding and minimal synthetic steps
- Reading A, reading B and one observable outcome that distinguishes them
- Smallest proposed wording in English and Chinese, with examples kept separate
- Who could break, old and new behavior, migration, fallback and tests
- Alternative including no change, trade-offs and evidence against your preference

Contributors can start in one language. Record the resolution in both. Do not include sensitive reports.

## Classify by observable effect

| Finding | Response | Evidence before acceptance |
|---|---|---|
| Editorial or translation defect | Correct the affected text if permitted. If allowed outcomes differ, escalate to semantic review. | Bilingual diff and unchanged example results |
| Implementation or fixture defect | Repair the affected component separately. | A valid case and a counterexample under the same claim |
| New optional behavior | Consider an application rule or binding first. Describe explicit negotiation and absence behavior. | Test enabled, absent, rejected and unsupported paths |
| Previously valid behavior would fail | Treat as breaking. Defer frozen Core changes to future review. Preserve existing published bytes. | Impacted claims, migration, coexistence, rejection and rollback plan |

## Make a compatibility decision

Record distribution digest, specification version, Core version and procedure, each claimed profile and wire version, SDK and fixture versions, host, runtime and capabilities separately. A package version or declared engine range alone cannot establish compatibility.

| Client / host | What to demonstrate |
|---|---|
| Prior / prior | Reproduce the baseline with original fixtures |
| Prior / proposed | Preserve the agreed behavior or document a clear refusal |
| Proposed / prior | Negotiate a common scope or stop before mutation. Never silently drop a required condition. |
| Proposed / proposed | Demonstrate the new behavior and its failure cases |

For each applicable pair record exact builds, selected options, observed result, evidence and limitations. Compare working data before upgrade and after rollback on isolated copies. Mark untested combinations explicitly. Use the applicable passing rules in `specification/conformance.md` of the specification repository. Reserve N/A for a permitted branch with evidence. Report excluded, untested and failed cases separately.

**Example.** A headless client can qualify for a C07a exclusion under the test rules. If it supports conditional updates, check C07b with a stale revision. A fixture that skips both deserves review. This example adds no new obligation.

## Follow the decision

Open → clarify scope → reproduce → evaluate alternatives → accept, defer or decline. The maintainer records rationale, objections, versions, recovery, evidence and revisit criteria. An accepted proposal still needs reviewed changes, tests, bilingual notes and release authorization. Reopen with a counterexample or an affected implementation. A conduct appeal follows [the private route](README.md).
