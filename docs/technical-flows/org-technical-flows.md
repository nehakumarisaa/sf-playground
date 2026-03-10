# Technical Flows

## Summary

This document traces the metadata-backed UI and DML entry points in the repository: two Visualforce-hosted screen flows, an LWC account form, three Slack notification flows plus one package action, four active Apex triggers, the Tower map, and the relevant Account/Opportunity Task creation paths. It distinguishes synchronous record transactions from Queueable callouts and labels behavior that is only present in metadata versus behavior that is not available or enabled.

The source contains several deployment caveats: `New_Customer_Flow` and `Quick_Account` are both Draft; the Slack Lead publisher has an empty endpoint; and `accountCreator` has a success-handler name mismatch. These conditions affect whether the described happy paths execute at runtime.

## Diagrams

**The first diagram answers: in what order do the UI entry points, DML operations, triggers, and Slack callouts execute?**

```mermaid
sequenceDiagram
  actor User
  participant VF as Flow VF Page
  participant Flow as Screen Flow
  participant DB as Salesforce DB
  participant AT as Account / Opportunity / Contact Triggers
  participant Slack as Slack Apex Flow
  participant Q as Queueable
  participant Ext as Slack Endpoint

  User->>VF: Open FlowPage or Flow_VF_Page
  VF->>Flow: Start named interview
  alt New Customer Flow
    Flow->>DB: insert Contact
    DB->>AT: RestrictContactByName before insert
    Flow->>DB: insert Account
    DB->>AT: AddRelatedRecord after insert
    AT->>DB: SOQL existing Opportunities
    opt No existing Opportunity
      AT->>DB: insert default Prospecting Opportunity
    end
    Flow->>DB: insert requested Opportunity
  else Quick Account Flow
    Flow->>DB: insert Account
    DB->>AT: AddRelatedRecord after insert
  end
  DB-->>Flow: DML completion
  Flow-->>User: Screen-flow completion

  User->>DB: Create/update Lead or Opportunity or escalated Case
  DB->>Slack: Invoke active record-change flow
  Slack->>Q: enqueue Slack Queueable
  DB-->>User: Record save completes
  Note over Q,Ext: New transaction (async)
  Q->>Ext: HTTP POST
  Ext-->>Q: HTTP response
```

**The second diagram answers: which Apex trigger actions are in the original synchronous save and which Slack work crosses a transaction boundary?**

```mermaid
sequenceDiagram
  actor User
  participant DB as Salesforce DB
  participant RG as RestrictContactByName
  participant AR as AddRelatedRecord
  participant CT as ClosedOpportunityTrigger
  participant EX as ExampleTrigger
  participant NF as Notification Flow
  participant AQ as QueueableSlackCall

  User->>DB: Save Contact
  DB->>RG: before insert/update
  alt LastName is INVALIDNAME
    RG-->>DB: addError, save aborted
  else Valid
    DB->>DB: commit Contact
    DB->>EX: after insert
    EX->>EX: Messaging.sendEmail
  end

  User->>DB: Save Account
  DB->>AR: after insert/update
  AR->>DB: SOQL Account with Opportunities
  opt No Opportunity
    AR->>DB: insert default Opportunity
  end

  User->>DB: Save Opportunity
  DB->>CT: after insert/update
  opt Enters Closed Won
    CT->>DB: insert Follow Up Test Task
  end
  DB->>NF: record-change automation
  NF->>AQ: enqueue after action call
  DB-->>User: save feedback
  Note over AQ: separate async transaction
```

**The third diagram answers: where are synchronous and asynchronous transaction boundaries?**

```mermaid
flowchart LR
  subgraph T1["Transaction 1 — synchronous"]
    U[User gesture / save] --> UI[VF flow or record form]
    UI --> DML[DML in current transaction]
    DML --> B[Before triggers]
    B --> C[Automation and after triggers]
    C --> COMMIT[(Commit)]
  end
  subgraph T2["Transaction 2 — Lead / Opportunity Queueable"]
    EQ[Invocable method] -.->|enqueue| AQ[QueueableSlackCall]
    AQ --> HTTP[HTTP POST]
  end
  COMMIT -.->|job submitted before commit| EQ
  subgraph T3["Package / metadata-dependent"]
    CF[Case Slack flow] --> PA[slackv2 package action]
  end
  COMMIT -.->|package action| PA
  subgraph T4["Tower read"]
    MAP[Aura init] --> CTRL[TowerMapController]
    CTRL --> QRY[SOQL via UtilityClass]
  end
  style T2 fill:#FDEBD0
  style T3 fill:#FDEBD0
  style T4 fill:#D6EAF8
```

