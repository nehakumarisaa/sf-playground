# UI Screens

## Summary

This source-backed UI inventory covers the seven custom Lightning applications, their tabs, the custom and utility FlexiPages, the camping/account/Tower/Telegram components, and the Community POC and Cloud Kicks Experience Cloud login/self-registration paths. The source identifies navigation and screen entry points, but most record-page component placement and runtime profile/layout assignments are not explicit.

## Diagrams

## Screen Navigation

The following diagram answers how users reach the primary custom application screens.

```mermaid
flowchart LR
  App([Custom Apps]) --> Battle[Battle Station Construction]
  App --> Recruit[Recruitment]
  App --> Service[Bugforce]
  App --> Console[Service Cloud Console]
  App --> Suggest[Suggestion Box]
  App --> Relax[Relaxation Gauntlet]
  App --> Hubs[Component Hubs]
  Battle --> BattleRec[Battle Station records]
  Recruit --> Account[Accounts] --> QuickVF[Quick account VF]
  Recruit --> Tower[Towers] --> TowerMap[Tower map component]
  Service --> Case[Cases]
  Console --> ConsoleCase[Cases and Account-linked records]
  Suggest --> SuggestRec[Suggestions]
  Relax --> Opp[Opportunities and Towers]
  Hubs --> Demo[Demo App Home]
  QuickVF --> QuickFlow[Quick Account Flow]
```

## User Journeys

### Sales or recruitment user creates and reviews a record

```mermaid
journey
  title Sales or recruitment user creates an account or tower
  section Find
    Open Recruitment app: 5: Sales User
    Open Accounts or Towers tab: 4: Sales User
  section Act
    Open Quick account VF: 3: Sales User
    Complete Quick Account Flow: 3: Sales User
    Open a Tower record: 4: Sales User
  section Confirm
    Review Tower fields: 4: Sales User
```

### Support agent works a case in a console

```mermaid
journey
  title Support agent works a case
  section Find
    Open Bugforce or Service Cloud Console: 5: Support Agent
    Select a Case tab: 4: Support Agent
  section Act
    Open Account or Case detail: 4: Support Agent
    Run Review Case if available: 3: Support Agent
  section Confirm
    Review or update the related record: 4: Support Agent
```

### Camper records packing items

```mermaid
journey
  title Camper creates and reviews a packing item
  section Enter
    Open the camping screen or component: 3: Camper
  section Add
    Enter camping name: 4: Camper
    Enter quantity and price: 4: Camper
    Mark the item packed: 4: Camper
  section Confirm
    Create the camping item: 4: Camper
    Review it in the item list: 4: Camper
```

### Community guest visits Community POC or Cloud Kicks

```mermaid
journey
  title Guest accesses a community
  section Enter
    Open the Communities landing page: 3: Guest
  section Authenticate
    Open the community login page: 3: Guest
    Request self-registration if enabled: 2: Guest
  section Navigate
    Open Topics navigation: 4: Member
    Return to the community home: 4: Member
```

## Details

## Custom Apps and Tabs

| App | Landing tab | Tabs in metadata |
|---|---|---|
| Battle Station Construction | `Battle_Station__c` | Chatter, Files, Battle Stations, Reports, Dashboards, Quick account VF, New Custom Flow, Towers |
| Bugforce | `standard-home` | Cases, Home, Accounts, Campaigns, Contacts, Contracts, Dashboards, Documents, Leads, Opportunities, Orders, Products, Reports, Quick account VF, New Custom Flow, Towers |
| Component Hubs | Demo App Home tab (no `defaultLandingTab`) | Demo App Home |
| Recruitment | `standard-home` | Forecasting, Dashboards, Accounts, Campaigns, Quick account VF, New Custom Flow, Towers |
| Relaxation Gauntlet | `standard-home` | Opportunities, Products, Contacts, Cases, Towers |
| Service Cloud Console | `standard-home` | Cases, Accounts, Opportunities, Leads, Quick account VF, New Custom Flow, Towers |
| Suggestion Box | `Suggestion__c` | Chatter, Files, Suggestions, Reports, Dashboards, Towers |

