# Salesforce Automation Inventory

## Summary

This inventory is based only on source metadata under `force-app/main/default` at commit `af966c6` (`main`). It is not an org-export and therefore cannot prove deployed activation, org-level default rule selection, or runtime state that is absent from source. Active means **metadata explicitly marks the item Active/true**; inactive/draft means source marks it otherwise.

| Object | Triggers | Validation rules | Flows (record/standalone) | Workflow rules / field updates | Approvals | Assignment / auto-response / escalation | Duplicate rules |
|---|---:|---:|---:|---:|---:|---:|---:|
| Account | 1 active | 0 | 1 record/creation flow draft, 1 standalone draft | 0 rules; 3 field-update definitions | 1 inactive | 0 / 0 / 0 | 0 |
| Opportunity | 1 active | 0 | 1 active Process Builder-style flow | 0 rules; 2 field-update definitions | 1 inactive | 0 / 0 / 0 | 0 |
| Contact | 2 active | 1 active | 0 | 0 / 0 | 0 | 0 / 0 / 0 | 1 inactive |
| Lead | 0 | 0 | 1 active Process Builder-style flow | 0 / 0 | 0 | 1 active assignment rule set (plus 1 inactive rule); 2 empty metadata files; 0 | 1 inactive |
| Case | 0 | 0 | 1 active PB-style flow; 1 active standalone flow | 1 inactive rule; 1 field-update definition | 1 active | 1 active assignment set; 1 empty auto-response file; 1 active escalation set | 0 |
| Project__c | 0 | 0 | 0 | 0 / 0 | 0 | 0 / 0 / 0 | 0 |
| Resource__c | 0 | 1 active | 0 | 0 / 0 | 0 | 0 / 0 / 0 | 0 |
| Suggestion__c | 0 | 1 active | 0 | 0 / 0 | 0 | 0 / 0 / 0 | 0 |

No active workflow **rules** were found. The workflow files contain only field-update definitions or, for Case, an inactive rule. No record-triggered flow metadata was found for Project__c, Resource__c, or Suggestion__c.

## Diagrams

## Order of execution

For an insert/update, the Salesforce save sequence is:

**1 load → 2 system validation → 3 before-save flows → 4 before triggers → 5 custom validation rules → 6 duplicate rules → 7 save (not committed) → 8 after triggers → 9 assignment rules → 10 auto-response rules → 11 workflow rules → 12 escalation rules → 13 processes/Process Builder → 14 after-save flows → 15 entitlement → 16 roll-up summaries → 17 criteria sharing → 18 commit → 19 post-commit**

The three active process-style flow metadata files use `processType=Workflow` and `TriggerType=onAllChanges`; in modern terminology Salesforce classifies these as processes/after-save automation at canonical step 13. Standalone screen flows have no save trigger and are not placed in the save sequence.

The only active source automation that writes or creates save-time records is listed below.

### Account save sequence

The order question is answered by this Account-specific path.

```mermaid
flowchart TD
  S["Account insert/update"] --> AT["4 · Before or after trigger<br/>AddRelatedRecord: after insert/update"]
  AT --> VR["5 · Validation rules<br/>None found"]
  VR --> DR["6 · Duplicate rules<br/>None found"]
  DR --> AP["8 · After trigger<br/>Create missing Opportunity"]
  AP --> WF["11 · Workflow rules<br/>None active"]
  WF --> AR["Approval: inactive<br/>Account_Type field updates"]
  style AT fill:#4A90D9
  style AR fill:#E74C3C
```

Active `AddRelatedRecord.trigger` runs after insert and after update. If the Account has no related Opportunity, it inserts one named `<Account Name> Opportunity`, with `StageName=Prospecting`, `CloseDate=today+1 month`, and `AccountId`. The Opportunity is a cross-object DML operation and can then execute Opportunity automation.

### Opportunity save sequence

