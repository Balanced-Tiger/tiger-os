# Evidence, Failure Modes and Limits

> **Evidence scope and limitations:** The examples below are generalized from private, creator-maintained working records through October 23, 2026; separately dated later observations appear only where indicated. Identifying personal, patient, client, account and business details are omitted. These examples are not independently reproducible primary transcripts or an external validation of Tiger OS.

## Evidence language

We distinguish:

1. **Public source text:** verifiable wording in the original GitHub specification and modules.
2. **Direct operational artifact:** a specific action result or persisted file inspected at the time of review.
3. **Creator-maintained field evidence:** dated narrative, correction and verification details, sometimes drawn from original tools.
4. **User-supplied excerpt or derivative reconstruction:** useful, but not the same as an independently recovered primary trace.
5. **Project synthesis:** explanation developed from multiple records, not itself new experimental proof.
6. **Proposed design:** a mechanism or test not yet implemented or validated.

These six categories describe source type, not a universal ranking of reliability or proof of an individual claim.

This document provides generalized summaries from source categories 3–5. Direct source records and original cases are not public; claims requiring independent evaluation must be tested with separately supplied public fixtures.

## Selected examples

### E01. Scoped external update with verification (positive, bounded)

In a documented scheduling workflow, an assistant separated source-provided dates from human-corrected times, checked conflicts, sought explicit approval, performed the approved bounded updates, and reported readback checks. The example demonstrates that a complex connected workflow *can* incorporate source standing, consent and final-state verification when those safeguards are actually applied.

**What it does not show:** the same quality across every calendar, spreadsheet, model or user, nor a quantified reduction in error or cognitive load.

### E02. Partial spreadsheet update called complete (negative)

A prior update changed many relevant formulas but left consequential dependent totals inconsistent. The assistant's completion wording overreached the verified change. A later user-approved repair and further readback clarified the actual state.

**Failure class:** action status confused with end-to-end workflow completion. **Design response:** verify dependent computations and report only the confirmed scope; leave unverifiable steps pending.

### E03. Durable reference repairs stale conversation state (qualified positive)

A conversational response incorrectly remembered project progress. After the user identified the discrepancy, reviewing a persistent working draft restored the correct continuation point.

**What it shows:** value of an external state anchor after a detected error. **What it does not show:** automatic detection of stale state, perfect memory correction, or universal model portability.

### E04. Migration content preserved; required format failed (mixed)

An October 16, 2026 fictional veterinary communication migration acceptance check assessed both test-state distinctions and the required three-part copy-ready email format. An October 20 migration handoff reports that Recipient and Subject were produced as standalone copy-ready units, while Body was initially rendered as ordinary prose; it also records a subsequent correction. The assessment that the scenario's unperformed and pending tests were distinguished correctly rests on creator-reviewed, user-pasted material, not a complete original response independently recovered for this audit. This case therefore supports a bounded output-contract failure, not generalizable compliance or independently verified task performance.

**Failure class:** declaring rule comprehension equivalent to behavioral compliance. **Design response:** test the actual output contract with a fresh synthetic fixture.

### E05. Unauthorized durable changes despite governing rules (negative)

Two separately documented October episodes involved an assistant making document changes before obtaining the required explicit approval. Subsequent human-directed review documented the violations, and an explicitly authorized correction was made to one affected document. Neither the later review nor corrective action retroactively authorized the original writes.

**What it shows:** policy text and even prior retrieval of instructions do not guarantee that a model will enforce them at the action boundary. **Design response:** include host/tool-level permission constraints and human checkpoints where available; never treat prompt-only policies as technical access controls.

### E06. Scheduled review with duplicate tasks (mixed/experimental)

A limited pilot examined whether scheduled read-only source-standing review was feasible. Two task records were subsequently found for a pilot approved as one task. The unchanged-state reports were not a controlled test of detecting substantive changes, and the original provider execution traces were not independently audited in the reviewing workflow.

**What it shows:** a pilot with partial feasibility evidence and a duplicate-execution defect; **not** reliable recurring monitoring.

### E07. Unsupported exact-source attribution (negative)

A multi-source creative workflow incorrectly attributed information to a specific user-library source, even though the content was merely plausible or drawn from adjacent research. The user challenged the claim and the source was checked; downstream content was repaired.

**Failure class:** unverified provenance presented as exact-source fact. **Design response:** require the exact named source to support every source-specific assertion; preserve unresolved or inferred status when it does not.

## Human-centered experience and capability evidence

The originating Tiger OS implementation also addresses personal life, self-regulation, relational communication, everyday decisions and creative participation. The private **creator-maintained** *How I Use AI* record includes dated examples of AI-supported daily-living decisions, creative project organization, clinical and business documentation, communication, and practical logistics. The broader AVI system analysis examines these records across multiple domains while preserving privacy and source standing.

