# Tiger OS

## A Human-Governed, AI-Augmented Life and Work Operating System

**Tiger OS** is an evolving, human-centered operating architecture for living and working with AI. It integrates personal values, cognition and self-regulation, relationships, creative and professional activity, continuity, specialized workflows, governance protocols, preferences, and optional connected tools. Its aim is to reduce the effort of managing complexity and expand a person's capacity to pursue meaningful activities **while keeping interpretation, consent, identity, and consequential judgment human-owned**.

**Created by [Tiger (Matthew) Ford](https://github.com/Balanced-Tiger), also known as Balanced Tiger.** Source repository: [Balanced-Tiger/tiger-os](https://github.com/Balanced-Tiger/tiger-os).

> **What this release is:** v0.2 documents a *framework and methods*, not an installable operating system or fully autonomous AI product. The historical operating-state assessment is frozen at **October 23, 2026**. Later November observations appear only with their dates. The framework's intended benefits, creator-reported experiences, proposed system interpretation, and independently verified effects must not be conflated.

### More than productivity

A system can help someone complete an existing task more quickly. Tiger OS also asks whether coordination, cognitive support, personal fit, and durable continuity can make meaningful work and life activities **more accessible in the first place**. The creator reports substantial improvements in quality of life, reduced overwhelm, and expanded ability to undertake complex projects. Those reports are meaningful evidence of *one person's experience*, not a population-level efficacy study or a guarantee for others.

The operating-system analogy concerns a **coordinated set of human-selected rules, workspaces, notes, interfaces, and tools**. It is not a software kernel, generic prompt pack, personal-memory dump, or substitution of AI judgment for human agency.

## Start where it matters to you

**Understand the human purpose**

1. [Human-Centered Foundations](docs/human-centered-foundations.md): identity, values, agency, self-regulation, cognition, relationships, quality of life, and the human response loop.
2. [Tiger OS v0.2 Specification](TIGER-OS-SPEC-v0.2.md): system definition, functions, authority boundaries, and historical standing.
3. [Tiger OS in Practice](examples/use-cases.md): *fictional* examples across personal life, accessibility, creativity, community, and professional work.

**Build a small version that belongs to you**

1. [Personalization and Accessibility](guides/personalization-and-accessibility.md): start with your own goals, values, privacy preferences, available capacity, and interface needs.
2. [Quickstart](guides/quickstart.md): minimal vendor-neutral setup with a bounded specialist task and a private continuity note.
3. [Thread Charter](templates/thread-charter.md), [Source and State Register](templates/source-and-state-register.md), and [Approval and Verification Record](templates/approval-verification-record.md): optional scaffolding as complexity grows.
4. [Synthetic Continuity Workflow](examples/synthetic-continuity-workflow.md): fictional exercise showing source uncertainty, scoped permission, and handoffs.
5. [Replication Validation](guides/replication-validation.md): proposed assessment fixtures, including *untested* human-centered scenarios.

**Examine the architecture and evidence**

1. [Operating Model](docs/operating-model.md): distinguishes the human signal-to-expression loop from the technical intent-to-verified-state cycle.
2. [Current State as of October 23, 2026](docs/current-state-2026-10-23.md): the frozen historical assessment, not today's complete product-status certification.
3. [Evidence and Limitations](docs/evidence-and-limitations.md): observed workflows, creator-reported benefits, failures, bounded testing, and remaining unknowns.
4. [Evolution from v0.1](docs/evolution-from-v0.1.md): what was publicly established, later made more explicit, or remains a proposal.
5. [Roadmap](ROADMAP.md) and [Changelog](CHANGELOG.md): future aspirations and release-level changes.

## How the pieces work together

```mermaid
flowchart TD
  H[Human: values, goals, meaning, consent] --> C[Orientation and routing]
  C --> W[Specialist life and work contexts]
  W <--> S[User-controlled references and state]
  W --> A[Draft, analysis or proposed action]
  A --> H
  H -. Specific approval when needed .-> X[Bounded execution]
  X --> V[Check actual final state]
  V --> S
  V --> E[Evidence, corrections and learning]
  E -. Candidate for human review .-> H
```

*Conceptual architecture only.* This diagram does not claim that contexts synchronize automatically, that an agent has permission to act, or that model-generated reports prove action completion. Different people may need only a few of these functions.

A person defines the aim and decides what matters. AI-supported contexts may help interpret, structure, compare, create, and prepare tasks. Source-aware references can preserve what is known, what remains uncertain, which decisions were made, and what still needs verification. Specialized work is routed rather than indiscriminately mixed. Mistakes can become evidence for improvement, but a useful observation does not automatically become governing policy.

## Principles and boundaries

- **Human agency:** AI supports judgment; it does not own the person's values or decide consent.
- **Accessible interaction:** The right response format and amount of structure depend on capacity, context, and preferences. More documentation is not automatically better.
- **Continuity with meaning:** Preserve provenance, status, accepted/rejected interpretations, permissions, and next steps rather than just text or model memory.
- **Governed execution:** Plans are not approvals; API success is not verified completion.
- **Correction over confidence:** Record uncertainty, errors, contrary evidence, and repair needs.
- **Selective growth:** Add a new role, tool, or protocol when it solves actual friction, not simply because it can be designed.

## What Tiger OS has demonstrated, and what remains to be explored

Tiger OS is an actively used, evolving human–AI operating system, not merely a theoretical architecture or collection of experimental prompts.

Its creator has developed and applied the system across everyday living, cognitive support, interpersonal communication, creative practice, veterinary medicine, business operations, clinical and personal research, and complex administrative workflows.

Creator-maintained records document real-world applications involving planning, decision support, continuity preservation, knowledge management, specialized workflows, connected tools, verification, and correction of errors. These records include both successful outcomes and important failures that have informed the system's continued development.

Tiger reports substantial improvements in quality of life, reduced cognitive overwhelm, increased efficiency, and expanded capacity to undertake meaningful projects and activities that previously felt impractical or inaccessible.

**These experiences are central to Tiger OS's development and purpose.** They provide meaningful first-person evidence of its personal value, while the documented workflows support analysis of how its mechanisms operate. They do not establish controlled effect sizes, independent clinical efficacy, or guaranteed benefits for other users.

### Research, replication, and validation

Cross-domain mechanisms have been examined through structured internal analysis, and bounded portability experiments have explored whether aspects of the framework transfer to other AI contexts.

A November 15, 2026 fictional quickstart exercise produced 12 user-returned responses assessed as substantive passes by the assisting model. This provides preliminary evidence of instruction-following feasibility, not independent multi-user replication, validation of the complete v0.2 implementation, or proof that external actions can be executed safely. [Read the evidence limits](docs/evidence-and-limitations.md).

### Future direction

Tiger OS is intended to evolve toward persistent, AI-operated coordination under human supervision, with agents capable of proactively supporting authorized work while preserving human judgment, privacy, and consequential decision authority.

This remains a research and implementation objective rather than a validated autonomous capability.

## Historical record and licensing

The [April 2026 v0.1 specification](TIGER-OS-SPEC-v0.1.md) and eleven [`modules/`](modules/) files are preserved byte-for-byte as historical public documents; their status labels reflect their original publication. v0.2 explains the system more completely without retroactively rewriting those texts or declaring every current project interpretation canon.

[Licensing and Attribution](LICENSE.md) identifies the thirty designated documentation files covered by the expressly authorized CC BY-SA 4.0 grant, limited to qualifying original expression and rights legitimately controlled by the creator. The license permits commercial and noncommercial reuse, redistribution and adaptation subject to its terms. It does not automatically cover private materials, future software, third-party rights or uncopyrightable ideas and methods. The grant takes effect through its expressly authorized public release, not through preparation or approval of a private candidate.
