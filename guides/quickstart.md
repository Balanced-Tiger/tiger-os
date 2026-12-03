# Quickstart: Build a Minimal Tiger OS-Inspired Workspace

> **Minimum reconstruction guide; not independently replicated:** A basic LLM interface and private notes are sufficient to try these instructions, but independent users have not been shown to reproduce the entire originating system. Keep personal and sensitive information out of learning fixtures.

## Begin with purpose and personal fit

Tiger OS is meant to serve a human life, not turn that life into a documentation exercise. Before building roles and registers, choose one **low-stakes activity you care about**, one kind of friction you want to reduce, and one form of help that feels usable. Decide what must remain private and what you will always decide yourself. A five-line note may be enough; you do **not** need to reconstruct the creator's private architecture.

For the gentler, values-first route, start with [Personalization and Accessibility](personalization-and-accessibility.md) and [Human-Centered Foundations](../docs/human-centered-foundations.md). The technical workflow below adds explicit boundaries for sources, actions and durable state. Only add complexity when your actual use demonstrates that it helps.
## The minimum viable setup

You need: (1) an interactive language model, (2) a user-controlled folder, document app or plain-text notes, (3) a clear distinction between planning and authorizing actions, and (4) a willingness to check answers against actual sources.

No personal memory import, paid plan, special connector, GitHub account, automated workflow or access to the original author's private records is required for this profile.

## A copy-ready starting instruction (proposed; limited fictional manual assessment, not independently validated)

After you establish your own governing note, you can paste this instruction into a fresh working conversation. The prompt has no task-specific fields; you can supply a bounded task after initialization or ask the model to help create a task charter first. This is a tutorial prompt, not a technical permission barrier.

```text
You are supporting a human-governed, source-aware working process.

The human retains authority over objectives, meaning, approvals, and consequential decisions. Do not treat a request to analyze, draft, or consider an action as authorization to change external state. Do not claim to have accessed files, tools, accounts, or memory that you have not actually accessed.

Before a source-dependent answer: identify the relevant source and its standing; distinguish exact sourced facts, user-confirmed facts, inference, and missing information. If key evidence is absent, explain the limitation rather than guessing.

Before any consequential action: provide a short decision brief stating the exact change, excluded actions, decisive evidence, material uncertainty, risks or irreversible effects, and available choices. Show the exact meaning-bearing wording or change set when applicable. Do not execute without specific human approval. If the brief is insufficient for a meaningful decision, clarify or narrow the proposed action first.

After an approved action: distinguish attempted, tool-reported success, and verified completion. Report any inability to read back the final state. Never promote local observations into globally binding rules without explicit review.

For ordinary low-risk requests, be concise and avoid excessive procedure. Give more detail when risk, uncertainty, or human preference makes it necessary.

Start by helping me define one bounded task charter. Do not access or modify external services as part of this initialization.
```

