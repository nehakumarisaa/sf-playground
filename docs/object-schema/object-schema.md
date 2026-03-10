# Salesforce Object Schema

## Summary

The metadata contains a mix of custom application objects, Knowledge/Knowledge article objects, a custom metadata type, and two external objects backed by the `Mobile_Devices` external data source. The core application relationships are `Battle_Station__c` to child `Resource__c` and `Account` to child `Tower__c`; `Phone__x` also links indirectly to `User` through `UUID__c`.

The source also contains custom fields and roll-ups on standard objects. `Account.Potential_Value__c` sums `Opportunity.ExpectedRevenue`, and `Account.cb__c` takes the maximum `Opportunity.Amount`; both are roll-up summaries keyed by `Opportunity.AccountId`. Standard-object custom fields, record types, formulas, and validation rules are included below.

## Diagrams

**This diagram answers how the prioritized custom objects and external objects relate to their parents.**

```mermaid
erDiagram
  Account ||--|{ Tower__c : "State__c Master-Detail"
  Battle_Station__c ||--|{ Resource__c : "Battle_Station__c Master-Detail"
  User ||--o{ Phone__x : "UUID__c indirect lookup"
  Battle_Station__c {
    Picklist Project_Status__c
    Picklist Weapons_Status__c
  }
  Resource__c {
    MasterDetail Battle_Station__c
    Number Quantity__c
    Percent Utilization__c
  }
  Tower__c {
    MasterDetail State__c "→ Account"
    Location Tower_Location__c
  }
  Suggestion__c {
    Date Implemented_Date__c
    Formula Number_of_Days_Open__c
    Picklist Status__c
    Picklist Suggestion_Category__c
    Html Suggestion_Description__c
  }
  Camping_Item__c {
    Checkbox Packed__c
    Currency Price__c
    Number Quantity__c
  }
  Expense__c {
    Number Amount__c
    Text Client__c
    Date Date__c
    Checkbox Reimbursed__c
  }
  Project__c {
    Picklist Priority__c
  }
  Workout__c {
    Number Minimum_Set__c
    Number Workout_Time__c
  }
  Survey__c {
    Id Id
  }
  Waypoint__c {
    Id Id
  }
  Phone__x {
    Text Brand__c
    Text ID__c
    Text PhoneNumber__c
    IndirectLookup UUID__c "→ User"
  }
  Phone_Plan__x {
    Number Cost__c
    Number Data_Limit__c
    Text Id__c
    Text Name__c
    Number Text_Limit__c
  }
```

**This diagram answers how the remaining custom metadata and Knowledge objects fit into the org.**

```mermaid
erDiagram
  Country_Code__mdt {
    Text Country_Code__c
  }
  FAQ__kav {
    Text Detail__c
  }
  Knowledge__kav {
    Id Id
  }
```

## Details

## Objects

| Label | API name | Sharing model | Purpose |
|---|---|---|---|
| Battle Station | `Battle_Station__c` | ReadWrite | Tracks battle-station project and weapons status. |
| Resource | `Resource__c` | ControlledByParent | Tracks quantity and utilization for a battle station. |
| Tower | `Tower__c` | ControlledByParent | Associates a geolocated tower with an Account. |
| Suggestion | `Suggestion__c` | ReadWrite | Captures employee suggestions, implementation date, category, and status. |
| Camping Item | `Camping_Item__c` | ReadWrite | Tracks camping inventory packed status, price, and quantity. |
| Expense | `Expense__c` | ReadWrite | Tracks expense amount, client, date, and reimbursement status. |
| Project | `Project__c` | Private | Tracks project priority. |
| Workout | `Workout__c` | ReadWrite | Tracks minimum set and workout time. |
| Survey | `Survey__c` | ReadWrite | Survey object; no custom fields are defined in metadata. |
| Waypoint | `Waypoint__c` | ReadWrite | Waypoint object; no custom fields are defined in metadata. |
| Phone | `Phone__x` | External | External phone records from `phones` via `Mobile_Devices`; deployment is In Development. |
| Phone Plan | `Phone_Plan__x` | External | External phone-plan records from `phone_plans` via `Mobile_Devices`; deployment is In Development. |
| Country Code | `Country_Code__mdt` | Protected false | Custom metadata record type for country-code configuration. |
| FAQ | `FAQ__kav` | Knowledge article | FAQ Knowledge article with detail text. |
| Knowledge | `Knowledge__kav` | Knowledge article | Knowledge article base object; no custom fields are defined in metadata. |