## Details

### Entry points and status

| Feature | Source entry | Runtime evidence | Synchronous work | Async/callout |
|---|---|---|---|---|
| New Customer Flow | `pages/FlowPage.page` starts `New_Customer_Flow` | Flow is **Draft**; no active flow definition version | Contact, Account, Opportunity inserts | None declared |
| Quick Account | `pages/Flow_VF_Page.page` starts `Quick_Account` | Flow is **Draft**; no active flow definition version | Account insert | None declared |
| Account creator LWC | `lwc/accountCreator` exposed for App Pages | Uses `lightning-record-form`; no Apex | Salesforce record-form DML for Account | None declared |
| Tower map | Aura `Towermap` component on FlexiPages | `@AuraEnabled` controller is metadata-backed | One Tower__c SOQL read | None |
| Lead Slack | `Lead_Send_to_Slack` record-change flow | Active version 2; flow action in current transaction | Lead record save; Apex call | Queueable HTTP call |
| Opportunity Slack | `Opportunity_Send_to_Slack` record-change flow | Active version 2; flow action in current transaction | Opportunity record save; Apex call | Queueable HTTP call |
| Case Slack | `Send_new_Cases_to_Slack` record-change flow | Active version 1 | Case record save; package action call | Package-dependent async behavior unknown |

### New Customer Flow

The screen gathers First Name, Last Name, Company Name, Opportunity Amount, and Opportunity Stage. Its metadata path is:

1. `Add_account_contact_opp` screen.
2. `Create_contact`: insert Contact with optional First Name and Last Name.
3. `Create_Account`: insert Account named from Company Name.
4. `Create_Opportunity`: insert Opportunity with Amount, Close Date (`CurrentDate + 30`), Name (`Company Name - Last Name`), and Stage.

The Account insert invokes `AddRelatedRecord` in the same save transaction. That trigger queries the Account and its existing Opportunities, and may add a second, default Opportunity named `<Account Name> Opportunity`, Stage `Prospecting`, Close Date one month ahead. Therefore the flow can create the trigger-generated Opportunity plus the explicitly configured flow Opportunity.

### Quick Account

The VF page starts the `Quick_Account` flow. The screen requires Account Name and Phone, then inserts an Account with `Name` and `Phone`. The active-status caveat means the VF page may find no runnable active flow in a deployment unless the flow is activated. Account insert also runs `AddRelatedRecord`, which may create a default Prospecting Opportunity.

### AccountCreator LWC

`accountCreator` renders `lightning-record-form` with `Account.Name`, `AnnualRevenue`, and `Industry`. The record form performs standard Salesforce DML; no Apex controller or explicit Apex call is present. On success it raises `handleSuccessEvent`, but the template listens to `onsuccess={handleSuccess}`, and no `handleSuccess` method exists in the component. The metadata-backed success toast is therefore not guaranteed. The Account save still runs normal Account save automation, including `AddRelatedRecord`.

### Trigger paths

| Trigger | Object/context | Evidence chain | DML/side effect |
|---|---|---|---|
| `RestrictContactByName` | Contact, before insert/update | Loop over `Trigger.New`; if `LastName == 'INVALIDNAME'`, call `addError` | Aborts the Contact DML row/save |
| `ExampleTrigger` | Contact, after insert/delete | Insert: send email for inserted record count; Delete: send email for deleted record count | `Messaging.sendEmail` through `EmailManager` |
| `AddRelatedRecord` | Account, after insert/update | SOQL Account plus child Opportunities; for each Account with zero children, build Opportunity | Bulk insert of collected default Opportunities |
| `ClosedOpportunityTrigger` | Opportunity, after insert/update | Insert Closed Won → Task; update entering Closed Won (`StageName` differs from old) → Task | Bulk insert of `Follow Up Test Task` records |

The `ClosedOpportunityTrigger` sets `WhatId = opp.Id` and subject `Follow Up Test Task`. A task is not created for an update that remains Closed Won, or for an insert that is not Closed Won.

### Account/Opportunity Task creation