`Bugforce` and `Service Cloud Console` are Service Console apps. Bugforce uses full-width list placement and many active console keyboard shortcuts; Service Cloud Console uses auto-refresh detail pages and Account-linked workspace mappings.

## FlexiPages

| FlexiPage | Type | User-visible structure |
|---|---|---|
| Demo App Home | AppPage | Three regions in a header and two-column-left-sidebar template |
| Component Hubs UtilityBar | UtilityBar | Left-aligned utility region with a background-component region |
| Slack Sfdc UtilityBar | UtilityBar | Utility region plus background-component region |
| Contact Search UtilityBar | UtilityBar | Utility region plus background-component region |
| Sales Cloud Mobile UtilityBar | UtilityBar | Utility-item region |
| FlowsApp App Utility Bar | UtilityBar | Utility-item region |
| Policy Center App Utility Bar | UtilityBar | Utility-item region |

No Lightning component is placed in any listed FlexiPage region by metadata; therefore the source does not prove which components appear on the runtime screens.

## Screens and Components

| Screen or component | Type | Object or capability | What the user can do |
|---|---|---|---|
| Demo App Home | FlexiPage / AppPage | App-level page | Navigate within the three-region page; component content is not assigned in metadata |
| Quick account VF | Custom tab → `Flow_VF_Page` | Account, Flow `Quick_Account` | Launch and complete the Quick Account screen flow |
| New Custom Flow | Custom tab → `FlowPage` | Flow `New_Customer_Flow` | Launch the New Customer flow |
| Account Creator | LWC `accountCreator` | Account | Enter Name, Annual Revenue, and Industry; save and see a success toast |
| Contact Creator | LWC `contactCreator` | Contact | Enter first name, last name, and email; save and see a success toast |
| Camping | Aura `campingHeader`, `campingList`, `campingListForm`, `campingListItem` | `Camping_Item__c` | View the Camping header; enter Name, Quantity, Price, and Packed; create and review items |
| Tower map | Aura `Towermap` | Towers | View Lightning map markers for Tower locations |
| Account display/edit | Aura `accDisplay`, `accEdit` | Account | View account details or edit Account Name and save |
| Telegram sender | Aura `TelegramSendMessage` | Telegram message on a record page | Enter a required message up to 140 characters and send it for the current record |
| Community login | Experience Cloud / Visualforce | Login | Enter the community login path; Community POC and Cloud Kicks use Designer page overrides |
| Community self-registration | Visualforce `CommunitiesSelfReg` | Community registration | Enter first name, last name, nickname, email, password, and confirmation |
| Community registration confirmation | Visualforce `CommunitiesSelfRegConfirm` | Community registration | View confirmation and a link to login |
| FirstSite login | Visualforce `SiteLogin` | Public site login | Enter credentials through the Site Login component |
| FirstSite registration | Visualforce `SiteRegister` | Public site registration | Enter username, nickname, email, password, and confirmation |

## Layout Assignment

The profile metadata provides explicit assignments for the following screens. The matrix is representative of the source metadata rather than a complete list of all profiles.

| Object | Record type | Profile | Layout |
|---|---|---|---|
| Account | Default; no record-type override recorded | Many internal and community profiles | `Account-Account Layout` |
| Account | No record-type override recorded | Custom: Sales Profile | `Account-Account (Sales) Layout` |
| Account | No record-type override recorded | Custom: Marketing Profile | `Account-Account (Marketing) Layout` |
| Account | No record-type override recorded | Custom: Support Profile | `Account-Account (Support) Layout` |
| Case | Default; no record-type override recorded | Many internal and community profiles | `Case-Case Layout` |
| Case | No record-type override recorded | Custom Sales/Marketing/Support profiles | Role-specific `Case-Case (*) Layout` |
| Contact | Default; no record-type override recorded | Many internal and community profiles | `Contact-Contact Layout` |
| Contact | No record-type override recorded | Custom Sales/Marketing/Support profiles | Role-specific `Contact-Contact (*) Layout` |
| Tower | Default | Many internal and community profiles | `Tower__c-Tower Layout` |
| Battle Station | Default | Many internal and community profiles | `Battle_Station__c-Battle Station Layout` |
| Camping Item | Default | Many internal and community profiles | `Camping_Item__c-Camping Item Layout` |
| Suggestion | Default | Many internal and community profiles | `Suggestion__c-Suggestion Layout` |