## Fields

### Battle_Station__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Project_Status__c` | Project Status | Picklist | No | Green *(default)*, Yellow, Red, Complete. |
| `Weapons_Status__c` | Weapons Status | Picklist | No | Not Yet Operational *(default)*, Fully Operational. |

### Resource__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Battle_Station__c` | Battle Station | Master-Detail | Implicitly yes | Parent `Battle_Station__c`; relationship name `Resources`. |
| `Quantity__c` | Quantity | Number (18,0) | Yes | Unique: No; External ID: No. |
| `Utilization__c` | Utilization | Percent (18,0) | Yes | Unique and External ID settings: No metadata values. |

### Tower__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `State__c` | State | Master-Detail | Implicitly yes | Parent `Account`; relationship name `Towers`. |
| `Tower_Location__c` | Tower Location | Geolocation (scale 6) | No | Stores the tower latitude/longitude. |

### Suggestion__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Implemented_Date__c` | Implemented Date | Date | No | Must not be future-dated (active validation rule). |
| `Number_of_Days_Open__c` | Number of Days Open | Formula Number (18,0) | No | If no implementation date, today minus record creation date; otherwise implementation date minus record creation date. |
| `Status__c` | Status | Picklist | No | New *(default)*, Under Consideration, In Progress, Implemented. |
| `Suggestion_Category__c` | Suggestion Category | Picklist | No | Customer Service, Employee Services, Facilities/ IT, Kitchen Snacks, Other. |
| `Suggestion_Description__c` | Suggestion Description | Rich Text/HTML (32768) | No | Inline help: “Please enter as much detail - including pictures - around this suggestion so we clearly understand your idea.” |

### Camping_Item__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Packed__c` | Packed | Checkbox | No | Default: false. |
| `Price__c` | Price | Currency (18,2) | Yes | — |
| `Quantity__c` | Quantity | Number (18,0) | Yes | — |

### Expense__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Amount__c` | Amount | Number (18,2) | No | — |
| `Client__c` | Client | Text (50) | No | — |
| `Date__c` | Date | Date | No | — |
| `Reimbursed__c` | Reimbursed | Checkbox | No | Default: false. |

### Project__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Priority__c` | Priority | Picklist | No | High, Medium, Low. |

### Workout__c

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Minimum_Set__c` | Minimum Set | Number (3,0) | No | — |
| `Workout_Time__c` | Workout Time | Number (3,0) | No | — |

### Survey__c

No custom fields are present in metadata.

### Waypoint__c

No custom fields are present in metadata.

### Phone__x

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Brand__c` | Brand | Text (128) | No | External field description: Brand. |
| `ID__c` | ID | Text (128) | No | External field description: ID. |
| `PhoneNumber__c` | PhoneNumber | Text (128) | No | External field description: PhoneNumber. |
| `UUID__c` | UUID | Indirect Lookup | No | Indirect lookup to `User`; relationship name `Phones`. Field description: UUID. |

### Phone_Plan__x

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Cost__c` | Cost | Number (18,0) | No | External field description: Cost. |
| `Data_Limit__c` | Data_Limit | Number (18,0) | No | External field description: Data_Limit. |
| `Id__c` | Id | Text (128) | No | External field description: Id. |
| `Name__c` | Name | Text (128) | No | External field description: Name. |
| `Text_Limit__c` | Text_Limit | Number (18,0) | No | External field description: Text_Limit. |

### Country_Code__mdt

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Country_Code__c` | Country Code | Text (3) | No | Unprotected custom metadata field. |

The custom metadata record `Canada` sets `Country_Code__c` to `CAN`.