- Account insert/update: `AddRelatedRecord` creates an Opportunity only when no related Opportunity is found.
- Opportunity insert/update: `ClosedOpportunityTrigger` creates an associated Task only when the Opportunity enters or starts in `Closed Won`.
- The trigger-generated default Account Opportunity is Stage `Prospecting`, so it does not itself enter `Closed Won`.
- Explicitly creating an Opportunity with Stage `Closed Won` will invoke the Closed Opportunity Task path.

### Invalid-name rejection

A Contact whose `LastName` is exactly `INVALIDNAME` is rejected in the before-trigger phase. The trigger calls `addError`, before the Contact row is committed. The result shown to a UI user is Salesforce's standard DML error presentation; the source does not define a custom toast or redirect. The name comparison is case-sensitive in Apex string comparison for this exact metadata source.

### Slack notification flows

| Flow | Trigger | Action | Queueable/callout |
|---|---|---|---|
| Lead: Send to Slack | Lead, all changes; Status__c equals `New` | `SlackLeadPublisher.postToSlack` | `QueueableSlackCall` HTTP POST |
| Opportunity: Send to Slack | Opportunity, all changes; StageName changed | `SlackOpportunityPublisher.postToSlack` | `QueueableSlackCall` HTTP POST |
| Send new Cases to Slack | Case, all changes; `IsEscalated == true` | `slackv2__invokePostMessage` package action | Package implementation/async behavior not present in source |

Lead Slack passes FirstName, custom Status__c, and Email. The publisher builds JSON and enqueues one Queueable. It has `slackURL = ''`, so the metadata proves an enqueue is attempted but does not prove a successful HTTP call.

Opportunity Slack passes Name and StageName. The publisher accepts an invocable collection but explicitly handles only the first element. It enqueues the literal Slack endpoint into a Queueable; the literal endpoint is sensitive webhook metadata and is intentionally redacted here. The source remote-site setting permits `https://hooks.slack.com`.

Case Slack invokes the installed `slackv2` package action with record ID, a fixed message destination ID, and message `A new case has been escalated in Salesforce.` The package implementation is not in this repository, so its internal HTTP or async behavior is **not found in metadata**.

All three record-change flows declare `flowTransactionModel=CurrentTransaction`; therefore the invocable/package action is requested in the record save transaction. The custom Lead and Opportunity actions enqueue jobs that execute later. The Case package action's own job/callout behavior cannot be confirmed from source.

### Tower map

The Aura component `Towermap` has an init handler. `TowerMapController.getAllTowers()` calls `UtilityClass.queryObjects` with `Tower__c`, fields `Id`, `Name`, `State__r.Name`, latitude, longitude, sort `Name ASC`. The helper converts each row to a Lightning map marker, with latitude/longitude, tower icon, title, and description. If the Apex response has an error state, the callback does not inspect `STATE_ERROR` before reading `getReturnValue()`; the source only defines a successful happy path. This is a synchronous Apex read in one UI transaction, not a callout or async operation.

The Tower location field is a Location field (`Tower_Location__c`) with six-decimal scale.

## Call chain

| Step | Component | Type | Does | SOQL/DML/Callout |
|---|---|---|---:|---|
| 1 | VF page / Flow interview | UI/Flow | Starts named screen flow | No direct DML in page |
| 2 | Screen flow | Flow | Gathers fields and creates records | Contact DML, then Account DML, then Opportunity DML |
| 3 | `RestrictContactByName` | Before trigger | Rejects exact `INVALIDNAME` | No DML before reject; adds error |
| 4 | `AddRelatedRecord` | After trigger | Finds or creates default Opportunity for Account | SOQL child relationships; conditional Opportunity insert |
| 5 | `ClosedOpportunityTrigger` | After trigger | Creates Closed Won Follow Up Task | Conditional Task insert |
| 6 | `ExampleTrigger` | After trigger | Emails insertion/deletion count | `Messaging.sendEmail` |
| 7 | Record-change Flow | Process/Flow | Evaluates Lead, Opportunity, or Case conditions | Invocable/package action |
| 8 | `SlackLeadPublisher` / `SlackOpportunityPublisher` | Invocable Apex | Serializes payload and enqueues | Queueable enqueue; no DML |
| 9 | Queueable execute | Async Apex | Sends HTTP POST | HTTP callout in separate transaction |
| 10 | `lightning-record-form` | LWC/UI | Standard create/update Account | Salesforce DML; no local Apex |
| 11 | `TowerMapController` | Aura Apex | Queries Tower rows | One SOQL via dynamic query utility |

## Error paths

