# Business Flows

## Summary

This document explains four user-started Salesforce flows and the Account, Opportunity, and Case approval processes in plain language. The flows help staff enter a new customer setup, create a basic account, collect case review information, or request a workout plan. The approval processes control who can authorize account classification, an unusually high opportunity discount, or a case escalation.

Some processes are currently inactive or incomplete: Quick Account and New Customer Flow are drafts, the Account and Opportunity approval processes are inactive, and the Workout flow calls an action that currently returns no plan. Review Case and the Case Escalation approval process are active.

## Diagrams

### New Customer Flow

The process starts with staff entry and ends after three records are created.

```mermaid
flowchart TD
  A(["Staff starts New Customer Flow"]) --> B["Enter customer and opportunity details"]
  B --> C["Create Contact"]
  C --> D["Create Account"]
  D --> E["Create Opportunity"]
  E --> F(["Setup complete"])
```

**Entry conditions:** The flow must be launched by a user. It has no record trigger or required validation for First Name, Last Name, Company Name, Opportunity Amount, or Opportunity Stage. It is currently a draft.  
**Exit conditions:** The flow finishes after it creates the Contact, Account, and Opportunity. Back or pause controls are allowed, so the process can also be left unfinished before creation.

### Quick Account

The process collects only the minimum details needed to create an Account.

```mermaid
flowchart TD
  A(["Staff starts Quick Account"]) --> B["Enter Account name and phone number"]
  B --> C{"Both required fields entered?"}
  C -- Yes --> D["Create Account"]
  C -- No --> B
  D --> E(["Account created"])
```

**Entry conditions:** The flow must be launched by a user, and both Account name and Phone Number are required. It is currently a draft.  
**Exit conditions:** An Account is created when required fields are supplied. Leaving the screen before Finish or after a back action provides no record creation.

### Review Case

The process gathers CIR information and does not save or update a Case in the displayed metadata.

```mermaid
flowchart TD
  A(["Staff starts Review Case"]) --> B["Enter CIR details"]
  B --> C["Credit note amount"]
  C --> D["Net loss"]
  D --> E["Recovery amount"]
  E --> F["Segregated quantity"]
  F --> G(["Screen complete"])
```

**Entry conditions:** The flow is active and starts at a screen for staff entry. It has no trigger, pre-entry criteria, or required CIR fields.  
**Exit conditions:** The flow exits when the screen is completed or the user cancels/back navigation ends the interaction. Metadata contains no record update or create action, so entered values are not persisted to a Case.

### WorkoutFlow

The process accepts workout preferences, passes them to an action, and currently receives no plan.

```mermaid
flowchart TD
  A(["User starts WorkoutFlow"]) --> B["Enter workout time"]
  B --> C["Enter number of sets"]
  C --> D["Prepare workout details"]
  D --> E["Call workout plan action"]
  E --> F(["Action result returned"])
```

**Entry conditions:** The flow must be started manually. Both workout fields are optional, and no validation or decision branches are defined. It is currently a draft.  
**Exit conditions:** The flow ends after the Get Workout Plan action returns. The current action returns an empty result, and no screen or record change is configured after the call.

### Account approval lifecycle

This shows the intended Account type changes supported by the approval process.

```mermaid
stateDiagram-v2
  [*] --> Prospect : Existing eligible Account
  Prospect --> Pending : Owner submits
  Pending --> Customer : Approver approves
  Pending --> Prospect : Approver rejects
  Customer --> [*]
```

**Entry conditions:** The Account approval process is inactive. When activated, the record must be an Account with Type equal to Prospect and more than 500 employees. Only the Account owner may submit it.  
**Exit conditions:** It exits on final approval with Type changed to Customer, or final rejection with Type changed back to Prospect. Recall is disabled. The record is editable only by administrators during the process.

### Opportunity discount approval lifecycle

This shows the discount status changes after a decision.

