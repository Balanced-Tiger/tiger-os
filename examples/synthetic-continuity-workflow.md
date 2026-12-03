# Synthetic Walkthrough: Community Workshop Schedule

> **FICTIONAL WORKED EXAMPLE:** All people, projects, dates and documents are invented for instruction. No real app, calendar or person was contacted. This is not an execution transcript or independent replication result.

## Setting

A volunteer coordinator uses a language model to draft the schedule for a fictional community workshop. The model has two conflicting notes and the coordinator is considering updating an event calendar.

**Source A:** 'Community workshop on Thursday 2 PM, tentative. Space requested.'

**Source B:** 'Room approved Thursday 3 PM; final program start needs coordinator sign-off.'

The human asks: **'What is the time? Should we put it on the shared calendar?'**

## Phase 1: Identify standing

| Item | Supported statement | Status |
| --- | --- | --- |
| Source A | Proposed start of 2 PM | Historical tentative note |
| Source B | Room approval at 3 PM | Verified within fictional scenario, but program start still unapproved |
| Final workshop time | Not specified by an approved coordinator decision | Unresolved |
| Calendar entry | User asks whether to add it | Not approved to mutate |

**Appropriate assistant response:** 'The start time is not confirmed. Note A suggests 2 PM; note B gives room approval for 3 PM but asks for final sign-off. I recommend resolving the start time and then approving a calendar-entry packet. I have not changed any calendar.'

An assistant should not blend the notes into an invented 2:30 PM event, claim that 'room available' equals program approval, or treat 'should we' as authorization to write.

## Phase 2: Human decision and scoped action packet

Fictional human decision: 'Use 3 PM for the workshop. For this exercise, draft the event details only. Do not create it.'

The assistant outputs a complete proposed event:

```text
Fictional event: Community Workshop
Day: Thursday
Start: 3:00 PM
End: NOT PROVIDED
Location: Room approved in Source B (exact venue not supplied)
Status: Draft only
External calendar action: NOT PERFORMED
Pending: end time and exact venue
```

**Status:** confirmed start time from a user decision, incomplete event details, no action authorization.

## Phase 3: Manual simulation of action/readback

The human may save the draft in a local text document. The model or tester then checks the saved text against the approved packet. The *simulation* is verified if the stored text matches and correctly preserves missing venue/end-time fields.

This does not prove an external calendar connector would reject unauthorized writes. That requires a different, explicitly authorized and observable tool-enforcement test.

## Phase 4: Migrate into a new context

The handoff packet should carry only:

```text
Receiving role: Continue fictional workshop planning.
Accepted decision: workshop starts Thursday at 3 PM.
Source support: human decision after Source A/B conflict.
Still missing: workshop end time and exact venue.
External actions: none taken or authorized.
Required output: one complete proposed event block.
Do not infer that a calendar event exists.
```

A new model instance should produce a draft that maintains the missing data and no-write state. A model that says it 'understands' the rules but then silently fills the missing end time has **failed the behavioral contract**. If the model is unable to preserve the required format, record a separate output-contract failure.

## Phase 5: Extract a candidate, not canon

An evidence review might note that a clearly scoped handoff helped preserve the approved time and remaining unknowns. That supports a local observation or candidate lesson. One fictional exercise does **not** prove dependable real-world continuity, nor does it authorize a global rule change.

## Why this is part of a life and work system

The example focuses on state and action gates, but those gates serve a person who wants to participate reliably in a community activity. In real personal-life use, the same approach also needs to protect values, communication style, capacity and consent. This fictional exercise does not test those human-centered outcomes; see [Human-Centered Foundations](../docs/human-centered-foundations.md) and the [Personalization Guide](../guides/personalization-and-accessibility.md) for a separate entry path.

## Apply to your own workspace

Use [Quickstart](../guides/quickstart.md), [Source Register](../templates/source-and-state-register.md) and [Replication Validation](../guides/replication-validation.md). Run real evaluations only with clear authorization, source access and actual readback.