### FAQ__kav

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Detail__c` | Detail | Text (100) | No | — |

### Knowledge__kav

No custom fields are present in metadata.

## Relationships

| Field | Child | Parent | Relationship | Delete behaviour | Roll-ups |
|---|---|---|---|---|---|
| `Resource__c.Battle_Station__c` | `Resource__c` | `Battle_Station__c` | Master-Detail | Master-Detail semantics; deleting the battle station removes its child resources. | None |
| `Tower__c.State__c` | `Tower__c` | `Account` | Master-Detail | Master-Detail semantics; deleting the Account removes its child towers. | None |
| `Phone__x.UUID__c` | `Phone__x` | `User` | Indirect Lookup | Delete behavior is not represented in the external-field metadata. | None |
| `Phone__x` / `Phone_Plan__x` | External objects | `Mobile_Devices` | External Data Source | `dataSources/Mobile_Devices.dataSource-meta.xml` defines an OData/ATOM source with no authentication and writes disabled; runtime connectivity and delete behavior are not established by source metadata. | None |

## Custom fields on standard objects

### Account

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Active__c` | Active | Picklist | No | No, Yes. |
| `Area__c` | Area | Text (100) | No | — |
| `CustomerPriority__c` | Customer Priority | Picklist | No | High, Low, Medium. |
| `Graduation_marks_card__c` | Graduation marks card | Rich Text/HTML (32768) | No | — |
| `Match_Billing_Address__c` | Match Billing Address | Checkbox | No | Default false. |
| `Number_of_Contacts__c` | Number of Contacts | Number (18,0) | No | — |
| `NumberofLocations__c` | Number of Locations | Number (3,0) | No | — |
| `Potential_Value__c` | Potential Value | Roll-Up Summary | — | Sum of `Opportunity.ExpectedRevenue`, keyed by `Opportunity.AccountId`. |
| `SLA__c` | SLA | Picklist | No | Gold, Silver, Platinum, Bronze. |
| `UpsellOpportunity__c` | Upsell Opportunity | Picklist | No | Maybe, No, Yes. |
| `cb__c` | cb | Roll-Up Summary | — | Maximum of `Opportunity.Amount`, keyed by `Opportunity.AccountId`. |
| `ck7__c` | ck | Number (18,0) | No | External ID: Yes. |
| `email__c` | email | Email | No | — |
| `gfh__c` | gfh | Picklist | No | 1, 2, 3, 4. |
| `gm__c` | gm | Number (18,0) | No | External ID: Yes. |
| `km__c` | km | Number (18,0) | No | External ID: Yes. |
| `m_nn__c` | m,nn, | Number (18,0) | No | External ID: Yes. |
| `mnk__c` | mnk | Email | No | External ID: Yes. |
| `nv__c` | nv | Picklist | No | a, b, c. |
| `yhgu__c` | yhgu | Text (6) | No | External ID: Yes. |

### Campaign

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Field_1__c` | Field 1 | Text (40) | No | — |

### Case

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Days_Since_Last_Update__c` | Days Since Last Update | Formula Number (18,0) | No | Today minus `Account.LastActivityDate`. History tracking off. |
| `EngineeringReqNumber__c` | Engineering Req Number | Text (12) | No | History tracking off. |
| `PotentialLiability__c` | Potential Liability | Picklist | No | No, Yes; history tracking off. |
| `Product__c` | Product | Picklist | No | GC1040, GC1060, GC3020, GC3040, GC3060, GC5020, GC5040, GC5060, GC1020; history tracking off. |
| `SLAViolation__c` | SLA Violation | Picklist | No | No, Yes; history tracking off. |

