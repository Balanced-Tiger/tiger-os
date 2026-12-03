# Template — Source and State Register

> **Reusable workspace template:** This proposed convention is not a universal canonical Tiger OS schema. Never label inference as a verified source fact.

## Personal meaning and preference boundary

Use the smallest safe information needed for the task. A personally chosen value or response preference may be recorded as **user-reported and revisable**, not as a verified diagnosis, another person's intention, or an automatically global rule. You may omit this section entirely for ordinary projects. Keep any third-party or private content out of shared records unless authorized.

## Source entries

| ID | Source reference and exact location | Source date | Who supplied/verified? | Standing | What the source actually supports | Limits / missing data |
| --- | --- | --- | --- | --- | --- | --- |
| S-001 | `[document/section or accessible file]` | `[date]` | `[actor]` | `[governing / direct evidence / user report / candidate / historic]` | `[minimal grounded fact]` | `[uncertainty]` |

## Claim entries

| Claim ID | Exact claim | Support IDs | Interpretation or inference? | Confidence basis | Receiving context | Action needed |
| --- | --- | --- | --- | --- | --- | --- |
| C-001 | `[a single falsifiable or clearly bounded assertion]` | `[S-001]` | `[observed / user-confirmed / inference / unknown]` | `[what was checked]` | `[where the claim may go]` | `[verify / hold / publish / exclude]` |

## Operational-state entries

| State item | Last known verified value | Proposed or pending change | Approval status | Verification method | Next owner/action |
| --- | --- | --- | --- | --- | --- |
| `[work item]` | `[state with timestamp]` | `[not yet executed]` | `[requested / approved / not approved]` | `[readback plan]` | `[human/assistant]` |

## Checklist before transferring to another context

- [ ] Exact claimed source is identified and was examined.
- [ ] Dates distinguish historical from currently controlling references.
- [ ] Source standing and claim standing are separately recorded.
- [ ] Private, sensitive or third-party details are excluded unless needed and permitted.
- [ ] Pending and incomplete actions remain pending.
- [ ] Approval rights are not expanded by handoff.
- [ ] Next receiving context has a specific acceptance test when needed.
- [ ] If personal preferences or meaning are involved, they remain user-owned, scope-limited and revisable.
