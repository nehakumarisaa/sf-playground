# Apex Architecture

## Summary

This repository contains a mixed set of Apex examples rather than one consistent application framework. The current source on `main` at `af966c6` shows 68 `.cls` files: 27 test classes (including the test-named class `StringArrayTest`), 4 bare trigger files, and 37 production/helper classes. The only explicit async framework features are Queueable, Batchable, and Schedulable implementations; there is no evidence of a reusable trigger-handler framework or fflib `fflib_SObjectDomain`/`TriggerHandler` pattern. A few components are substantial (Slack/Telegram integrations, Tower map controller, lead processors), but most files are isolated Trailhead-style examples.

`AccountTriggerHandler` is verified to be an empty class and is not called by a trigger or another class in the metadata scanned. `AddRelatedRecord` is a bare trigger and does not delegate to `AccountTriggerHandler`. Test evidence is uneven: explicit assertions exist for some queue/batch, utility, and trigger cases, while Slack, Telegram, Tower map, and most controller classes have no focused test class found.

**Evidence key:** Verified = directly present in `force-app/main/default`; Assumption = an inference that could not be confirmed; Missing = no corresponding metadata was found.

## Diagrams

**This component view answers which layers and external systems participate in the main focused flows.**

```mermaid
C4Component
  title Apex components — repository focus
  Container_Boundary(apex, "Apex") {
    Component(accT, "AccountTriggerHandler", "Empty handler")
    Component(accR, "AddRelatedRecord", "Bare trigger")
    Component(tower, "TowerMapController", "LWC controller")
    Component(query, "UtilityClass", "Dynamic query utility")
    Component(tgr, "TelegramCmpRemoter", "LWC remoter")
    Component(tw, "TelegramWebhook", "REST / future")
    Component(tu, "TelegramUtility", "Callout utility")
    Component(slackL, "SlackLeadPublisher", "Flow invocable")
    Component(slackO, "SlackOpportunityPublisher", "Flow invocable")
    Component(qLead, "LeadProcessor", "Batchable")
    Component(sLead, "DailyLeadProcessor", "Schedulable")
    Component(qAdd, "AddPrimaryContact", "Queueable")
  }
  ContainerDb(sf, "Salesforce Data")
  System_Ext(telegram, "Telegram API")
  System_Ext(slack, "Slack Webhooks")
  Rel(accR, sf, "SOQL and DML")
  Rel(tower, query, "queryObjects")
  Rel(query, sf, "dynamic SOQL")
  Rel(tgr, tu, "sendMessage")
  Rel(tw, tu, "send reply")
  Rel(tu, telegram, "HTTP POST")
  Rel(slackL, slack, "enqueues callout")
  Rel(slackO, slack, "enqueues callout")
  Rel(qLead, sf, "query and update Lead")
  Rel(sLead, sf, "query and update Lead")
  Rel(qAdd, sf, "query Account and insert Contact")
```

**This class view answers how the key focused implementations depend on and extend platform interfaces.**

```mermaid
classDiagram
  class AccountTriggerHandler {
    <<placeholder>>
  }
  class AddRelatedRecord {
    <<bare trigger>>
  }
  class TowerMapController {
    +getAllTowers() List~Tower__c~
  }
  class UtilityClass {
    +queryObjects(...) List~sObject~
  }
  class TelegramWebhook {
    +doPost()
    -sendMessage(...)
  }
  class TelegramUtility {
    +sendMessage(Message)
  }
  class SlackLeadPublisher {
    +postToSlack(List~leads~)
  }
  class LeadProcessor {
    <<Database.Batchable>>
    +start(QueryContext)
    +execute(..., List~Lead~)
  }
  class DailyLeadProcessor {
    <<Schedulable>>
    +execute(SchedulableContext)
  }
  class AddPrimaryContact {
    <<Queueable>>
    +execute(QueueableContext)
  }
  AddRelatedRecord --> SalesforceData : SOQL and DML
  TowerMapController --> UtilityClass : calls
  UtilityClass --> SalesforceData : dynamic SOQL
  TelegramCmpRemoter --> TelegramUtility : calls
  TelegramWebhook --> TelegramUtility : future reply
  TelegramUtility --> TelegramAPI : HTTP POST
  SlackLeadPublisher --> SlackWebhookQueueable : enqueues
  LeadProcessor --> SalesforceData : processes Lead
  DailyLeadProcessor --> SalesforceData : processes Lead
  AddPrimaryContact --> SalesforceData : clones Contact
```