- `INVALIDNAME`: save is blocked by `addError` in the before trigger. No custom UI handling is present.
- New Customer / Quick Account: no explicit flow fault connector is declared. On a screen/record DML failure, standard Flow/VF error behavior is expected; repository metadata does not define a custom error screen or rollback messaging.
- `AddRelatedRecord`: no try/catch or custom exception handling. A SOQL or Opportunity insert failure rolls back the surrounding Account save chain according to Salesforce DML semantics.
- `ClosedOpportunityTrigger`: no try/catch or custom exception handling. Task insert failure can fail/roll back the surrounding Opportunity save depending on the transaction.
- Lead Slack: `slackURL` is empty. Failure or invalid endpoint behavior is not handled; Queueable HTTP execution is not wrapped or retried in source.
- Opportunity Slack: no HTTP status or exception handling. HTTP responses are only debugged.
- Case Slack: package error handling is unknown.
- Tower map: callback should be blocked by the Aura component's map attribute; on Apex error it does not have a state-specific branch.
- `accountCreator`: success toast handler mismatch leaves success behavior unconfirmed. No explicit error handler is defined.

## Risks

- ⚠️ Risk: `New_Customer_Flow` and `Quick_Account` are Draft, so their UI pages do not by themselves prove that active runs exist.
- ⚠️ Risk: `New_Customer_Flow` may create two Opportunities for one Account: the after-insert trigger and the final explicit Flow create.
- ⚠️ Risk: Opportunity/Lead Slack enqueues only from invocable Apex, but bulk invocable methods use the first collection item, so one notification at most is built per invocation.
- ⚠️ Risk: custom Slack Lead endpoint is empty, making its HTTP callout nonfunctional or invalid unless metadata is changed elsewhere.
- ⚠️ Risk: Opportunity Slack contains sensitive webhook configuration in Apex source; it should be rotated and moved to a protected/named credential if this is a real deployment.
- ⚠️ Risk: callouts occur after DML because Queueable execution is separate. Lead/Opportunity HTTP work is therefore not part of the commit transaction and cannot be assumed to make Slack success visible to the UI.
- ⚠️ Risk: Slack flows run `onAllChanges`; broad trigger-type metadata can increase automation frequency.
- ⚠️ Risk: `Messaging.sendEmail` in `ExampleTrigger` is executed in a Contact insert/delete transaction and may consume email limits.
- ⚠️ Risk: no bulk/duplicate guard exists in `ClosedOpportunityTrigger` beyond stage-transition checks.
- ⚠️ Risk: `AddRelatedRecord` queries inside the trigger context once (not in a record loop), but re-running on updates can still insert one default Opportunity if the Account has no child records.
- ⚠️ Risk: trigger recursion should be assessed because `AddRelatedRecord` creates an Opportunity, and `ClosedOpportunityTrigger` can create a Task. Neither trigger updates the triggering Account/Opportunity record.
- ⚠️ Risk: no SOQL/DML loops or callouts after DML are found in the custom synchronous trigger bodies, apart from standard email sending.
- 🧹 Debt: `accountCreator` template/JavaScript success method mismatch.
- 🧹 Debt: `ExampleTrigger` and email recipient address are training/example-style metadata.

## Metadata evidence

- Flow/UI: `force-app/main/default/pages/FlowPage.page`, `force-app/main/default/pages/Flow_VF_Page.page`
- Account and Tower LWC/Aura: `force-app/main/default/lwc/accountCreator`, `force-app/main/default/aura/Towermap`
- Trigger set: `force-app/main/default/triggers/{AddRelatedRecord,ClosedOpportunityTrigger,ExampleTrigger,RestrictContactByName}.trigger`
- Slack custom Apex: `SlackLeadPublisher.cls`, `SlackOpportunityPublisher.cls`
- Slack flows: `Lead_Send_to_Slack.flow-meta.xml`, `Opportunity_Send_to_Slack.flow-meta.xml`, `Send_new_Cases_to_Slack.flow-meta.xml`
- Remote site: `force-app/main/default/remoteSiteSettings/Slack_webhook.remoteSite-meta.xml`
- Tower controller: `TowerMapController.cls`, `UtilityClass.cls`, `Tower__c.object-meta.xml`, `Tower_Location__c.field-meta.xml`

## Related docs

- [Org automation inventory](../automation-inventory/automation-inventory.md)
- [Org index](../org-index.md)

_Generated by sf-technical-flow-doc on 2026-12-14 from main/af966c6._
