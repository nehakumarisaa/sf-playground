---
name: sf-automation-inventory-doc
description: "Lists every piece of automation that fires on a Salesforce object — validation rules, flows, triggers, workflow/Process Builder, approvals, assignment/escalation rules — mapped onto the order of execution, with a conflict decision table. For admins and devs debugging 'why did this field change?'."
argument-hint: "Object, app, or 'org', e.g. Case"
---

# Automation Inventory

**Answers:** *What fires when this record is saved, in what order, and does anything collide?*
**Audience:** admins, architects, developers debugging unexpected behaviour or planning new automation.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** plain-English process → `sf-business-flow-doc` · class design → `sf-apex-architecture-doc`

## Use it
```
Document all automation for Case
Why does Account Status keep changing? Show all automation on Account
```

## Read — everything on the object
| Tool | Path |
|---|---|
| Validation rules | `objects/<Object>/validationRules/` |
| Record-triggered & scheduled flows | `flows/` (`RecordTriggeredFlow`, before/after save, scheduled paths) |
| Apex triggers | `triggers/` (+ handler) |
| Workflow rules 🧹 legacy | `workflows/` |
| Process Builder 🧹 legacy | `flows/` with `processType = Workflow` |
| Approval processes | `approvalProcesses/` |
| Assignment / auto-response / escalation | `assignmentRules/`, `autoResponseRules/`, `escalationRules/` |
| Duplicate rules | `duplicateRules/` |

Capture for each: name, active, events, entry criteria, fields it writes, objects it touches.

## Write → `docs/automation/<Object>-automation-inventory.md`
1. **Summary** — counts per tool, active vs inactive, top conflict.
2. **Order of execution** — flowchart below, annotated with *this org's* automation at each step.
3. **Inventory** — one table: Step | Tool | Name | Events | Criteria | Writes fields | Active.
4. **Conflicts & risks** — decision table: Field/Issue | Automation A (step) | Automation B (step) | Who wins | Fix.
   Check for: same field written twice, recursion (writes its own object), legacy + modern overlap, no bypass, sync callout, mixed DML, flow editing a record locked by approval.
5. **Cross-object impact** — what this object's automation fires on other objects (roll-ups, parent updates).
6. **Migration candidates** — workflow rules / Process Builder to move to flows.

## Order of execution (canonical — other agents link here)
1 Load record → 2 System validation → **3 Before-save flows** → **4 Before triggers** → 5 System + **custom validation rules** → **6 Duplicate rules** → 7 Save (not committed) → **8 After triggers** → 9 Assignment rules → 10 Auto-response rules → **11 Workflow rules** (field update re-fires update triggers once) → 12 Escalation rules → 13 Process Builder / flows launched by processes → **14 After-save flows** → 15 Entitlement rules → 16 Roll-up summaries (parent runs its own save) → 17 Criteria-based sharing → 18 **Commit** → 19 Post-commit: emails, async Apex, Platform Events.
_Summarised from Salesforce “Triggers and Order of Execution”; check the current release notes if behaviour seems off._

## Diagram
```mermaid
flowchart TD
  S([Case insert/update]) --> BSF["3 · Before-save flow<br/>Case_SetDefaults"]
  BSF --> BT["4 · Before trigger<br/>CaseTrigger"]
  BT --> VR["5 · Validation rules<br/>Case_RequireSubject"]
  VR --> AT["8 · After trigger<br/>CaseTrigger"]
  AT --> AR["9 · Assignment rule<br/>Case_RouteByPriority"]
  AR --> WF["11 · Workflow rule 🧹<br/>Case_StatusUpdate"]
  WF --> ASF["14 · After-save flow<br/>Send_new_Cases_to_Slack"]
  ASF --> C[(18 · Commit)]
  C --> P["19 · Async<br/>CaseSyncQueueable"]
  style BSF fill:#D5E8D4
  style ASF fill:#D5E8D4
  style BT fill:#DAE8FC
  style AT fill:#DAE8FC
  style VR fill:#FFF2CC
  style WF fill:#F8CECC
  style P fill:#E1D5E7
```
Only draw steps that have automation in this org. Colours: green flow · blue Apex · yellow validation · red legacy · purple async.

## Rules
- Lead with order of execution; it's the debugging key.
- Be explicit: "Trigger sets Status at step 4; flow overwrites it at step 14 — flow wins."
- List inactive automation in a short separate table (it explains history).

## Done when
- [ ] Every active automation on the object, across all tools, is placed on a step
- [ ] Conflict table filled (or "none found")
- [ ] Legacy items flagged for migration