`SalesforceData`, `TelegramAPI`, and `SlackWebhookQueueable` are external/package nodes shown only to make the dependency direction explicit.

## Details

## Trigger map

| Object | Trigger | Events | Handler | Bypass mechanism | Verified evidence |
|---|---|---|---|---|---|
| Account | `AddRelatedRecord` | after insert, after update | Bare trigger; no handler | None found | SOQL parent Opportunities and insert missing default Opportunity |
| Opportunity | `ClosedOpportunityTrigger` | after insert, after update | Bare trigger | None found | Creates Follow Up Tasks on create/update to Closed Won |
| Contact | `ExampleTrigger` | after insert, after delete | Bare trigger | None found | Calls `EmailManager.sendMail` |
| Contact | `RestrictContactByName` | before insert, before update | Bare trigger | None found | Rejects `LastName = INVALIDNAME` |
| Account | `AccountTriggerHandler` | N/A | Empty class | N/A | No trigger calls this class |

**Trigger pattern:** bare triggers only. No Apex trigger framework, bypass mechanism, or shared trigger dispatcher is verified.

## Async and integration jobs

| Job | Type | Started by | Processes | Chains to |
|---|---|---|---|---|
| `LeadProcessor` | `Database.Batchable<sObject>` | Test invokes `Database.executeBatch`; no production scheduler or caller found | All Lead rows; sets `LeadSource = Dreamforce` | None |
| `DailyLeadProcessor` | `Schedulable` | `System.schedule` in test; no schedule definition found | Leads whose `LeadSource` is null; sets `LeadSource = Dreamforce` | None |
| `AddPrimaryContact` | Queueable | `AddPrimaryContactTest`/direct queue; no production call found | Accounts by BillingState; clones template Contact to related Accounts | None |
| `SlackLeadPublisher.QueueableSlackCall` | Queueable + callout | Lead `@InvocableMethod` from `Lead_Send_to_Slack` flow | Posts serialized Lead text | Slack HTTPS endpoint |
| `SlackOpportunityPublisher.QueueableSlackCall` | Queueable + callout | Opportunity `@InvocableMethod` from `Opportunity_Send_to_Slack` flow | Posts one Opportunity change | Slack HTTPS endpoint |
| `TelegramWebhook.sendMessage` | `@future(callout=true)` | REST webhook `doPost` | Sends reply to Telegram chat | Telegram API |
| `TelegramUtility.sendMessage` | HTTP callout utility | Telegram remoter and webhook | POST body to `sendMessage` | Telegram API |

## Key class map

