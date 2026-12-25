---
name: improve
description: Review this session and improve code structure, verification, and necessary guidance.
disable-model-invocation: true
---

Review session failures and changed requirements. Apply the
[workspace improvement hierarchy](../../../CLAUDE.md#improvement-and-verification-hierarchy).

1. Identify the problem and the check that will establish its resolution.
2. Inspect existing APIs, tools, tests, and CI. Fix the owning component within
   the authorized scope; propose larger changes before implementation.
3. Run the affected component and dependent checks under the
   [rapid verification policy](../../../CLAUDE.md#rapid-verification).
4. Update the owning documentation when an interface or requirement changes.
   Remove obsolete rules and replace copied policy with links. Keep session
   evidence in the handoff.
5. Report the change, verification, and unresolved work.
