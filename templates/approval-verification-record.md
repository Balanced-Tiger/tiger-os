# Template — Approval, Action and Verification Record

> **Reusable workflow template:** A filled form is evidence of a reported decision only when authorization and execution are independently grounded. Model-generated assertions cannot grant permission.

## Proposed change

- Packet ID: `[unique ID]`
- Human requester: `[owner]`
- Purpose: `[why change is needed]`
- Exact target: `[document, app, file, range, recipient or resource ID]`
- Intended mutation: `[before → after, no ambiguity]`
- Excluded targets: `[what must not be altered]`
- Source of requested values: `[exact reference]`
- Sensitivity and sharing boundary: `[private / approved recipients / public]`
- Pre-action safety checks: `[permissions, existing state, duplicates, dependent data]`
- Expected final state: `[observable condition]`
- Rollback or recovery: `[if feasible; otherwise disclose irreversibility]`

## Decision brief for human review (complete before requesting permission)

- Decision requested, in one sentence: `[specific yes/no or scoped choice]`
- Exact scope and exclusions: `[what would change; what stays untouched]`
- Recommendation and decisive supporting evidence: `[brief reasons + exact source links or excerpt locations]`
- Material uncertainty, contrary evidence or disagreements: `[include none known only after checking]`
- Consequences, privacy/recipients and reversibility: `[high-stakes implications, rollback limits]`
- Relevant exact wording or diff: `[show text when meaning-bearing or irreversible]`
- Choices: `[approve / approve specified revisions / defer / decline]`
- Deeper review path: `[where the human can inspect full evidence without needing to read it by default]`
- Reviewer comprehension gap / unresolved question: `[none reported / specific issue; pause if material]`
- Interaction fit: `[the human can choose concise overview, exact wording, deeper review, pause, or decline]`

A short brief does not prove understanding or correctness. Do not omit safety-critical detail to satisfy a length target. Ambiguous or generalized approval is not permission to perform a more specific external mutation.

## Authorization

- Current status: `[PROPOSED / AWAITING APPROVAL / APPROVED / WITHDRAWN]`
- Authorized by: `[human actor]`
- Explicit approval text or reference: `[record]`
- Approval date and time: `[timestamp]`
- Exact approved scope: `[target + operations]`
- Conditions or expiry: `[if any]`

## Execution

- Execution status: `[NOT ATTEMPTED / ATTEMPTED / PARTIAL / ERROR / TOOL-REPORTED SUCCESS]`
- Tool/action identifier or manual step: `[trace]`
- Actual operations: `[what was done, not what was intended]`
- Unapproved or unexpected mutation: `[none confirmed / possible / confirmed]`
- Retry rationale: `[changed condition; never repeat blind]`

## Verification

- Verification status: `[NOT VERIFIED / PARTIALLY VERIFIED / VERIFIED / FAILED]`
- Independent source checked: `[destination readback]`
- Content correctness: `[check / unknown]`
- Dependencies or secondary effects: `[check / unknown]`
- Correct placement: `[check / not applicable / unknown]`
- Correct sharing/permissions: `[check / not applicable / unknown]`
- No unintended duplication: `[check / not applicable / unknown]`
- Open gaps: `[explicit remaining items]`
- Reported completion wording: `[match confidence and final state]`

## Promotion and follow-up boundary

- Does this record change architecture/canon? `[default NO]`
- Does it authorize other writes or recurring tasks? `[default NO]`
- Proposed next action and its owner: `[human choice / fresh approval]`
- Human-centered burden check (optional): `[did the process reduce effort or add unnecessary overhead? user report, not assumed fact]`
