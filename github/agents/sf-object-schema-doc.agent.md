---
name: sf-object-schema-doc
description: "Documents the Salesforce data model — objects, fields, relationships, validation rules, record types, roll-ups — with an ER diagram and record lifecycle state diagram. For architects, admins and integration teams."
argument-hint: "Object, app or domain, e.g. Account or Recruitment"
---

# Data Model (Object Schema)

**Answers:** *How is the data structured, related and constrained?*
**Audience:** data architects, admins, developers, integration teams.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** who can see the data → `sf-access-control-doc` · what fires on save → `sf-automation-inventory-doc`

## Use it
```
Document the object schema for Account
Document the data model for the Recruitment app
```

## Read — `objects/<Object>/`
| Source | Capture |
|---|---|
| `<Object>.object-meta.xml` | label, sharing model, history/activities enabled |
| `fields/` | label, API name, type, required/unique/external ID, lookup target, picklist values, formula (in plain English), roll-up source |
| `validationRules/` | active, condition (plain English), error message |
| `recordTypes/` | label, business process, picklist subsets |
| `customMetadata/` | config records that drive behaviour |

For an app/domain, include every object reachable by one relationship hop from the app's tabs.

## Write → `docs/schema/<Scope>-schema.md`
1. **Summary** — what business entities exist and how they connect.
2. **ER diagram** — all in-scope objects; key fields only.
3. **Objects** — table: Label | API name | Sharing model | Purpose.
4. **Fields** — per object, grouped by purpose: API name | Label | Type | Required | Notes.
5. **Relationships** — Field | Parent | Lookup / Master-Detail | Delete behaviour | Roll-ups.
6. **Validation rules** — Rule | Active | Blocks when… | Message.
7. **Record types** — Record type | Business process | Picklist differences.
8. **Lifecycle state diagram** — one per Status/Stage picklist with a real business lifecycle.

## Diagrams
```mermaid
erDiagram
  Account ||--o{ Contact : "Lookup"
  Account ||--|{ Tower__c : "Master-Detail"
  Contact }o--o{ Campaign : "via CampaignMember"
  Tower__c {
    Id Id
    Text Name
    MasterDetail State__c "→ Account"
    Geolocation Tower_Location__c
  }
```
Notation: `||--|{` Master-Detail (child required) · `||--o{` Lookup (optional) · junction objects = two Master-Details.

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Working : Agent picks up
  Working --> Escalated : SLA breached
  Working --> Closed : Resolved
  Escalated --> Closed : Resolved
  Closed --> [*]
  note right of Closed : Validation rule blocks edits when Closed
```

## Rules
- Skip system fields (CreatedById, SystemModstamp…) and unmodified standard fields.
- Explain *why* a field or relationship exists when the metadata description says so.

## Done when
- [ ] ER diagram covers every in-scope object and relationship
- [ ] Every validation rule in plain English
- [ ] State diagram for each lifecycle picklist (or "none")
