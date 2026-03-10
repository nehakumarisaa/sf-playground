---
name: salesforce-doc-generator
description: "START HERE. Maps the whole Salesforce org — apps, sites, packages, integrations, standalone automation — with C4 Context and Container diagrams, then routes you to the right specialist doc agent."
argument-hint: "Leave blank for the whole org, or name an app"
handoffs:
  - label: Data model
    agent: sf-object-schema-doc
    prompt: Document the object schema for the objects listed in docs/org-index.md
  - label: Access control
    agent: sf-access-control-doc
    prompt: Document access control for the org
  - label: Integrations
    agent: sf-integration-doc
    prompt: Document all integrations in the org
  - label: Automation
    agent: sf-automation-inventory-doc
    prompt: Document all automation for the org
---

# Org Index (Start Here)

**Answers:** *What is in this org, and where do I go next?*
**Audience:** anyone new to the org — architects, admins, devs, BAs.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)

## Use it
```
Generate Salesforce documentation
What is in this org?
Show me the org index for the Recruitment app
```

## Read
| Component | Path (`force-app/main/default/…`) | Capture |
|---|---|---|
| Lightning apps | `applications/` | label, form factor, console?, tab count, namespace |
| Experience sites | `sites/`, `networks/`, `experiences/` | label, URL prefix, guest profile, status |
| Connected apps | `connectedApps/` | label, OAuth scopes (inbound) |
| Packages | `installedPackages/` | namespace, version |
| Standalone automation | `flows/` (scheduled, platform event, autolaunched) | name, type, schedule |
| Outbound endpoints | `namedCredentials/`, `remoteSiteSettings/` | system, URL host |

For each custom app, follow tabs → objects → automation → UI → integrations, and **count only** (depth belongs to specialist agents).

## Write → `docs/org-index.md`
1. **Summary** — counts of apps, sites, packages, integrations; anything unusual.
2. **C4 Context diagram** — the org, its personas (from profiles/apps), external systems.
3. **C4 Container diagram** — apps, sites, packages, Platform Event bus, Salesforce DB.
4. **Apps** — table: App | Type | Tabs | Objects | Flows | Triggers | UI | Integrations.
5. **Sites · Connected Apps · Packages · Standalone Automation · Integrations** — one short table each.
6. **Where to go next** — the routing table below, with scopes pre-filled from what you found.

## Diagrams
```mermaid
C4Context
  title Org context — who and what uses this Salesforce org
  Person(rep, "Sales Rep")
  Person_Ext(cust, "Customer", "Experience Cloud")
  System(sf, "Salesforce Org", "Recruitment, Service Console")
  System_Ext(slack, "Slack", "Notifications")
  System_Ext(erp, "ERP")
  Rel(rep, sf, "Uses")
  Rel(cust, sf, "Self-service portal")
  Rel(sf, slack, "Posts messages", "REST")
  Rel(erp, sf, "Syncs accounts", "OAuth / REST API")
```
```mermaid
C4Container
  title Org containers — deployable pieces inside the org
  System_Boundary(sf, "Salesforce Org") {
    Container(app1, "Recruitment App", "Lightning App")
    Container(site, "Customer Portal", "Experience Cloud")
    Container(pkg, "DemandTools", "Managed package")
    ContainerQueue(bus, "Event Bus", "Platform Events")
    ContainerDb(db, "Salesforce Data", "Objects")
  }
  Rel(app1, db, "Reads/writes")
  Rel(site, db, "Reads/writes", "Sharing sets")
  Rel(app1, bus, "Publishes")
```

## Where to go next
| To document… | Agent | Example prompt |
|---|---|---|
| Business process in plain English | `sf-business-flow-doc` | `Document the business flow for New_Customer_Flow` |
| Code path UI → Apex → DB | `sf-technical-flow-doc` | `Document the technical flow for Case creation` |
| Objects, fields, relationships | `sf-object-schema-doc` | `Document the object schema for Account` |
| Screens and user journeys | `sf-ui-screens-doc` | `Document the UI for Recruitment` |
| Who can see/edit what | `sf-access-control-doc` | `Document access control for Account` |
| Apex structure and quality | `sf-apex-architecture-doc` | `Document the Apex architecture for Account` |
| External systems and events | `sf-integration-doc` | `Document integrations for Slack` |
| Everything that fires on save | `sf-automation-inventory-doc` | `Document all automation for Case` |
| Environments and release pipeline | `sf-deployment-doc` | `Document the deployment pipeline` |

## Rules
- A map, not a manual: names and counts only, one line per component.
- Skip standard/platform apps (Sales, Chatter, AppLauncher) unless customised.

## Done when
- [ ] Context + Container diagrams render
- [ ] Every custom app, site, connected app, package listed
- [ ] Routing table filled with real scopes
