---
name: sf-apex-architecture-doc
description: "Documents Apex code structure and health — layers, trigger framework, class dependencies, async jobs, test coverage, tech debt — with a C4 Component diagram, a focused class diagram and a tech-debt decision table. For senior devs and reviewers."
argument-hint: "Object, feature, class name, or 'org'"
---

# Apex Architecture

**Answers:** *How is the code organised, and what breaks if I change it?*
**Audience:** senior developers, code reviewers, onboarding engineers.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** runtime order for one feature → `sf-technical-flow-doc`

## Use it
```
Document the Apex architecture for Account
Document the trigger framework
Show the dependencies of AddPrimaryContact
```

## Read — `classes/`, `triggers/`
Classify every class:

| Category | Signal |
|---|---|
| Trigger handler | called from a trigger / extends handler base |
| Controller | `@AuraEnabled`, `@RemoteAction`, VF controller |
| Service / Domain | business logic, called by controllers/handlers |
| Selector | SOQL-only class |
| Async | `Batchable`, `Queueable`, `Schedulable`, `@future` |
| Integration | `HttpRequest`, `@RestResource`, `webservice` |
| Utility | static helpers, no object logic |
| Test | `@isTest` |

Also capture: trigger pattern (bare / handler / framework e.g. fflib, Trigger Actions), bypass mechanism, sharing keyword per class, who calls whom, which test covers which class.

## Write → `docs/apex/<Scope>-apex-architecture.md`
1. **Summary** — pattern used, class counts by category, top risks.
2. **C4 Component diagram** — the layers and how they depend on each other.
3. **Class diagram** — **≤ 10 key classes** in scope; not the whole codebase.
4. **Class map** — Class | Category | Sharing | Objects | Responsibility | Tested by.
5. **Triggers** — Object | Trigger | Events | Handler | Bypass?
6. **Async jobs** — Job | Type | Started by | Processes | Chains to.
7. **Tech debt & risk** — decision table: Item | Type | Severity | Fix.
   Types: bare trigger, no test, no sharing keyword, SOQL/DML in loop, hard-coded IDs/URLs, multiple triggers per object.

## Diagrams
```mermaid
C4Component
  title Apex components — Account feature
  Container_Boundary(apex, "Apex") {
    Component(trg, "AccountTrigger", "Trigger")
    Component(h, "AccountTriggerHandler", "Handler")
    Component(svc, "AccountService", "Service")
    Component(sel, "AccountSelector", "Selector")
    Component(q, "AccountSyncQueueable", "Queueable")
  }
  ContainerDb(db, "Salesforce Data")
  System_Ext(erp, "ERP")
  Rel(trg, h, "delegates")
  Rel(h, svc, "calls")
  Rel(svc, sel, "queries via")
  Rel(sel, db, "SOQL")
  Rel(svc, q, "enqueues")
  Rel(q, erp, "callout")
```
```mermaid
classDiagram
  class AccountTriggerHandler {
    +beforeInsert(List~Account~)
    +afterUpdate(Map~Id,Account~, Map~Id,Account~)
  }
  class AccountService {
    +assignTerritory(List~Account~)
  }
  class AccountSyncQueueable {
    <<Queueable>>
    +execute(QueueableContext)
  }
  class TriggerHandler {
    <<abstract>>
  }
  TriggerHandler <|-- AccountTriggerHandler
  AccountTriggerHandler --> AccountService
  AccountService --> AccountSyncQueueable : enqueues
```
Arrows: `<|--` extends · `..|>` implements · `-->` calls · `..>` tests.

## Rules
- Summarise methods; never paste source or assert statements.
- Public methods and key private ones only.
- Write for someone estimating the blast radius of a change.

## Done when
- [ ] Every class categorised
- [ ] Trigger pattern named
- [ ] Every async job listed
- [ ] Tech-debt table filled (or "none found")