```mermaid
flowchart TD
  S["Opportunity insert/update"] --> AT["8 · After trigger<br/>ClosedOpportunityTrigger"]
  AT --> AP["12–14 · Processes/flow layer"]
  AP --> T["Create Follow Up Task when StageName becomes Closed Won"]
  AP --> PB["Opportunity: Send to Slack on any StageName change"]
  T --> C["19 · Email/async only if called"]
  style AT fill:#4A90D9
  style AP fill:#27AE60
  style PB fill:#27AE60
```

`ClosedOpportunityTrigger` is after insert/after update. It creates a Task only for insert where `StageName=Closed Won`, or update where StageName changed to `Closed Won`. `Opportunity_Send_to_Slack` runs on all changes and calls `SlackOpportunityPublisher` if StageName changed.

### Contact save sequence

```mermaid
flowchart TD
  S["Contact insert/update"] --> BT["4 · Before trigger<br/>RestrictContactByName"]
  BT --> VR["5 · Validation rule<br/>ZIP matches Account shipping ZIP"]
  VR --> DR["6 · Duplicate rule<br/>Inactive cross-object duplicate rule"]
  DR --> AT["8 · After trigger<br/>ExampleTrigger: email"]
  style BT fill:#4A90D9
  style VR fill:#F39C12
  style DR fill:#E74C3C
  style AT fill:#4A90D9
```

`RestrictContactByName` blocks `LastName=INVALIDNAME` at the before-trigger step. `Contact_must_be_in_Account_ZIP_Code` checks Account shipping postal code unless AccountId is blank. `ExampleTrigger` sends email after insert and after delete. The delete email has no insert/update save-step position and is shown post-DML in execution inventory below.

### Lead, Case and inactive automation

Lead has no trigger or validation metadata. The active Lead assignment rule set runs at step 9; `Lead_Send_to_Slack` runs at the process layer (step 13) when `Status__c=New`, calling `SlackLeadPublisher`. Lead duplicate rules are present but inactive. Case assignment (step 9), inactive auto-response metadata, the active Case escalation rule set (step 12), and `Send_new_Cases_to_Slack` (step 13 for `IsEscalated=true`) are the active save-related items.

## Details

## Inventory

### Apex triggers

| Step | Object / trigger | Events | Criteria / writes | Active |
|---|---|---|---|---|
| 4 / 8 | `RestrictContactByName` | Before insert; before update | Rejects `LastName=INVALIDNAME` | Yes |
| 8 | `ExampleTrigger` | After insert; after delete | Sends a synchronous `Messaging.sendEmail` call; insert/delete record count in subject/body | Yes |
| 8 | `AddRelatedRecord` | After insert; after update | Queries related Opportunities; inserts missing Opportunity: Name, StageName, CloseDate, AccountId | Yes |
| 8 | `ClosedOpportunityTrigger` | After insert; after update | Insert Task if StageName Closed Won; update Task if StageName changed to Closed Won | Yes |

`AccountTriggerHandler.cls` exists but is empty and is not invoked by a trigger in source. It is not runtime automation.

### Validation rules

| Step | Object | Name | Events | Criteria | Writes fields | Active |
|---|---|---|---|---|---|---|
| 5 | Contact | `Contact_must_be_in_Account_ZIP_Code` | Insert/update metadata-driven | AccountId is present and MailingPostalCode differs from Account.ShippingPostalCode | None | Yes |
| 5 | Resource__c | `Inspectors_Must_Work_Overtime` | Insert/update metadata-driven | Name equals Exhaust Port Inspector and Utilization__c `< 1.5` | None | Yes |
| 5 | Suggestion__c | `Date_in_Range` | Insert/update metadata-driven | Implemented_Date__c is after today | None | Yes |

### Flows