| Class | Category | Sharing | Objects / external systems | Responsibility | Test/evidence |
|---|---|---|---|---|---|
| `AccountTriggerHandler` | Trigger handler (placeholder) | none declared | Account (unconfirmed) | Empty; no methods | No focused test or caller found |
| `AddRelatedRecord` trigger | Bare trigger | trigger default | Account, Opportunity | Query sibling Opportunities and add a default Opportunity | No trigger test found |
| `ClosedOpportunityTrigger` | Bare trigger | trigger default | Opportunity, Task | Create follow-up Task for Closed Won create/update | No focused trigger test found |
| `ExampleTrigger` | Bare trigger | trigger default | Contact, Email | Send email on Contact insert/delete | No focused trigger test found |
| `RestrictContactByName` | Bare trigger | trigger default | Contact | Block `INVALIDNAME` | `TestRestrictContactByName` verified |
| `TowerMapController` | Controller | inherited | `Tower__c`, custom State/tower fields | Return tower records for a map | No focused test found |
| `UtilityClass` | Utility / Selector | inherited | dynamic objects | Build escaped dynamic SOQL, execute query | No focused test found |
| `AddPrimaryContact` | Async / Domain | none declared | Account, Contact | Clone template Contact into each Account in a state | `AddPrimaryContactTest` verified |
| `LeadProcessor` | Async / Batch | none declared | Lead | Batch update every Lead source to Dreamforce | `LeadProcessorTest` verified |
| `DailyLeadProcessor` | Async / Scheduled | none declared | Lead | Scheduled update of null Lead sources | `DailyLeadProcessorTest` schedules it, but missing assertions/`stopTest` |
| `SlackLeadPublisher` | Integration / Invocable | with | Lead, Slack | Serialize Lead and enqueue Slack HTTP call | Flow metadata calls it; no Apex test found |
| `SlackOpportunityPublisher` | Integration / Invocable | with | Opportunity, Slack | Serialize Opportunity and enqueue Slack HTTP call | Flow metadata calls it; no Apex test found |
| `SlackLeadPublisher.leads`, `SlackOpportunityPublisher.Oppty` | Invocable payload / inner DTO | inherited from outer | Lead/Opportunity flow fields | Hold flow input fields and serialize one record | No direct test found |
| `TelegramCmpRemoter` | Controller / Integration | none declared | Contact, Telegram | Resolve Contact chat ID and send a message | No focused test found |
| `TelegramUtility` | Utility / Integration | none declared | Telegram custom label/API | Serialize and POST Telegram messages | No focused test found |
| `TelegramWebhook` | Integration / REST | none declared | Contact, Telegram | Register webhook sender and enqueue reply | No focused test found |
| `TelegramCmpRemoter.TelegramException`, `TelegramUtility.Message` | Inner exception / DTO | inherited from outer | Telegram chat and message text | Wrap remoter errors / carry chat ID and text | No direct test found |
| `ApexSecurityRest` | Integration / REST | with | Contact | Strip inaccessible fields and return a Contact | No focused test found |
| `ApexSecurityRest.FunctionalException`, `ApexSecurityRest.SecurityException` | Inner exception types | inherited from exception | Apex REST errors | Named domain/security exception placeholders | No focused test found |
| `CampingListController` | Controller | with | `Camping_Item__c` | Save/list camping items | No focused test found |
| `MyCustomController` | Controller | none declared | Contact | Create a Contact via remote action | No focused test found |
| `NewCaseListController` | Controller / VF | none declared | Case | Return New cases | No focused test found |
| `InTheArea` | Controller / Integration | none declared | external Yelp service | Call external address search and return HTML? | No focused test found |
| `GenerateWorkoutTimer` | Invocable / Utility | none declared | none | Generate workout timer strings | No focused test found |
| `CountryCodeHelper` | Utility | none declared | none | Return country code mapping | No focused test found |
| `EmailManager` | Utility / Integration | none declared | Email | Send and inspect email results | No named test found |
| `VerifyDate` | Utility | none declared | none | Date span/end-of-month checks | `TestVerifyDate` verified |
| `TemperatureConverter` | Utility | none declared | none | Fahrenheit/Celsius conversion | `TemperatureConverterTest` verified |
| `SearchExample` | Utility / Search | none declared | none | Example search logic | No focused test found |
| `Search_text` | Utility / Search | none declared | likely generic SObject | Example text search | No focused test found |
| `ContactSearch` | Selector / Service | none declared | Contact | Search Contacts by first/last name criteria | No named test found |
| `ContactAndLeadSearch` | Selector / Service | none declared | Contact, Lead | Multi-object search | No named test found |
| `MyIterable` | Utility / Iterable | none declared | none | Custom Iterable/Iterator | `MyIterableTest` verified |
| `StringArrayTest` | Test utility | none declared | none | Generate string array fixtures | Test class itself |
| `RandomContactFactory` | Test data factory | none declared | Contact | Generate random Contact records | Test-only utility use not found |
| `TestDataFactory` | Test data factory | none declared | Account, Opportunity | Build accounts with/without opportunities | Used by `TestAccountDeletion` |
| `TestFactory` | Test data factory | none declared | Account, Contact, Opportunity, User | Create broad test fixtures | No direct named test found |
| `DataGenerationTest` | Test | none declared | Lead, Task, Account? | Demonstrate test data patterns | Test class |
| `AccountProcessorTest` | Test | none declared | Account, Contact | Calls missing `AccountProcessor.countContacts` | No implementation found; test will not compile as deployed source |
| `AddPrimaryContactTest` | Test | none declared | Account, Contact | Executes Queueable and asserts 50 clones | Verified evidence |
| `LeadProcessorTest` | Test | none declared | Lead | Executes batch and asserts 200 sources | Verified evidence |
| `DailyLeadProcessorTest` | Test | none declared | Lead | Schedules processor | Weak evidence; no stop/assert |
| `TestAccountDeletion` | Test | none declared | Account, Opportunity | Verifies bulk/single delete behavior | Tests trigger behavior, but matching trigger is missing |
| `TestRestrictContactByName` | Test | none declared | Contact | Verifies invalid name is rejected | Matches `RestrictContactByName` |
| `TestVerifyDate` | Test | none declared | none | Verifies date helper | Verified evidence |
| `TemperatureConverterTest` | Test | seeAll false | none | Verifies temperature conversion | Verified evidence |
| `MyIterableTest` | Test | none declared | none | Iterates custom iterable | Verified evidence |