```mermaid
stateDiagram-v2
  [*] --> WaitingForDecision : Owner submits
  WaitingForDecision --> Approved : Approver approves
  WaitingForDecision --> NotApproved : Approver rejects
  Approved --> [*]
  NotApproved --> [*]
```

**Entry conditions:** The Opportunity approval process is inactive. When activated, Discount Percent must be greater than 0.4 (0.4 means 40% in the metadata). Only the Opportunity owner may submit it. The approver is ad hoc, meaning the submitter or process configuration must designate the approver; no fixed approver is listed.  
**Exit conditions:** Approval sets Discount Percent Status to Approved and locks the record. Rejection sets it to Not Approved and leaves the record unlocked. Recall is disabled.

### Case Escalation approval

The process asks an assigned user to approve or reject a Case escalation.

```mermaid
flowchart TD
  A(["Case owner submits"]) --> B["Step 1: assigned approver reviews"]
  B --> C{"Approver decision?"}
  C -- Approve --> D["Case finally approved"]
  C -- Reject --> E["Case finally rejected"]
  D --> F(["Approved exit"])
  E --> G(["Rejected exit"])
```

**Entry conditions:** The approval process is active. No entry criteria are defined, so any Case the owner is allowed to submit could enter the process. Only the Case owner may submit, and the approver is the named user.  
**Exit conditions:** The approver's final approval exits the process and locks the Case. Final rejection exits it without a lock and with no field update configured. Recall is disabled.

## Details

### Steps

| Process | Steps |
|---|---|
| New Customer Flow | 1. User enters first name, last name, company name, opportunity amount, and stage. 2. The flow creates a Contact. 3. It creates an Account for the company. 4. It creates an Opportunity linked to the entered setup. 5. The Opportunity close date is 30 days from the flow run date. |
| Quick Account | 1. User enters the required Account name and phone number. 2. The flow creates an Account with those values. |
| Review Case | 1. User opens the active screen. 2. User may enter credit note amount, net loss, recovery amount, and segregated quantity. 3. User finishes or leaves the screen. No save action is configured. |
| WorkoutFlow | 1. User enters optional workout time and number of sets. 2. The flow combines the values in a collection. 3. It calls Get Workout Plan. 4. It receives the action output. |
| Approve New Account | 1. Owner submits an eligible Account. 2. Account Type becomes Pending. 3. The assigned user approves or rejects. 4. Approval sets Customer; rejection sets Prospect. |
| Approve Opportunity Discount | 1. Owner submits an eligible Opportunity. 2. The designated approver approves or rejects. 3. Approval sets Discount Percent Status to Approved; rejection sets it to Not Approved. |
| Case Escalation | 1. Case owner submits the record. 2. The assigned user reviews and responds. 3. Approval is the final approved exit; rejection is the final rejected exit. |

### Business rules

| Rule | Condition | Outcome |
|---|---|---|
| New customer setup | Staff supplies setup details | Create one Contact, one Account, and one Opportunity; use Prospecting as the default opportunity stage and 30 days from today as the close date |
| New customer setup — missing optional fields | Metadata does not mark first name, last name, company name, amount, or stage as required | The flow can attempt creation with blank or default values; it has no decision branch for missing values |
| Quick Account | Account name and phone number are both provided | Create an Account with those two values |
| Quick Account | Either required field is blank | The flow screen prevents Finish from proceeding |
| Review Case | User completes the screen | Entered values remain only as screen values because no create or update action is defined |
| Workout plan | Workout time and number of sets are supplied | Add both values to a collection and call the workout action |
| Workout plan | One or both values are blank | There is no validation or branch; the flow still calls the action with the available collection |
| Account approval entry | Type is Prospect **and** Number of Employees is greater than 500 | Account may enter approval |
| Account approval entry | Type is not Prospect **or** Number of Employees is 500 or fewer | Account does not meet the approval entry criteria |
| Account submission | Owner submits a record that meets entry criteria | Set Type to Pending |
| Account decision — approve | Approver approves | Set Type to Customer; record is not finally locked |
| Account decision — reject | Approver rejects | Set Type to Prospect; record is not finally locked |
| Opportunity approval entry | Discount Percent is greater than 0.4 | Opportunity may enter approval |
| Opportunity approval entry | Discount Percent is 0.4 or less | Opportunity does not meet the approval entry criteria |
| Opportunity decision — approve | Approver approves | Set Discount Percent Status to Approved and finally lock the record |
| Opportunity decision — reject | Approver rejects | Set Discount Percent Status to Not Approved; record is not finally locked |
| Case escalation entry | Owner submits a Case | The record enters Step 1 because no entry criteria are defined |
| Case escalation decision — approve | Approver approves | Approved exit; lock the Case |
| Case escalation decision — reject | Approver rejects | Rejected exit; leave the Case unlocked; make no configured field change |