| Step | Object / scope | Tool name | Events / launch | Criteria | Writes fields / external action | Active |
|---|---|---|---|---|---|---|
| 13 | Lead | `Lead_Send_to_Slack` | Process-style, on all changes | `Status__c=New` | Calls `SlackLeadPublisher` Apex | Yes |
| 13 | Opportunity | `Opportunity_Send_to_Slack` | Process-style, on all changes | Existing record and StageName changed | Calls `SlackOpportunityPublisher` Apex | Yes |
| 13 | Case | `Send_new_Cases_to_Slack` | Process-style, on all changes | `IsEscalated=true` | Calls `slackv2__invokePostMessage` Apex action | Yes |
| — | Quick Account / standalone | `Quick_Account` | Screen launch; no object trigger | User input | Creates Account Name and Phone | Draft |
| — | New Customer / standalone | `New_Customer_Flow` | Screen launch; no object trigger | User input | Creates Account, Contact, and Opportunity; close date today+30 | Draft |
| — | Case / standalone | `Review_Case` | Screen launch; no object trigger | User input | Collects CIR, Net loss, recovery and segregated fields; no record update/create found | Active |
| — | Standalone | `WorkoutFlow` | Screen launch; no object trigger | User input: Workout Time and Number of Set | Calls `GenerateWorkoutTimer` Apex; stores collection values | Draft |

The source defines no scheduled flow, before-save flow, or after-save record-triggered Flow element for the eight requested objects. The three process-style items use the `processType=Workflow` format and cannot be assumed to retain an on-save deployment mode from source alone.

### Workflow and approval automation

| Step | Object | Name | Event / criteria | Action / writes | Active |
|---|---|---|---|---|---|
| 11 | Case | `Case Escalate on High Priority` | Insert or update; Status != Closed AND Priority=High | Field-update `Set_Case_to_Escalated` (`IsEscalated=true`) and task `Follow_Up_on_Escalated_Case` | No |
| 11 | Account | Workflow field updates only | No workflow rule found in source | Type→Customer, Pending, or Prospect | Definitions exist; rule status unknown |
| 11 | Opportunity | Workflow field updates only | No workflow rule found in source | `Discount_Percent_Status__c=Approved/Not Approved` | Definitions exist; rule status unknown |
| Approval | Account | `Approve New Account` | Entry: Type=Prospect AND NumberOfEmployees>500 | Submit sets Type Pending; approval sets Customer; rejection sets Prospect | Inactive |
| Approval | Opportunity | `Approve Opportunity Discount` | Entry: Discount_Percent__c>0.4 | Approval sets status Approved; rejection sets Not Approved | Inactive |
| Approval | Case | `Case Escalation` | No entry criteria found | Step 1 assigned to user; final approval/rejection lock AdminOnly editability | Active |

No workflow rule is found for Account or Opportunity. Only reusable field-update definitions are present.

### Assignment, response and escalation

| Step | Object | Name | Criteria | Action | Active |
|---|---|---|---|---|---|
| 9 | Lead | Assignment `Standard` | Country is US; or country is not US | Assign owner to configured user | Yes |
| 9 | Lead | Assignment `hjh` | No entries found | No action details found | No |
| 9 | Case | Assignment `Standard` | Account country/SLA/type combinations | Assign matching cases to configured user | Yes |
| 10 | Case | Auto-response metadata | File is empty | _No rules found in metadata_ | No rules |
| 10 | Lead | Auto-response metadata | File is empty | _No rules found in metadata_ | No rules |
| 12 | Case | Escalation `Standard` | Account country/SLA and Case Priority | Reassign and notify configured user at 120–1440 minutes | Yes |

Case escalation entries use Case Business Hours and start at Case creation. The source supplies combinations for US/non-US and Platinum/Gold/Silver/Bronze; see `escalationRules/Case.escalationRules-meta.xml` for the complete entry list.

### Duplicate rules