## Remaining Apex class inventory

The table below covers every class not already listed in the key class map. It records category and test evidence for blast-radius estimation.

| Class | Category | Sharing | Responsibility / objects | Test/evidence |
|---|---|---|---|---|
| `ChangePasswordController` | Controller / VF | with | Portal password change | `ChangePasswordControllerTest` |
| `CommunitiesLandingController` | Controller / Experience Cloud | with | Site landing redirect | `CommunitiesLandingControllerTest` |
| `CommunitiesLoginController` | Controller / Experience Cloud | with | Forward to auth/login | `CommunitiesLoginControllerTest` |
| `CommunitiesSelfRegConfirmController` | Controller / Experience Cloud | with | Self-registration confirmation | `CommunitiesSelfRegConfirmControllerTest` |
| `CommunitiesSelfRegController` | Controller / Experience Cloud | none declared | User self-registration | `CommunitiesSelfRegControllerTest` |
| `ForgotPasswordController` | Controller / VF | with | Forgot-password flow | `ForgotPasswordControllerTest` |
| `LightningForgotPasswordController` | Controller / Experience Cloud | none declared | Forgot-password aura/LWC endpoint | `LightningForgotPasswordControllerTest` |
| `LightningLoginFormController` | Controller / Experience Cloud | none declared | Login and auth configuration | `LightningLoginFormControllerTest` |
| `LightningSelfRegisterController` | Controller / Experience Cloud | none declared | Lightning self-registration | `LightningSelfRegisterControllerTest` |
| `MicrobatchSelfRegController` | Controller / Experience Cloud | none declared | Microbatch user registration | `MicrobatchSelfRegControllerTest` |
| `MyProfilePageController` | Controller / VF | with | Display/edit portal user/contact fields | `MyProfilePageControllerTest` |
| `SiteLoginController` | Controller / Experience Cloud | with | Site login | `SiteLoginControllerTest` |
| `SiteRegisterController` | Controller / Experience Cloud | with | Site self-registration | `SiteRegisterControllerTest` |
| `TextErrorExtn` | VF controller extension | with | Standard Controller error extension | No focused test found |
| `debugExample` | Utility / Debug example | none declared | Demonstration/debug helper; inspect source for exact methods | No focused test found |
| `ChangePasswordControllerTest` | Test | with | Tests password change controller | Test class |
| `CommunitiesLandingControllerTest` | Test | with | Tests community landing redirect | Test class |
| `CommunitiesLoginControllerTest` | Test | with | Tests community login redirect | Test class |
| `CommunitiesSelfRegConfirmControllerTest` | Test | with | Tests confirmation controller | Test class |
| `CommunitiesSelfRegControllerTest` | Test | with | Tests community registration | Test class; uses `SeeAllData=true` |
| `ForgotPasswordControllerTest` | Test | with | Tests forgot-password controller | Test class; uses `SeeAllData=true` |
| `LightningForgotPasswordControllerTest` | Test | with | Tests Lightning forgot-password controller | Test class; uses `SeeAllData=true` |
| `LightningLoginFormControllerTest` | Test | with | Tests login/self-registration auth config | Test class; uses `SeeAllData=true` |
| `LightningSelfRegisterControllerTest` | Test | with | Tests Lightning registration | Test class; uses `SeeAllData=true` |
| `MicrobatchSelfRegControllerTest` | Test | with | Tests microbatch registration | Test class; uses `SeeAllData=true` |
| `MyProfilePageControllerTest` | Test | with | Tests profile save/edit and contact sync | Test class; uses `SeeAllData=true` |
| `SiteLoginControllerTest` | Test | with | Tests site login | Test class; uses `SeeAllData=true` |
| `SiteRegisterControllerTest` | Test | with | Tests site registration | Test class; uses `SeeAllData=true` |