### Contact

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Astro_Location__c` | Astro Location | Geolocation (scale 7) | No | — |
| `Languages__c` | Languages | Text (100) | No | — |
| `Level__c` | Level | Picklist | No | Secondary, Tertiary, Primary. |
| `OutletName__c` | OutletName | Text (100) | No | — |
| `Telegram_User_ID__c` | Telegram User ID | Number (18,0) | No | — |

### Lead

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `CurrentGenerators__c` | Current Generator(s) | Text (100) | No | — |
| `NumberofLocations__c` | Number of Locations | Number (3,0) | No | — |
| `Primary__c` | Primary | Picklist | No | No, Yes. |
| `ProductInterest__c` | Product Interest | Picklist | No | GC1000 series, GC5000 series, GC3000 series. |
| `SICCode__c` | SIC Code | Text (15) | No | — |
| `Status__c` | Status | Picklist | No | New, Duplicate, Rejected, Invalid. |

### Opportunity

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `CurrentGenerators__c` | Current Generator(s) | Text (100) | No | — |
| `DeliveryInstallationStatus__c` | Delivery/Installation Status | Picklist | No | In progress, Yet to begin, Completed. |
| `Discount_Percent_Status__c` | Discount Percent Status | Picklist | No | Approved, Not Approved. |
| `Discount_Percent__c` | Discount Percent | Percent (18,0) | No | — |
| `MainCompetitors__c` | Main Competitor(s) | Text (100) | No | — |
| `OrderNumber__c` | Order Number | Text (8) | No | — |
| `TrackingNumber__c` | Tracking Number | Text (12) | No | — |

### User

| API name | Label | Type | Required | Notes |
|---|---|---|---|---|
| `Phone_UUID__c` | Phone UUID | Text (128) | No | Unique: Yes; External ID: Yes. |

## Validation rules

| Object | Rule | Active | Blocks when | Error message |
|---|---|---|---|---|
| `Contact` | `Contact_must_be_in_Account_ZIP_Code` | Yes | Account is populated and the contact mailing postal code differs from the Account shipping postal code. | Error |
| `Resource__c` | `Inspectors_Must_Work_Overtime` | Yes | Name equals `Exhaust Port Inspector` and `Utilization__c` is below 1.5. | Exhaust Port Inspectors must work at least 150%. No coffee breaks! |
| `Suggestion__c` | `Date_in_Range` | Yes | `Implemented_Date__c` is later than today. | The implementation date must be today or in the past, not in the future. |

## Record types

| Object | Record type | Active | Business process | Picklist differences |
|---|---|---|---|---|
| Account | `abc` | Yes | — | Restricts/defines subsets for Account Source, Active, Customer Priority, Industry, Ownership, Rating, SLA, Type, Upsell Opportunity, gfh, and nv. |
| Case | `reported_by_a_customer` | Yes | Issues reported by a customer | Defines Email/Phone/Web Origin, No/Yes Liability/SLA Violation, High/Low/Medium Priority, product and reason lists, and electrical/electronic/mechanical/other/structural types. |
| Case | `reported_by_an_expedition_leader` | Yes | Issues reported by an expedition leader who needs something before, during, or after a trek | Same listed picklist subsets as the customer record type: Origin, Liability, Priority, Product, Reason, SLA Violation, and Type. |
| Contact | `abc` | Yes | — | Restricts/defines Lead Source, Level, and Name values. |
| Idea | `InternalIdeasIdeaRecordType` | Yes | — | No picklist differences are included in metadata. |

No record types are present for the other custom or external objects.

## Lifecycle state diagrams

**This diagram answers how a Suggestion progresses by configured status.**

```mermaid
stateDiagram-v2
  [*] --> New
  New --> UnderConsideration : Submitted
  UnderConsideration --> InProgress : Accepted for work
  InProgress --> Implemented : Work completed
  Implemented --> [*]

  New : New
  UnderConsideration : Under Consideration
  InProgress : In Progress
  Implemented : Implemented
```

The sequence above is a documentation interpretation of the picklist values. The metadata defines no transition rules or automation that restricts movement between statuses.

**This diagram answers how battle-station health and weapons readiness are represented.**

```mermaid
stateDiagram-v2
  state ProjectStatus {
    Green --> Yellow
    Yellow --> Red
    Red --> Complete
  }
  state WeaponsStatus {
    NotYetOperational --> FullyOperational
  }

  Green : Green
  Yellow : Yellow
  Red : Red
  Complete : Complete
  NotYetOperational : Not Yet Operational
  FullyOperational : Fully Operational
```

The metadata defines these values but not explicit transition rules.

**No lifecycle state diagram is required for** `Project__c.Priority__c`, `Lead.Status__c`, or other priority/category picklists because the source metadata does not define lifecycle behavior. There is no configured lifecycle for `Survey__c`, `Waypoint__c`, `Camping_Item__c`, `Expense__c`, `Workout__c`, `Country_Code__mdt`, FAQ/Knowledge articles, or external phone objects.

## Risks

- ⚠️ Risk: Neither external object has source external-datasource metadata under `force-app/main/default/externalDataSources`; delete behavior and connection configuration cannot be confirmed locally.
- ⚠️ Risk: `Tower__c.State__c` and `Resource__c.Battle_Station__c` are Master-Detail relationships, so parent deletion semantics and sharing inheritance follow Salesforce Master-Detail behavior.
- ⚠️ Risk: Formula and roll-up summary metadata should be checked for deployment errors after source retrieval; no formula execution or org-data validation was performed.
- 🧹 Debt: Several custom fields on Account and other standard objects have terse labels or names (for example `cb__c`, `ck7__c`, `gm__c`) and lack descriptions.
- 🧹 Debt: The custom objects `Survey__c`, `Waypoint__c`, and `Knowledge__kav` have no custom fields in source metadata.

## Related docs

- [Automation inventory](../automation-inventory/automation-inventory.md)
- [Access control](../access-control/org-access-control.md)
- Integration: `docs/integration/`
- Business flows: `docs/business-flows/`

_Generated by sf-object-schema on 2026-12-14 from main/af966c6._
