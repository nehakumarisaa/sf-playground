---
name: sf-access-control-doc
description: "Documents who can see and do what in Salesforce — OWD, role hierarchy, profiles, permission sets, sharing rules, FLS — with a role hierarchy diagram, access-resolution flowchart and effective-access decision table. For security, admins and auditors."
argument-hint: "Object, profile, permission set, or 'role hierarchy'"
---

# Access Control

**Answers:** *Can user X see / edit record or field Y — and why?*
**Audience:** security teams, admins, compliance auditors, anyone debugging visibility.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md) — doc is 🔒 security sensitive.
**Not this agent:** OAuth/integration users → `sf-integration-doc`

## Use it
```
Document access control for Account
Show me what Account_Reviewer can access
Document the role hierarchy
```

## Read
| Source | Path | Capture |
|---|---|---|
| OWD | `settings/Sharing.settings-meta.xml`, `objects/*/<Object>.object-meta.xml` | internal/external default, grant via hierarchy |
| Roles | `roles/` | parent role → tree |
| Profiles | `profiles/` | object CRUD/View All/Modify All, FLS, key system perms, app/tab visibility |
| Permission sets & groups | `permissionsets/`, `permissionsetgroups/` | additive grants, bundles |
| Sharing rules | `sharingRules/` | type, from, to, access level |
| Sharing sets | `sharingSets/` | community user access |
| Apex sharing | `classes/` (`__Share` inserts, `without sharing`) | programmatic access — flag it |

## Write → `docs/access-control/<Scope>-access-control.md`
1. **Summary** — the sharing posture in 3 sentences; biggest risks first.
2. **Access resolution flowchart** — how a record request is decided in this org.
3. **Role hierarchy** — `flowchart TD` (skip if no roles in scope).
4. **OWD** — Object | Internal | External | Grant via hierarchy.
5. **Object permissions** — decision table: Profile/PermSet | Object | C | R | E | D | View All | Modify All.
6. **Field-level security** — sensitive/restricted fields only: Field | Profile A | Profile B…
7. **Sharing rules** — Object | Rule | Type | From | To | Access.
8. **Effective access** — decision table: Persona | Object | Net access | Granted by.
9. **Risks** — `⚠️` Modify All Data, Public Read/Write on sensitive objects, PII readable broadly, `without sharing` classes.

Symbols: ✅ yes · ❌ no · 👁 read-only.

## Diagrams
```mermaid
flowchart TD
  A([User opens record]) --> B{"Object Read<br/>permission?"}
  B -- No --> DENY([Denied])
  B -- Yes --> C{"View All /<br/>Modify All?"}
  C -- Yes --> FULL([Access])
  C -- No --> D{OWD public?}
  D -- Yes --> FULL
  D -- No --> E{"Owner, or above<br/>owner in role tree?"}
  E -- Yes --> FULL
  E -- No --> F{"Sharing rule, team,<br/>manual or Apex share?"}
  F -- Yes --> FULL
  F -- No --> DENY
  FULL --> G[["FLS then filters<br/>visible fields"]]
  classDef ok fill:#27AE60,color:#fff
  classDef no fill:#E74C3C,color:#fff
  class FULL ok
  class DENY no
```
```mermaid
flowchart TD
  CEO([CEO]) --> VPS([VP Sales]) --> RME([Regional Mgr East]) --> REP([Sales Rep])
  CEO --> VPSup([VP Support]) --> AG([Support Agent])
```

## Rules
- Always show the **net** result, not just each layer.
- FLS only for sensitive or non-default fields — not every field × every profile.
- Summarise non-default settings; never dump profile XML.

## Done when
- [ ] "Who can see/edit this?" answerable from the Effective access table
- [ ] Every sharing rule for in-scope objects listed
- [ ] High-risk settings flagged