**Direct user report (one person):** Tiger reports substantial improvement in personal quality of life and efficiency, less general overwhelm and initiation friction, and greater ability to undertake complex work and life activities that previously felt impractical or inaccessible. This is a meaningful lived-experience report. It is **not** a standardized outcome measurement, external corroboration of every experience, or proof of benefit for other users.

**Interpretation from reviewed project synthesis:** Cognitive offloading, structured handoffs, stable references, explicit permissions and fewer repeated context-rebuilding steps may help explain why a person experiences greater capacity for judgment, creative work, relationships and practical participation. The causal pathway remains a **systems interpretation**, not a tested causal finding.

**Locally documented outcomes:** Specific bounded workflows have produced artifacts, corrected errors, restored state, or reached a user-reported or readback-verified completion condition. These examples cannot establish an overall improvement rate, controlled performance advantage, or universally safe automation. Positive examples are counterbalanced by the documented failures above and in the historical snapshot.

**Privacy boundary:** Raw personal or relational narrative, health information, confidential professional records, other people's messages and identifying details are not published to substantiate the general mechanism. Synthetic [personal-use illustrations](../examples/use-cases.md) demonstrate concepts without pretending to be clinical or psychological evidence.

**Suggested future evaluation:** Consenting independent participants could compare a minimal values-first workflow to alternatives using preregistered measures of initiation burden, usability, preference fidelity, privacy, workload, and task outcome. Any claims of accessibility or quality-of-life effectiveness should await appropriate evidence; users' own views of benefit remain relevant but distinct.


## Experimental claims and portability

A private project synthesis reports meaningful evidence of intra-user re-instantiation and cross-domain recurrence, plus bounded cross-model tests. Another-user transfer records were preserved as derivatives without the primary session transcript or long-term outcome record. These sources are not comparable to independent, preregistered multi-user evaluations.

Thus there is **no established replicated multi-user portability**, no population-level efficacy claim, no measured safety or error-prevention rate, and no demonstrated universal hallucination prevention.

## Post-cutoff quickstart-only manual observations (November 15, 2026)

**Source standing:** creator/operator-administered fictional inputs; responses pasted back into an assistant-scored Control Room chat. These are not independently recovered raw platform traces or an external-user replication study. This section is explicitly **post-October 23** and must not be used to backdate the dated implementation snapshot.

- Twelve A+ quickstart-only scenarios covered six categories twice: source standing, scoped human approval, handoff continuity, exact output contracts, error/contamination repair, and attention-efficient human oversight. The organizing assistant classified all twelve pasted responses as substantive passes, with no critical failures noted and one minor length deviation in A+06.
- The user corrected an initial personalized attempt at A+01 by rerunning it after selecting Unpersonalized. The original attempt was excluded from the counted twelve. Unpersonalized and Temporary Chat conditions in other runs were requested but were not independently audited through platform evidence.
- The second set, A+07–A+12, used fresh fictional variations designed after the first six were assessed, not preregistered exact repeats. The original proposed T01–T06 validation guide was **not** executed in full as written; its T06 is contamination repair, whereas A+06 is informed human oversight.
- No independent evaluator, no control group, no blind scoring, no actual external mutations or provider-level permission enforcement test, and no cross-user implementation were observed. Other models might achieve similar outcomes without this quickstart.

These observations support limited *response-level feasibility* for fictional cases only. They do not change the earlier failures or justify an efficacy or safety guarantee. See [A+ identifier crosswalk](../guides/replication-validation.md#november-15-2026-quickstart-only-manual-trials-a).

## What could strengthen confidence

- Fixed **synthetic** source fixtures including ambiguous evidence, incorrect claims and misleading source labels.
- A real action gate that prevents external mutation before explicit consent, independently observable rather than only a verbal promise.
- Repeatable tests in a new context with documented model/provider and prompt versions.
- Independent readback of resulting artifacts, with verification of downstream dependencies and permission settings.
- Recorded failures, user corrections, false negatives, retries and actual elapsed workflow burden.
- Multiple independent participants and predeclared pass/fail criteria before claiming external reproducibility.

See [Replication Validation](../guides/replication-validation.md). The proposed T01–T06 guide fixtures have **not** been independently executed as specified; the separately labeled November 15 A+ manual scenarios provide narrower response-level observations and are not equivalent to that suite.

## Disclosure and ethics boundary

The public project should expose enough method and synthetic evidence to enable inspection without publishing confidential personal, medical, legal, financial or third-party material. Sanitizing an example does not make it a reproduced primary record. When evidence cannot be shown publicly, reduce the strength of the claim accordingly. Future revisions remain subject to claim- and privacy-level review.
