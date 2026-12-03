# Operating Model: Human Experience and Verified Action

> **Recommended operating practice, not automatic protection:** This workflow models human-governed behavior. It does not guarantee that a language model or connector will follow it. High-stakes work requires qualified human judgment, applicable domain controls, and independently verified final state.

## Two related but distinct cycles

Tiger OS is first a **human-centered operating architecture**. Its Master-derived reference describes the broader human loop as **signal → interpretation → modulation → chosen expression**. This reflects how a person can notice a situation, examine meaning, adjust a response, and decide what to express or do. It concerns cognition, relationships, embodied experience, and personal agency. It is not presented here as a clinical theory or universal sequence.

The technical loop below concerns **governed task handling**: interpret a request, locate the right sources, propose an artifact or change, request appropriate permission, carry out bounded execution if authorized, verify the result, and preserve the minimum useful state. The technical loop serves the human loop, not the reverse.

**Stop or simplify when necessary.** If someone needs reassurance, rest, a clearer one-step starting point, a different communication medium, or a pause, generating more procedures may be a failure of fit. The human determines their own values, boundaries and choices. The AI's role is to make those choices more informed and usable, not to decide them.

See [Human-Centered Foundations](human-centered-foundations.md) and [Personalization and Accessibility](../guides/personalization-and-accessibility.md).
## 1. The full cycle

| Phase | Question | Output | Stop / exception condition |
| --- | --- | --- | --- |
| 1. Intent | What is the task, recipient and outcome? | Purpose and requested artifact | Unclear authority or purpose |
| 2. Route | Which role and evidence tier govern? | Specialist context and source plan | Wrong source layer or unresolved authority |
| 3. Retrieve | What exact documents support this? | Minimal identified source set | Absent, contradictory, stale or unverifiable source |
| 4. Evaluate | What is observed versus inferred? | Facts, interpretations, open items | Material uncertainty unresolved |
| 5. Recommend | What should happen? | Proposal, anticipated effect, risk | Consequential action lacks explicit scope |
| 6. Confirm authorization | Does an explicit, still-applicable human approval cover this exact target, action, and conditions, or is new approval needed? | Verified scope of existing approval or newly obtained authorization | No valid authorization, scope mismatch, or approval only to consider |
| 7. Execute | Which exact action is permitted? | Tool attempt and transaction identifiers | Scope change, duplicate, tool error, unexpected state |
| 8. Verify | Does the destination actually match? | Independent readback and gap list | Partial mutation, wrong parent, visibility error |
| 9. Report | What is actually finished? | Verified result, pending items, remediation | Do not claim complete if readback is missing |
| 10. Preserve | What needs to continue elsewhere? | Minimal state packet with source standing | Candidate upgraded to authority by transfer |

## Personalization as a runtime constraint

A bounded workspace can hold *user-approved* preferences such as concise instructions, acceptable forms of clarification, preferred output format, domain-specific voice, privacy exclusions, and signals to reduce decision load. Preferences are not automatically source facts or global instructions for every domain. A preference may be outdated, overridden by the current request, or unsafe in a high-stakes context.

For example, someone may request a one-step response when overloaded but a detailed source-by-source audit when making a consequential decision. Good operating behavior fits the moment without hiding material risk. When moving between contexts, carry only the necessary, consented preferences and state, not an unfiltered personal history.
## 2. Source routing

Before searching, decide whether the answer is about canonical principles, an active procedure, historical publication, project state, a user's direct instruction, live operational data or an experimental candidate. Route to the smallest adequate controlling source set. A beautifully organized synthesis does not outrank a live source when determining a concrete current fact.

Annotate source-dependent claims as **directly verified**, **user confirmed**, **inferred**, **proposed**, **unknown** or **contradicted**. If the exact source does not support a claim, do not attribute that claim to it. When two sources differ, compare dates, standing, local scope and readback authority before choosing.

## 3. Planning versus action

An assistant can draft a plan without permission to change external state. A human may approve only one operation, one file, one document section or a limited test. Tool availability does not grant task permission. A model-generated 'approved' label is not human authorization.

**Minimum action packet:** target, exact requested change, rationale, source basis, preconditions, approval needed, known risks, rollback plan when possible and independent verification criteria.

**Execution rule:** if the target, destination, scope, or expected permissions differ from the approved packet, stop and seek a revised approval. Do not silently make the nearest plausible mutation.

Existing authorization: An explicit, still-applicable approval for the same target and action can satisfy the authorization checkpoint without requiring the human to approve it again. Recheck its scope, conditions, and current state before execution.

### Make approval feasible without hiding the stakes (candidate review interface)

A human approval checkpoint should not require the reviewer to read every page of AI-produced material. Prepare a brief, faithful decision packet with:

- **Decision requested:** the exact consequential choice and what the approval would change; identify excluded actions.
- **Recommendation and grounds:** decisive reasons, exact supporting sources, and clearly separated inference.
- **What could go wrong:** material contrary evidence, uncertainty, irreversible consequences, access/sharing changes, and conditions that would stop execution.
- **Options:** approve the stated scope, approve with specified edits, defer for deeper review, or decline.
- **Drill-down:** relevant verbatim passages or exact diff for meaning-bearing wording, plus an accessible path to the full record.

Default to a compact brief, not content omission. Confirm that the requested approval is specific enough to evaluate. A model-generated review is not independently verified merely because it is readable. For high-risk work, check the exact receiving artifact and add independent verification or qualified review when appropriate. Do not infer permission from silence or from praise of a draft.

If the summary and underlying document conflict, pause approval; treat the underlying verified evidence and actual proposed change set as controlling. Document the human's *actual* decision separately from the assistant's suggested interpretation. The interface specification here is proposed, not automatically a new Tiger OS canonical rule.

## 4. Verification and honest status

Keep distinct: **proposed**, **authorized**, **attempted**, **tool-reported success**, **verified final state**, **partially verified**, **failed**, and **not executed**. Read the target back after mutations, including dependent calculations, document position, duplication risks and sharing metadata where applicable. If readback fails, say **verification pending**, not **complete**.

A successful single cell update cannot establish a workbook-wide result; a file created in the wrong folder is not a complete filing operation; a successfully sent email is not evidence that its recipient read it. Verification must match the user's actual completion contract.

## 5. Role separation and transfer

- **Specialist workspace:** solve a bounded task, preserve local state, do not self-promote local rules.
- **Coordination function:** decide where the next step belongs and what handoff is required; not the owner of all action or knowledge.
- **Evidence/intake:** record observations, uncertainty, failures and candidate patterns.
- **Synthesis/promotion:** assess portability and propose higher-authority changes without effecting them automatically.
- **Human governor:** decides actual scope, material meaning and external action approvals.

A receiving context needs a purpose-specific state packet, not all historic conversations. Test behavioral requirements after a migration when format or authorization is critical.

## 6. Error recovery

1. Stop using an unsupported premise or unsafe action path.
2. Reinspect the exact claimed source and last known verified state.
3. Identify whether the defect is content, authority, permission, scope, output contract, placement or reporting.
4. Determine which later conclusions or artifacts depend on the error.
5. Propose bounded repair and secure authorization for external changes.
6. Execute the repair and verify the receiving artifacts, including unchanged items that could have been contaminated.
7. Preserve the failure as **evidence**, not immediate canon.

See [Evidence and Limitations](evidence-and-limitations.md) and the templates for reproducible scaffolding.
