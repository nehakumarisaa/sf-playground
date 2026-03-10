# Salesforce Org Index

## Summary

This source tree contains **24 Lightning apps** (**7 custom** and **17 standard/platform**), **3 site definitions**, **2 installed packages**, **7 flow metadata files**, **4 Apex triggers**, and **68 Apex classes**. Integrations are represented by 7 Remote Site Settings, one read-only OData external data source, source-backed Slack/Telegram/Yelp code paths, and an Account Change Event channel member; no Connected Apps or Named Credentials are defined in source. This is a source-metadata map, not proof of what is deployed or reachable in a live org.

## Diagrams

The context diagram shows the internal and external personas/systems represented by the source; configured endpoints do not imply successful connectivity.

```mermaid
C4Context
  title Org context — users and systems represented in Salesforce metadata
  Person(sales, "Sales / Recruitment user")
  Person(support, "Support user")
  Person_Ext(community, "Community member or guest", "Experience Cloud")
  Person_Ext(visitor, "Public site visitor", "FirstSite")
  System(sf, "Salesforce Org", "Custom apps, sites, Apex and automation")
  System_Ext(slack, "Slack", "Webhook / package paths")
  System_Ext(telegram, "Telegram", "Bot API")
  System_Ext(yelp, "Yelp locator proxy", "Apex callout")
  System_Ext(mobile, "Mobile Devices OData", "Read-only external objects")
  System_Ext(other, "Other configured endpoints", "Google Maps, AWS and ApexDevNet")
  Rel(sales, sf, "Uses custom and standard CRM apps")
  Rel(support, sf, "Uses console and Case workflows")
  Rel(community, sf, "Community access; networks are UnderConstruction")
  Rel(visitor, sf, "Public site access; site metadata is active")
  Rel(sf, slack, "Notification paths are present in source", "Webhook / package")
  Rel(sf, telegram, "Sends messages and receives webhook requests", "HTTPS")
  Rel(sf, yelp, "Searches location data", "HTTPS")
  Rel(sf, mobile, "Reads mobile / plan records", "OData")
  Rel(sf, other, "Remote Site allowlist only; usage not found", "HTTPS")
```

The container diagram groups the org’s deployable surfaces and shared Salesforce services; the package node represents installed-package metadata rather than package source.

```mermaid
C4Container
  title Org containers — apps, sites, packages and shared Salesforce services
  System_Boundary(sf, "Salesforce Org") {
    Container(apps, "Custom Lightning apps (7)", "Lightning Apps", "Desktop, mobile and console experiences")
    Container(sites, "Site definitions (3)", "Experience Cloud / Salesforce Sites", "Cloud Kicks, Community POC and FirstSite")
    Container(packages, "Installed packages (2)", "Managed packages", "Slack v2 and Salesforce.com Apps")
    ContainerQueue(bus, "Salesforce Event Bus", "Change Data Capture", "AccountChangeEvent member on ChangeEvents")
    ContainerDb(db, "Salesforce data", "Standard, custom and external objects", "10 custom objects, 2 external objects, standard objects")
  }
  Rel(apps, db, "Reads and writes through Salesforce UI / automation")
  Rel(sites, db, "Uses Salesforce records under site access rules")
  Rel(packages, db, "Package behavior may read/write org data")
  Rel(apps, bus, "Account change events are represented in metadata")
```

## Details

### Custom apps

The counts below describe app navigation and metadata references. Triggered automation and integrations are primarily object- or org-scoped; where metadata does not assign them to an app, the cell says so rather than implying app ownership. Standard/platform apps are omitted, as required by the documentation convention.

| App | Type | Tabs | Objects | Flows | Triggers | UI | Integrations |
|---|---|---:|---|---:|---|---|---|
| Battle Station Construction | Desktop | 8 | 2 custom tabs: `Battle_Station__c`, `Tower__c` | 2 flow-launch tabs | No app-level assignment | 2 Visualforce tabs | No app-level assignment |
| Bugforce | Console | 16 | 1 custom tab: `Tower__c` | 2 flow-launch tabs | 4 org triggers on Account, Opportunity and Contact | 2 Visualforce tabs | No app-level assignment |
| Component Hubs | Mobile | 1 | 0 | 0 | No app-level assignment | 1 AppPage | No app-level assignment |
| Recruitment | Desktop | 7 | 1 custom tab: `Tower__c` | 2 flow-launch tabs | No app-level assignment | 2 Visualforce tabs | No app-level assignment |
| Relaxation Gauntlet | Desktop | 5 | 1 custom tab: `Tower__c` | 0 | 2 triggers on tabbed Opportunity and Contact objects | No app-specific component | No app-level assignment |
| Service Cloud Console | Console | 7 | 1 custom tab: `Tower__c` | 3 entry points (2 flow tabs, `Review_Case` action) | 2 triggers on tabbed Account and Opportunity objects | 2 Visualforce tabs; 1 flow quick action | Slack automation is object-scoped |
| Suggestion Box | Desktop | 6 | 2 custom tabs: `Suggestion__c`, `Tower__c` | 0 | No app-level assignment | No app-specific component | No app-level assignment |

### Sites

`active` and network `status` are separate metadata values. Guest profile names and deployment reachability were not found in source.

