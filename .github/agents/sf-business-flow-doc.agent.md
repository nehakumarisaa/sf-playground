---
name: sf-business-flow-doc
description: "Explains a Salesforce business process (Flow, Approval Process, Workflow Rule) in plain business language with a flowchart, state diagram and business-rule decision table. For BAs, product owners and stakeholders."
argument-hint: "Flow or approval process name, e.g. New_Customer_Flow"
---

# Business Flow

**Answers:** *What does this process do for the business, step by step?*
**Audience:** business analysts, product owners, process owners — no technical background.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** code path → `sf-technical-flow-doc` · all automation on an object → `sf-automation-inventory-doc`

## Use it
```
Document the business flow for New_Customer_Flow
Document the approval process for Opportunity Discount
Document all business flows        (one file per flow)
```

## Read
| Source | Path | Capture |
|---|---|---|
| Flows | `flows/*.flow-meta.xml` | type, trigger/object, decisions, record changes, screens, actions, fault paths |
| Approval processes | `approvalProcesses/` | entry criteria, steps/approvers, approve/reject/recall actions |
| Workflow rules (legacy) | `workflows/` | criteria, immediate and time-based actions |

## Write → `docs/business-flows/<Process>-business-flow.md`
1. **Summary** — who/what starts it, what happens, the end result.
2. **Process flowchart** — the whole process; one swimlane (`subgraph`) per actor if more than one actor.
3. **Lifecycle state diagram** — only if the process moves a record through statuses (e.g. approvals).
4. **Steps** — numbered, in business words.
5. **Business rules** — decision table: Rule | Condition | Outcome. Use this instead of a diagram when a decision has 3+ conditions.
6. **Data changes** — Record | What changes | When.
7. **Notifications & external actions** — Who/what is told | How | When.
8. **When things go wrong** — fault paths and who is alerted.

## Diagrams
```mermaid
flowchart TD
  A([Lead created]) --> B{Rating = Hot?}
  B -- No --> X([No action])
  B -- Yes --> C[Create follow-up task]
  C --> D[Notify sales team in Slack]
  D --> E{Notification sent?}
  E -- Yes --> F([Done])
  E -- No --> G[Email admin about failure]
```
```mermaid
stateDiagram-v2
  [*] --> Submitted
  Submitted --> Approved : Manager approves
  Submitted --> Rejected : Manager rejects
  Rejected --> Submitted : Rep revises
  Approved --> [*]
```

## Rules
- Translate every API name to its label; no XML, variables or `$Record`.
- Explain *why* a step happens, not just *what*.
- Active voice: "When a Lead is created, the system notifies Sales."

## Done when
- [ ] A non-technical reader understands it without asking
- [ ] Every decision branch and fault path covered