| Step | Object | Name | Matches / operation | Action | Active |
|---|---|---|---|---|---|
| 6 | Contact | `Standard Rule for Explorers with Duplicate Leads` | Standard Lead match rule v1.0; Contact↔Lead field mapping | Alert/report; sharing rules enforced | No |
| 6 | Lead | `Standard Rule for Leads with Duplicate Explorers` | Standard Contact match rule v1.1; Lead↔Contact field mapping | Alert/report; sharing rules enforced | No |

## Conflicts and field overlap

| Field / issue | Automation A (step) | Automation B (step) | Who wins / runtime | Fix |
|---|---|---|---|---|
| Account `Type` | Approve New Account submission/action writes Pending; final approval writes Customer; rejection writes Prospect (inactive) | Workflow field-update definitions `Type_to_*` exist, but no rule invokes them in source | No active overlap found in source | Activate or remove orphan definitions; define one documented owner for Type |
| Opportunity `Discount_Percent_Status__c` | Approve Opportunity Discount approval action writes Approved or Not Approved (inactive) | Workflow field-update definitions for Approved/Not Approved exist, but no workflow rule found | No active overlap found in source | Add or remove workflow rule explicitly; avoid duplicate update actions |
| Case `IsEscalated` | Inactive workflow rule would set true and create follow-up task (step 11) | `Send_new_Cases_to_Slack` observes true and sends Slack (step 13) | Workflow is inactive, so Slack flow wins only when another mechanism sets true, including approval/escalation | If activating workflow, keep escalation and Slack criteria mutually documented |
| Case owner | Assignment rule set assigns owner (step 9) | Escalation rule reassigns owner after timer (step 12) | Escalation winner later, subject to Business Hours and rule entry | Test SLA and reassignment combinations; confirm active owner automation |
| Case record lock | `Case Escalation` approval can lock final approval record | Post-approval automation could attempt to edit the record | Salesforce lock/approval behavior applies; source action details do not show bypass | Remove or reorder competing field updates during approval; test final-lock behavior |
| Contact `LastName` | Before trigger rejects INVALIDNAME (step 4) | Validation rule checks ZIP (step 5), not LastName | Before trigger can block before validation; no field overlap | Consolidate in validation or trigger only |
| Contact ZIP | `Contact_must_be_in_Account_ZIP_Code` validates MailingPostalCode vs shipping ZIP | No cross-object duplicate rule active | Validation wins as a source-side blocker | No conflict found |
| Opportunity StageName | `ClosedOpportunityTrigger` creates Task on changed/inserted Closed Won | `Opportunity_Send_to_Slack` calls Slack on any StageName change | Both can run; they affect different targets (Task vs external call); source order: after trigger step 8, process step 13 | Define bulk-safe external-call policy; process and trigger are not field overwrites |
| Account creates Opportunity | `AddRelatedRecord` inserts Opportunity for Account without one (step 8) | Opportunity trigger creates Task only if new Opportunity StageName=Closed Won | No direct conflict: generated stage Prospecting prevents current Task | Keep no-Opportunity test and add recursion/volume coverage |
| Lead duplicate matching | Lead duplicate rule vs Contact duplicate rule are both inactive | No active duplicate action found | Neither blocks or alerts in source-active state | Confirm org deployment before relying on duplicate prevention |
| External calls | Lead and Opportunity active process-style flows call Apex | Case active process-style flow calls a Slack apex action | Each external call occurs at process/step 13; synchronous governor behavior depends on class/action implementation | Move to async Platform Events/Queueable if volume or callout limits are a risk |

⚠️ **Record-triggered uncertainty:** source process-style metadata is Active, but it is not possible from source alone to prove it remains deployed and active in a particular org, or whether org-level managed-package override/runtime mode differs.

⚠️ **Email:** `ExampleTrigger` calls `Messaging.sendEmail` directly from an after trigger. This is a synchronous email operation at save time and can affect Apex limits.

## Cross-object impact