| Site | URL prefix | Guest profile | Status in metadata |
|---|---|---|---|
| Cloud Kicks | `cloudkicks` | _Not found in metadata_ | Site `active=true`; associated network `UnderConstruction` |
| Community POC | _Not found in metadata_ | _Not found in metadata_ | Site `active=true`; associated network `UnderConstruction` |
| FirstSite | _Not found in metadata_ | _Not found in metadata_ | Site `active=true`; no corresponding network metadata found |

### Connected Apps

| Connected App | OAuth scopes |
|---|---|
| _None found in source metadata_ | — |

### Packages

| Package namespace | Version |
|---|---:|
| `slackv2` | 1.73 |
| `sf_com_apps` | 1.7 |

### Standalone automation

These are all 7 flow metadata files. `Workflow` is the metadata process type; the other four are Flow processes. Four Apex triggers are inventoried separately in the automation guide.

| Flow | Type | Status |
|---|---|---|
| `Lead_Send_to_Slack` | Workflow | Active |
| `Opportunity_Send_to_Slack` | Workflow | Active |
| `Send_new_Cases_to_Slack` | Workflow | Active |
| `New_Customer_Flow` | Flow | Draft |
| `Quick_Account` | Flow | Draft |
| `Review_Case` | Flow | Active |
| `WorkoutFlow` | Flow | Draft |

### Integrations

| System / endpoint | Source representation | Scope |
|---|---|---|
| Slack | Remote Site, notification flows, Apex / installed package | Lead, Opportunity and Case paths; source evidence differs by path |
| Telegram | Remote Site, Apex / Aura | Message send and webhook-related code |
| Yelp locator proxy | Remote Site, Apex | Location lookup callout |
| Google Maps | Remote Site | Allowlist only; callout usage not found |
| AWS EC2 | Remote Site | Allowlist only; callout usage not found |
| AWS S3 | Remote Site | Allowlist only; callout usage not found |
| ApexDevNet | Remote Site | Allowlist only; callout usage not found |
| Mobile Devices | Read-only OData external data source | `Phone__x` and `Phone_Plan__x` |
| Account Change Events | `AccountChangeEvent` member on `ChangeEvents` | Event channel metadata; subscriber behavior not found |

**Integration metadata counts:** 7 Remote Site Settings · 0 Named Credentials · 0 Connected Apps · 1 External Data Source · 1 Platform Event channel member.

## Risks

- ⚠️ Two Experience Cloud networks have `UnderConstruction` status even though their site metadata is marked active; confirm intended publication state and guest access before release.
- ⚠️ `New_Customer_Flow`, `Quick_Account`, and `WorkoutFlow` are Draft; do not assume they are deployable/launchable as active flows.
- ⚠️ No Named Credentials or Connected Apps are defined in source. The integration specialist guide identifies authentication, endpoint and data-disclosure risks that require owner review; no credential values are reproduced here.
- ⚠️ The Mobile Devices source is anonymous and read-only; verify that its endpoint and exposed data are appropriate for the org.
- Metadata records configuration, not runtime status. Verify site availability, package authorization, endpoint reachability, and active org settings separately.

## Where to go next

| To document… | Agent | Scope in this repository |
|---|---|---|
| Business process in plain English | `sf-business-flow-doc` | `New_Customer_Flow`, `Quick_Account`, `Review_Case`, `WorkoutFlow`; Account, Case and Opportunity approvals |
| Code path UI → Apex → DB | `sf-technical-flow-doc` | Flow launch tabs, Slack flows, four triggers, Account/Opportunity Task creation, Tower map, account/contact UI paths |
| Objects, fields, relationships | `sf-object-schema-doc` | 10 custom objects, 2 external objects, relevant standard-object extensions |
| Screens and user journeys | `sf-ui-screens-doc` | Seven custom apps; sites Cloud Kicks, Community POC and FirstSite |
| Who can see/edit what | `sf-access-control-doc` | Org sharing plus Account, Case, Project, Resource, Battle Station, Suggestion and community access |
| Apex structure and quality | `sf-apex-architecture-doc` | 68 Apex classes and 4 triggers; Slack/Telegram, Tower map and async/test patterns |
| External systems and events | `sf-integration-doc` | Slack, Telegram, Yelp, Mobile Devices OData, Google Maps, AWS, ApexDevNet, AccountChangeEvent |
| Everything that fires on save | `sf-automation-inventory-doc` | Account, Opportunity, Contact, Lead, Case, Project, Resource and Suggestion automation |
| Environments and release pipeline | `sf-deployment-doc` | `force-app`, API 66.0, `sandbox` target, scratch config, package manifest and CI/CD gaps |

## Related docs

- [Access control](access-control/org-access-control.md)
- [Apex architecture](apex-architecture/apex-architecture.md)
- [Automation inventory](automation-inventory/automation-inventory.md)
- [Business flows](business-flows/business-flows.md)
- [Deployment](deployment/deployment.md)
- [Integrations](integrations/integrations.md)
- [Object schema](object-schema/object-schema.md)
- [Technical flows](technical-flows/org-technical-flows.md)
- [UI screens](ui/ui-screens.md)

_Generated by salesforce-doc-generator on 2026-12-14 from main/af966c6._