Key layout fields:

- Tower: Name (required), State (required), Tower Location (editable), Currency, Created By, Last Modified By.
- Camping Item: Name (required), Quantity (required), Price (required), Packed, Currency, Owner, Created By, Last Modified By.
- Suggestion: Name (required), Category, Number of Days Open (read-only), Currency, Owner, Status, Implemented Date, Description, activities and history.

⚠️ Runtime layout assignment for app pages, Experience Cloud pages, record pages, and Lightning component placement is not explicit in the source. A profile assignment does not prove that a component is placed on a page or that a tab is visible to a user.

## Quick Actions

| Action | Object | Type | Fields or behavior |
|---|---|---|---|
| New Detailed Account | Account; record type `Account.abc` | Create | Name, Rating, Type; Fax; Type defaults to Prospect |
| Update Account Information | Account | Update | Name, Number of Employees, Rating, Annual Revenue |
| New Suggestion | `Suggestion__c` | Create | Name, Suggestion Category, Suggestion Description |
| Waypoint | `Waypoint__c` | Create | Name |
| Review Case | Case | Screen flow `Review_Case` | Flow-driven fields; no feed item creation |
| Example | Contact | Create | Target object Contact; exact layout fields not defined in metadata |

The repository also contains standard create/update actions for Accounts, Cases, Contacts, Leads, Opportunities, Tasks, Events, Notes, Groups, Email, and related objects.

## Community and Site Screens

### Community POC

The community is active as a site but its Network status is `UnderConstruction`. Internal login is disabled. It allows the Admin and Customer Community User profiles as network members, has a Designer login/home/forgot-password/self-registration override, and navigation exposes Topics. Embedded login is enabled. Guest chatter, direct messages, private messages, guest file access, and reputation are disabled. Self-registration is false in the Network metadata even though `CommunitiesSelfReg` is configured as the site self-registration page.

### Cloud Kicks

The community is active as a site but its Network status is `UnderConstruction`. Internal login is disabled. It allows only Admin as an explicit network member group and exposes Topics in navigation. Reputation and topic suggestion are enabled; guest visibility, guest chatter, direct messages, private messages, guest file access, and up/down voting are disabled. The network has Designer login/home/forgot-password/self-registration overrides and embedded login. Self-registration is false in the Network metadata even though `CommunitiesSelfReg` is configured as the site self-registration page.

## Multi-Step Screens

The only metadata-visible wizard-like screens are the Visualforce interviews `Quick_Account` and `New_Customer_Flow`, plus community login and registration. Back/next/cancel states are not described in the source.

```mermaid
stateDiagram-v2
  [*] --> Entry
  Entry --> QuickAccount: Open Quick account VF
  QuickAccount --> [*]: Flow completion
  Entry --> NewCustomer: Open New Custom Flow
  NewCustomer --> [*]: Flow completion
  Entry --> CommunityLogin: Open community login
  CommunityLogin --> CommunityRegistration: Self-registration available
  CommunityRegistration --> Confirmation: Submit valid registration
  Confirmation --> CommunityLogin: Go to login
```

## Risks

- The Cloud Kicks Network and Community POC Network set `selfRegistration=false`, so the configured `CommunitiesSelfReg` entry path may not be usable to guests.
- Neither Network metadata nor Experience page bundles provide a complete screen list; only Topics navigation is explicit.
- No FlexiPage contains component assignments, and several components declare broad page availability but are not placed by source metadata.
- No explicit layout assignments by app/page or record type are stored for FlexiPages or Experience pages.
- The Demo App Home FlexiPage has regions but no components.
- Community POC and Cloud Kicks status is `UnderConstruction`.
- Runtime access, tab visibility, and profile layout assignment depend on org configuration not fully represented in metadata.

## Related Docs

- Schema and object context: `docs/schema/org-schema.md`
- Technical implementation: `docs/technical-flow/`
- Automation and flows: `docs/automation/`

_Generated by sf-ui-screens on 2026-12-14 from main/af966c6._
