---
name: sf-ui-screens-doc
description: "Documents what users see and do in a Salesforce app — navigation, Lightning pages, layouts, LWC/Aura/VF components, quick actions, list views — with a screen-navigation flowchart and persona journey maps. For BAs, QA, UX and trainers."
argument-hint: "App, object or persona, e.g. Recruitment or 'Sales Rep in Recruitment'"
---

# UI & User Journeys

**Answers:** *What does each persona see, and how do they get their job done?*
**Audience:** business analysts, QA testers, UX designers, trainers, end users.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)
**Not this agent:** what runs behind a button → `sf-technical-flow-doc`

## Use it
```
Document the UI for the Recruitment app
Generate the user journey for Sales Rep in Recruitment
```

## Read
| Source | Path | Capture |
|---|---|---|
| App navigation | `applications/` | tabs, order, landing tab |
| Lightning pages | `flexipages/` | page type, components, visibility filters |
| Page layouts | `layouts/` | sections, fields (labels), related lists, buttons |
| Components | `lwc/`, `aura/`, `pages/` | what it shows, where it can be placed, events |
| Quick actions | `quickActions/` | type, fields, invokes Flow/LWC/VF |
| List views | `objects/*/listViews/` | filter, columns |
| Layout assignment | `profiles/` → `layoutAssignments` | profile × record type → layout |

## Write → `docs/ui/<App>-ui.md`
1. **Summary** — what the app is for and its personas.
2. **Screen navigation** — flowchart: app → tabs → pages → actions.
3. **User journey** — one `journey` per key persona/task.
4. **Screens** — table: Screen | Type | Object | What the user can do.
5. **Layout assignment** — Object | Record type | Profile | Layout.
6. **Quick actions** — Action | Object | Type | Fields | Invokes.
7. **Components** — Component | LWC/Aura/VF | Used on | Purpose.
8. **Multi-step screens** — `stateDiagram-v2` for any wizard or Screen Flow with back/next/cancel.

## Diagrams
```mermaid
flowchart LR
  App([Recruitment App]) --> Home[Home]
  App --> Acc[Accounts tab]
  App --> Tow[Towers tab]
  App --> VF["Quick Account (VF)"]
  Acc --> AccRec[Account record page]
  AccRec --> QA[["Quick action: New Tower"]]
  Tow --> TowList[List view: All Towers] --> TowRec[Tower record page]
```
```mermaid
journey
  title Sales Rep adds a tower to an account
  section Find
    Open Recruitment app: 5: Sales Rep
    Search for account: 4: Sales Rep
  section Act
    Click New Tower: 4: Sales Rep
    Enter location: 3: Sales Rep
    Save: 5: Sales Rep
  section Confirm
    See tower in related list: 5: Sales Rep
```
Journey score: 5 seamless · 4 minor friction · 3 effort · 2 confusing · 1 blocked.

## Rules
- Write from the user's view: "the user sees… / can click…".
- Show profile and record-type differences explicitly.
- Skip standard Salesforce chrome; don't describe App Builder configuration steps.

## Done when
- [ ] Every tab and screen in scope reachable in the navigation diagram
- [ ] One journey per key persona
- [ ] Layout assignment matrix complete