| Source | Impact | Notes |
|---|---|---|
| Account | Insert/update creates Opportunity through `AddRelatedRecord` | Opportunity insert can then run `ClosedOpportunityTrigger`; no Closed Won stage on generated opportunity |
| Opportunity | Closed Won creates Task | Task automation is not present in source |
| Opportunity | Stage change calls Slack Apex | External action; no record field write is visible in metadata |
| Lead | Status__c New calls Slack Apex | Assignment rule may set Owner before step 13; process accesses current Lead |
| Case | IsEscalated calls Slack Apex | Assignment, escalation and approval automation may change owner/lock state |
| Contact | Insert sends email; delete sends email | Cross-object DML/record action none; email is external |

No cross-object automation was found for Project__c, Resource__c, or Suggestion__c.

## Missing metadata / cannot prove absent

The source has no matching metadata for the following, and absence of files does not prove absence in an installed package or a destination org:

- Project__c triggers, flows, workflow rules, validation rules, approvals, assignment/response/escalation rules and duplicate rules.
- Resource__c triggers, flows, workflow rules, approvals, assignment/response/escalation rules and duplicate rules.
- Suggestion__c triggers, flows, workflow rules, approvals, assignment/response/escalation rules and duplicate rules.
- Account validation, Lead/Opportunity/Case trigger metadata for objects not listed above.
- Workflow rules for Account and Opportunity.
- Auto-response rules for Lead and Case: metadata files exist but contain no rule entries.
- Entitlement rules, criteria-based sharing, and roll-up summary metadata were not found in the requested source inventory.
- Apex trigger order among same-object triggers cannot be inferred from source; Salesforce does not guarantee metadata file order.

## Migration candidates

🧹 Case workflow rule `Case Escalate on High Priority` is inactive and should not be migrated unless the business process is required. It is a legacy migration candidate if re-enabled.

🧹 Account and Opportunity files contain only workflow field-update definitions. If corresponding workflow rules exist in a deployed org, they are missing from source and must be retrieved before migration.

🧹 The three `processType=Workflow` files are legacy process-style automation: `Lead_Send_to_Slack`, `Opportunity_Send_to_Slack`, and `Send_new_Cases_to_Slack`. They should be maintained or migrated to record-triggered flows with explicit entry conditions and async callout handling.

No workflow or Process Builder metadata was found for Project__c, Resource__c or Suggestion__c.

## Inactive or draft inventory

| Object / scope | Tool | Name | Status |
|---|---|---|---|
| Account | Approval | `Approve New Account` | Inactive |
| Account | Standalone Flow | `Quick_Account` | Draft |
| Account/Contact/Opportunity | Standalone Flow | `New_Customer_Flow` | Draft |
| Standalone | Flow | `WorkoutFlow` | Draft |
| Opportunity | Approval | `Approve Opportunity Discount` | Inactive |
| Lead | Duplicate rule | `Standard Rule for Leads with Duplicate Explorers` | Inactive |
| Lead | Assignment rule | `hjh` | Inactive |
| Contact | Duplicate rule | `Standard Rule for Explorers with Duplicate Leads` | Inactive |
| Case | Workflow rule | `Case Escalate on High Priority` | Inactive |

## Risks

- ⚠️ Three source-active process-style flows invoke Slack-related Apex/package behavior; the source inventory cannot prove endpoint authorization, delivery, or deployed activation.
- ⚠️ `New_Customer_Flow`, `Quick_Account`, and `WorkoutFlow` are Draft; do not treat their definitions as active user paths without checking the target org.
- 🧹 Account and Opportunity approvals are inactive, and workflow field-update definitions exist without active workflow rules invoking them.

## Related docs

- [Org index](../org-index.md)
- [Apex architecture](../apex-architecture/apex-architecture.md) — class and trigger implementation details.
- [Object schema](../object-schema/object-schema.md) — object, field and relationship metadata.

_Generated by sf-automation-inventory-doc on 2026-12-14 from main/af966c6._