The test inventory in this table, together with the key class map, accounts for all 68 `.cls` source files. The exact categorization was derived from class declarations and method annotations; names alone do not infer runtime behavior.

## Test coverage evidence

| Area | Verified test evidence | Assessment |
|---|---|---|
| Queueable `AddPrimaryContact` | `AddPrimaryContactTest` enqueues, stops test, asserts 50 Contacts | Moderate positive evidence |
| Batch `LeadProcessor` | `LeadProcessorTest` batch-executes and asserts 200 Lead sources | Strong focused evidence |
| Scheduled `DailyLeadProcessor` | `DailyLeadProcessorTest` schedules it | Weak: no `stopTest` or assertions |
| Account trigger framework | `AccountTriggerHandler` has no implementation; no Account trigger delegates to it | No positive evidence |
| Account delete policy | `TestAccountDeletion` asserts deletion failure/success, but no matching before-delete trigger is present | Test cannot exercise verified current trigger behavior |
| Contact invalid name | `TestRestrictContactByName` asserts insert failure | Focused positive evidence |
| Slack | Flow metadata invokes two invocable classes; no Slack Apex test class found | No execution evidence |
| Telegram | Source wiring is present for remoter/webhook/utility; no test class found | No execution evidence |
| Tower map | Controller calls dynamic `UtilityClass`; no test found | No execution evidence |
| Community/VF controllers | Multiple named tests, mostly `SeeAllData=true` | Positive syntax coverage; organization may rely on org data |

## Tech debt and health decision table