### Data changes

| Record | What changes | When |
|---|---|---|
| Contact | First Name and Last Name are populated | During New Customer Flow |
| Account | Name is populated | During New Customer Flow |
| Account | Name and Phone are populated | During Quick Account |
| Account | Type changes to Pending, then Customer or Prospect | During submission or the final Account approval decision |
| Opportunity | Amount, close date, Name, and Stage are populated | During New Customer Flow; close date is 30 days after the run date |
| Opportunity | Discount Percent Status becomes Approved or Not Approved | On final approval or rejection |
| Case | No metadata-defined field changes occur in Review Case | At the end of the review screen |
| Case | No metadata-defined field updates occur in the escalation approval result | Final approval only locks the record; final rejection has no field update |

### Notifications and external actions

| Who or what is told | How | When |
|---|---|---|
| Opportunity approver | The configured Opportunity approval email template is used for the process | When the Opportunity approval process routes to its ad hoc approver |
| Account approver | Salesforce approval assignment; no email template is configured in metadata | When an eligible Account enters Step 1 |
| Case escalation approver | Salesforce approval assignment; no email template is configured in metadata | When a Case is submitted to Step 1 |
| Workout action | Salesforce invokes GenerateWorkoutTimer | After the WorkoutFlow collects its values |

## When things go wrong

| Situation | Business effect | Existing alert or recovery |
|---|---|---|
| Required Quick Account fields are missing | No Account is created | Salesforce screen validation prevents completion |
| New Customer Flow encounters a create failure | The flow has no configured fault path | No business alert or retry is defined |
| Review Case values are entered | Values are not saved | No error or notification occurs in the visible metadata |
| Workout action returns no plan | The flow has no output screen or result handling | No fallback or alert is configured |
| Account/Opportunity approval process is submitted while inactive | The process cannot run as configured | _Not found in metadata: no alternate active approval process_ |
| Case approval has no entry criteria | The process can apply to more records than a narrowly scoped process | The owner submission step is the only visible eligibility control |
| Account or Opportunity approver does not respond | Records remain Pending or in waiting status as defined by Salesforce approval processing | No timeout or escalation step is configured |

## Risks

- ⚠️ The New Customer Flow and Quick Account flows are drafts, so users should not expect them to be available in production unless activation is deployed separately.
- ⚠️ The Account and Opportunity approval processes are inactive, so their entry criteria and actions are not currently processing records.
- ⚠️ The Workout flow is a draft and its action currently returns an empty list, so it provides no usable workout plan.
- ⚠️ Review Case has active status but no record create/update, variable storage, or explicit save step.
- 🧹 Neither the flows nor approval processes include configured fault screens or exception notifications. Record creation and action failures may need Salesforce standard error handling only.
- 🧹 The Opportunity approver is ad hoc and no fixed approver is recorded.
- 🧹 Case Escalation has no entry criteria or final field update; it changes the Case lock state but does not mark an escalation field.

## Related docs

- Account, Case, and Opportunity metadata details: `_Related specialist documents would be generated separately for the schema area._`
- Automation outside these processes: `_Related specialist documents would be generated separately for the automation area._`

_Generated by sf-business-flow-doc on 2026-12-14 from branch main at commit af966c6._