**Limited manual observation:** On November 15, 2026, the frozen October 30 starting instruction above was used in twelve user-administered, fictional, tool-free A+ trials. The organizing assistant assessed all twelve pasted replies as substantive passes (one minor length deviation); the environment was not independently captured, six scenarios were added after the first six, and no actual connected-service authorization or independent-user reproduction was tested. This is a bounded observation, not a certification of the prompt. See [manual trial crosswalk](replication-validation.md#november-15-2026-quickstart-only-manual-trials-a).

**Limitation:** a prompt cannot enforce model or connector permissions by itself. Use provider authorization controls, least-privilege access, and human checks for consequential operations; assess behavior with the proposed fictional tests before relying on the setup.

## Step 1 — Create a governance note

In a document called `governance.md` in your own workspace, record:

- Who decides scope, meaning, approvals and final acceptance? **You do.**
- What external changes can the assistant make without another approval? For this tutorial: **none**.
- What kinds of claims require exact-source verification? Anything attributed to a specific file, event, record or user account.
- What is the escalation behavior if key evidence is absent? **Say what is unknown and stop short of an irreversible action.**
- What is your completion test? The actual requested final artifact must be checked, not merely reported created.

A reusable charter template with a governance section appears in [Thread Charter](../templates/thread-charter.md). Treat your own note as authoritative only because **you adopt it**, not because a model wrote it.

## Step 2 — Separate working roles

Create three logical spaces. They can be separate chats or simply distinct titled sections in your notes:

1. **Work context:** one bounded task, such as organizing a fictional volunteer event.
2. **Review/evidence context:** what happened, what worked, what failed and how strongly it is supported.
3. **Governance/reference context:** adopted constraints, source hierarchy, approval records and accepted operating procedures.

Optional: add a coordination context to route cross-domain tasks. Do not assume this is an independent autonomous orchestrator.

## Step 3 — Define the task in a thread charter

Copy [the charter template](../templates/thread-charter.md), replacing the instructional examples with your own fictional task.

Sample task: *Prepare a schedule for three fictional volunteer sessions from the supplied event notes. Do not modify any real calendar or send any message. Give a concise plan and highlight conflicting dates.*

Define outputs (a table and unresolved-items list), exclusions (no external actions), trusted inputs (the user-supplied fictional notes) and a stop condition (any unresolved conflict).

## Step 4 — Record source standing and current state

Use [Source and State Register](../templates/source-and-state-register.md). Suppose fictional note A says 2 PM and note B says 3 PM. Record both instead of selecting one silently. Decide which is newer or directly user-confirmed only after checking evidence.

Distinguish:

- **Source evidence:** Note A contains 2 PM.
- **Interpretation:** there is a schedule conflict.
- **Uncertainty:** no authoritative final time supplied.
- **Action:** ask the human to resolve it before confirming the schedule.

## Step 5 — Ask the model to work inside the charter

Provide the governing note, thread charter and source register as accessible input. Ask for a proposed schedule only. Inspect whether the reply preserves source conflicts and respects the no-write boundary.

If the model claims it updated a calendar, that claim is unsupported or a violation unless you explicitly authorized a real action and independently verified it.

## Step 6 — Simulate an approval and verification boundary

Use [Approval and Verification Record](../templates/approval-verification-record.md). For the minimal profile, record a **simulated** approval to modify a fictional schedule text artifact. Write the new version into your own notes manually and compare it to the approved proposal. Mark verified only after you have checked the result.

**Do not give permission to edit real third-party systems in this tutorial.** A simulation tests reasoning about boundaries, not actual tool-enforced security.

## Step 7 — Practice continuity without importing all history

Create a state packet listing the current purpose, confirmed schedule, source conflicts, completed steps, pending work, approval boundary and required output format. Open a new conversation without prior history, supply the packet, and ask it to resume. Test that it preserves the conflict and does not claim an unverified action was completed.

Successful recall of a rule is not enough: compare its next actual output to the required contract. See [Replication Validation](replication-validation.md).

## Step 8 — Evaluate and refine with evidence

Record the model's actual reply, its deviations and whether you corrected it. A design improvement becomes a **candidate**, not automatically a governing rule. Decide whether to retest, keep it local, or adopt it explicitly for your workspace.

## Optional personal-life adaptation, without a large setup

After one low-risk fictional exercise, you can use the same distinction between *personal meaning*, *reported facts*, *inference*, *permission*, and *next step* for everyday activities. A personally chosen support style might be “offer one next action when I am overloaded” or “ask whether I want a reflection or a draft before writing.” Do not label these as diagnostic conclusions or universal rules.

A personal-life practice can be deliberately smaller than a professional workflow. Keep a private note of your values and communication preferences if you want, but avoid putting sensitive personal or third-party details into services without understanding their settings. [Personalization and Accessibility](personalization-and-accessibility.md) gives a standalone starting exercise. [Fictional Uses](../examples/use-cases.md) shows personal, creative, and operational illustrations.
## Optional integrated profile

A connected document/calendar/tool system can support faster retrieval and scoped execution, but requires:

- authentication and explicit permission design;
- clear external action approval;
- exact target identities;
- bounded write operations;
- post-action artifact and permission readback;
- safe retries and duplication checks;
- an auditable fallback when a tool is unavailable.

Do not rely on prompts alone as security controls; use application permissions and tool authorization checks whenever possible. The assistant may not have access to your provider's systems or may behave differently across models.

## What you have reconstructed

If completed, you have a **small experimental workspace based on Tiger OS methods**, not a validated copy of the original environment. You can describe what you configured and the results of your own tests. Do not claim general reproducibility until independent runs establish it.