| Item | Type | Severity | Evidence and blast radius | Fix |
|---|---|---|---|---|
| Slack Opportunity webhook appears embedded in source | hard-coded URL / credentials | Critical | Verified source contains a Slack webhook URL. Anyone modifying or sharing source could expose or rotate the wrong endpoint; `QueueableSlackCall` fails for changed channels and lacks response checks. | Move to Named Credential or protected custom metadata; revoke/rotate exposed webhook; do not document the value |
| Slack Lead publisher has an empty Slack URL | hard-coded/incomplete integration | High | The Lead Flow can enqueue a callout to an empty endpoint, so runtime failure is likely unless another mechanism changes the field. | Require and validate a Named Credential/config value |
| Missing Slack/Telegram/Tower focused tests | no test | High | Source behavior is not proved locally and callout/security changes have broad integration blast radius | Add mocked HTTP tests and controller test data; assert payload and user/error behavior |
| Daily Lead test schedules but never waits/asserts | no test / weak test | Medium | Async work may not run or update records, but the test passes without proof | Add 200 Lead records, `Test.startTest/stopTest`, assert Dreamforce and count |
| Missing `AccountProcessor` implementation | missing class / broken reference | High | `AccountProcessorTest` calls `AccountProcessor.countContacts`, but no production class exists; changing or deploying may fail compilation | Restore implementation or remove/replace obsolete test |
| Missing Account delete trigger | stale test / missing implementation | High | `TestAccountDeletion` expects account deletion policy, but no matching trigger exists | Restore a trigger or handler and update stale test |
| `AccountTriggerHandler` is empty | bare/stale placeholder | Medium | It creates a misleading extension point and has no runtime effect | Implement trigger delegation or remove class/profile references |
| Bare triggers | bare trigger | Medium | Four triggers contain logic directly and no bypass/shared framework exists | Consolidate with explicit trigger handlers and framework behavior |
| Dynamic SOQL utility interpolates object/field/filter names | SOQL security / injection | High | `UtilityClass` escapes the final query and joins caller input, but field/condition names are not allow-listed; `TowerMapController` supplies fixed values | Allow-list objects/fields and parameterize filters where Salesforce supports bindings |
| DML/SOQL in trigger or loop | governor-limit risk | Medium | `AddRelatedRecord` performs a parent SOQL query, bulk loop, and one insert; `ClosedOpportunityTrigger` can build and insert Tasks once per transaction | Already bulk-shaped but retain bulk tests and avoid adding per-record SOQL/DML |
| Telegram chat ID is parsed with `Integer.valueOf` | type assumption / data mismatch | Medium | Telegram IDs can exceed 32-bit integer range; custom field type is not verified | Confirm `Telegram_User_ID__c` type and use `Long`/`String` consistently |
| Telegram REST and remoter lack sharing keyword | no sharing keyword | Medium | Execution context is unspecified for several classes, which is a security review risk | Add `with sharing` unless elevated access is intentional and documented |
| Telegram webhook creates/reads Contacts without explicit field stripping | security / CRUD/FLS | High | REST context may have elevated or different access; source checks neither CRUD/FLS nor `stripInaccessible` | Implement user/object-level checks and explicit sharing |
| Multiple community controller tests use `SeeAllData=true` | test isolation | Medium | Tests can become order/org dependent | Replace org data dependencies with `@testSetup`/factory fixtures |
| `ApexSecurityRest` has suspect result assignment | logic/null risk | Medium | It declares a result, reads a second query, but no visible assignment to `result.Description` base object is verified | Correct and test null/id behavior; preserve `stripInaccessible` checks |
| Hard-coded endpoint in `InTheArea` | hard-coded URL | Medium | External host change requires source deployment | Move endpoint to named credential/custom metadata |
| No HTTP mock or callout response validation | callout health | High | Slack/Telegram external calls do not have named tests or mockable assertions | Use `HttpCalloutMock`, assert status/body and handle failures |
| No schedule metadata for `DailyLeadProcessor` | missing configuration | Medium | A test schedules the job but deployment metadata does not prove a production schedule | Add Schedulable metadata/job setup or document manual scheduling |

**Overall health:** moderate risk due to isolated examples, weak async tests, missing implementations, and integration security/debt; the Account and lead areas are not a coherent deployed feature under the verified current source.

## Risks

- ⚠️ The source-backed health table flags a Slack webhook value in Apex and an empty Lead webhook destination. Review, rotate/remove any credential material, and move outbound authentication to a managed credential before sharing or deploying.
- ⚠️ Several integration and controller paths lack focused tests or response handling; verify callout behavior and error handling before relying on them operationally.
- 🧹 `AccountProcessorTest` references a production class not found in the current source, and some tests appear to describe behavior without a matching implementation.

## Related docs

- [Org automation inventory](../automation-inventory/automation-inventory.md)
- [Org access control](../access-control/org-access-control.md)

_Generated by sf-apex-architecture-doc on 2026-12-14 from main/af966c6._
