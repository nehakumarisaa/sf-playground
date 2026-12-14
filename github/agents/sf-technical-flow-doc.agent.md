---
name: sf-technical-flow-doc
description: "Traces one Salesforce feature end-to-end — UI (LWC/Aura/VF) → Apex → DML → triggers/flows → callouts → async — with a sequence diagram and transaction-boundary diagram. For developers debugging or extending a feature."
argument-hint: "Feature, component or object, e.g. 'Case creation' or quickAccountLWC"
---

# Technical Flow

**Answers:** *What exactly runs, in what order, when a user does X?*
**Audience:** developers, tech leads, code reviewers.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** all automation on an object → `sf-automation-inventory-doc` · class structure → `sf-apex-architecture-doc`

## Use it
```
Document the technical flow for Case creation
Trace the execution path for the quickAccount component
```

## Read — trace these layers in order
| # | Layer | Path | Find |
|---|---|---|---|
| 1 | UI entry | `lwc/`, `aura/`, `pages/`, `quickActions/` | user action, Apex method / wire called |
| 2 | Apex | `classes/` | `@AuraEnabled` method, services called, SOQL/DML, callouts |
| 3 | Save-time automation | `triggers/`, `flows/` | what fires on the touched objects (names only — link to automation doc for detail) |
| 4 | Callouts | `namedCredentials/`, `classes/` (`HttpRequest`) | endpoint, sync or async |
| 5 | Async | `classes/` | `@future`, `enqueueJob`, `executeBatch`, `EventBus.publish` |

## Write → `docs/technical-flows/<Feature>-technical-flow.md`
1. **Summary** — what the feature does end-to-end, in 2–3 sentences.
2. **Sequence diagram** — happy path from user gesture to UI feedback.
3. **Transaction boundaries** — flowchart: sync transaction vs each async transaction.
4. **Call chain** — table: Step | Component | Type | Does | SOQL/DML/Callout.
5. **Error path** — what the user sees when it fails; where exceptions are caught.
6. **Risks** — `⚠️` governor limits (SOQL/DML in loops, callouts after DML), recursion, mixed DML.

## Diagrams
```mermaid
sequenceDiagram
  actor User
  participant UI as caseForm (LWC)
  participant Ctrl as CaseController
  participant DB as Salesforce DB
  participant Auto as Triggers / Flows
  participant Q as CaseSyncQueueable
  participant Ext as Helpdesk API
  User->>UI: Click Save
  UI->>Ctrl: createCase(fields)
  Ctrl->>DB: insert Case
  DB->>Auto: before/after save automation
  Auto-->>DB: field updates
  Ctrl->>Q: System.enqueueJob
  Ctrl-->>UI: Case Id
  UI-->>User: Toast "Case created"
  Note over Q,Ext: New transaction (async)
  Q->>Ext: POST /tickets
  Ext-->>Q: 201 Created
```
```mermaid
flowchart LR
  subgraph T1["Transaction 1 — synchronous"]
    A[LWC call] --> B[Controller] --> C[DML + triggers/flows] --> D[(Commit)]
  end
  subgraph T2["Transaction 2 — Queueable"]
    E[CaseSyncQueueable] --> F[Callout to Helpdesk]
  end
  D -.enqueued.-> E
  style T2 fill:#FDEBD0
```

## Rules
- Happy path first, then deviations.
- Summarise what each class/method does; never paste source.
- For the full save order, link to `docs/automation/<Object>-automation-inventory.md` instead of repeating it.

## Done when
- [ ] Every hop from click to commit appears in the sequence
- [ ] Every async boundary is marked
- [ ] Governor-limit risks listed (or "none found")
