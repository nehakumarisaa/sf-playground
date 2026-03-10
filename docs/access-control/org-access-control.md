> 🔒 Security sensitive — review before sharing.

# Org Access Control

## Summary

The source metadata shows a mixed sharing posture: Account is internal/external Read/Write, Case is Read/Write/Transfer internally and Private externally, Project is Private, Battle Station and Suggestion are Read/Write, and Resource access is Controlled by Parent. The strongest explicit broad grants are in the Admin profile; Battle Station Construction Developer and Suggestion Box Developer are also additive permission sets with View All and Modify All on their respective objects.

There is no metadata evidence for Account or Case sharing-rule entries, and no sharing-rule files for Resource, Battle Station, or Suggestion. The only criteria-based rule in scope is a Read share of high-priority Project records to Training Coordinator; Customer Community Users also receive Edit access to Cases whose Case.Account matches User.Account through a sharing set.

## Diagrams

## Effective-access flow

This is the record decision logic applicable to the metadata.

```mermaid
flowchart TD
  A([User opens record]) --> B{"Object Read permission?"}
  B -- No --> DENY([Denied])
  B -- Yes --> C{"View All /<br/>Modify All?"}
  C -- Yes --> FULL([Full record access])
  C -- No --> D{"OWD or parent-sharing rule?"}
  D -- Public/ReadWrite --> FULL
  D -- Private/ControlledByParent --> E{"Owner, role hierarchy,<br/>sharing rule, team, or share?"}
  E -- Yes --> G([Record access])
  E -- No --> DENY
  G --> F["FLS determines visible/editable fields"]
  FULL --> F
  classDef ok fill:#27AE60,color:#fff
  classDef no fill:#E74C3C,color:#fff
  class FULL,G ok
  class DENY no
```

One-sentence caption: The flow resolves object CRUD, broad record access, record-level sharing, and field-level security in that order.

## Role hierarchy

The metadata contains 21 roles. Record access inherited through the role hierarchy depends on the sharing model and Grant Access via Hierarchies behavior; this repository metadata does not prove a per-object hierarchy setting.

```mermaid
flowchart TD
  CEO([CEO]) --> CFO([CFO])
  CEO --> COO([COO])
  CEO --> CSO([Chief Sales Officer])
  CEO --> HR([SVP Human Resources])
  CEO --> CMS([SVP Customer Service & Support])
  CEO --> SSM([SVP Sales & Marketing])
  CSO --> SM([Sales Strategy Manager])
  SM --> TC([Training Coordinator])
  SSM --> PM([VP Marketing])
  SSM --> VPI([VP International Sales])
  SSM --> VPN([VP North American Sales])
  PM --> MT([Marketing Team])
  VPN --> DC([Director Channel Sales])
  VPN --> DD([Director Direct Sales])
  DC --> CH([Channel Sales Team])
  DD --> EST([Eastern Sales Team])
  DD --> WST([Western Sales Team])
  CMS --> CNI([Customer Support, International])
  CMS --> CNA([Customer Support, North America])
  CMS --> IRS([Installation & Repair Services])
```

One-sentence caption: The configured role hierarchy determines upward record access when the applicable sharing model permits it.

## Details

## OWD and record-sharing posture

| Object | Internal default | External default | Grant via hierarchy evidence |
|---|---|---|---|
| Account | ReadWrite | ReadWrite | Sharing settings do not state a per-object override; hierarchy behavior is _not determinable from source metadata_. |
| Case | ReadWriteTransfer | Private | Sharing settings do not state a per-object override; hierarchy behavior is _not determinable from source metadata_. |
| Project__c | Private | Private | Sharing settings do not state a per-object override; hierarchy behavior is _not determinable from source metadata_. |
| Resource__c | ControlledByParent | ControlledByParent | Parent-controlled; actual parent record access governs. |
| Battle_Station__c | ReadWrite | ReadWrite | Sharing settings do not state a per-object override; hierarchy behavior is _not determinable from source metadata_. |
| Suggestion__c | ReadWrite | ReadWrite | Sharing settings do not state a per-object override; hierarchy behavior is _not determinable from source metadata_. |

The Sharing settings enable external sharing models, portal/Experience Cloud Case sharing, community user visibility, and portal user visibility, while disabling manual record sharing and partner super-user access.

## Object permissions

| Persona / grant | Account | Case | Project__c | Resource__c | Battle_Station__c | Suggestion__c | Broad grant |
|---|---|---|---|---|---|---|---|
| System Administrator | CRUD; View All; Modify All | CRUD; View All; Modify All | CRUD; View All; Modify All | CRUD; View All; Modify All | CRUD; View All; Modify All | CRUD; View All; Modify All | `ModifyAllData`, `ViewAllData` enabled |
| Account Reviewer | R only | — | — | — | — | — | No Account View All/Modify All |
| Basic Account User | C/R/E; no D | — | — | — | — | — | No broad record grant |
| Standard internal profiles | Account and/or Case C/R/E/D vary; details below | Account and/or Case C/R/E/D vary | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No View All/Modify All found |
| Customer Community User | R/E | C/R/E; no D | No object grant found | No object grant found | No object grant found | No object grant found | No broad grant |
| Cloud Kicks Profile | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No broad grant |
| Community POC Profile | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No explicit object entry found | No broad grant |
| Guest | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No explicit target-object entry found | No broad grant |
| Account_Rating permission set | C/R/E Account | — | — | — | — | — | Rating field R/E; no broad grant |
| Battle_Station_Construction_Developer | — | — | — | — | CRUD; View All; Modify All | — | Targeted broad grant |
| Suggestion_Box_Developer | — | — | — | — | — | CRUD; View All; Modify All | Targeted broad grant |

Symbols: C create · R read · E edit · D delete · — no configured entry found. The absence of an object-permission entry generally means that the profile/permission set does not add that object's permission; it does not prove an actual runtime identity lacks access through another additive grant.

## Field-level security

The table shows selected sensitive/non-default fields as Read/Edit (`R/E`).

| Field | Admin | Account Reviewer | Basic Account User | Customer Community | Cloud Kicks / Community POC / Guest | Read Only |
|---|---|---|---|---|---|---|
| Account.Rating | R/E | R/E | ❌/❌ | R/E | R/E | R/E |
| Account.AccountNumber | R/E | R/E | R/E | R/E | R/E | R/E |
| Case.PotentialLiability__c | R/E | R/E | R/E | R/E | R/E | R/E |
| Case.SLAViolation__c | R/E | R/E | R/E | R/E | R/E | R/E |
| Case.EngineeringReqNumber__c | R/E | R/E | R/E | R/E | R/E | R/E |
| Project__c.Priority__c | R/E | R/E | R/E | ❌/❌ | ❌/❌ | R/E |
| Battle_Station__c.Project_Status__c | R/E | R/E | R/E | ❌/❌ | ❌/❌ | R/E |
| Battle_Station__c.Weapons_Status__c | R/E | R/E | R/E | ❌/❌ | ❌/❌ | R/E |
| Suggestion__c.Status__c | R/E | R/E | R/❌ | ❌/❌ | ❌/❌ | R/❌ |
| Suggestion__c.Suggestion_Description__c | R/E | R/E | R/E | ❌/❌ | ❌/❌ | R/E |

`Account_Rating` explicitly grants Read/Edit on `Account.Rating` in addition to C/R/E on Account.

## Sharing rules and sharing sets

| Object | Rule or set | Type | From | To | Access |
|---|---|---|---|---|---|
| Account | — | — | — | — | No sharing-rule entry found in `sharingRules/Account.sharingRules-meta.xml` |
| Case | Share cases with customers | Sharing set | Case.Account | Customer Community User.Account | Edit |
| Project__c | Sharing_rule_for_project | Criteria | `Priority__c` equals `High` | Training_Coordinator role | Read |
| Resource__c | — | — | — | — | No sharing-rule entry found |
| Battle_Station__c | — | — | — | — | No sharing-rule entry found |
| Suggestion__c | — | — | — | — | No sharing-rule entry found |

The sharing set requires a matching Account relationship. It grants Edit on matching Case records, in addition to the Customer Community User profile's C/R/E object grant.

## Effective access

| Persona | Account | Case | Project__c | Resource__c | Battle_Station__c | Suggestion__c | Net result / granted by |
|---|---|---|---|---|---|---|---|
| System Administrator | Full | Full | Full | Full | Full | Full | Profile CRUD plus View All/Modify All and system-wide ModifyAllData/ViewAllData |
| Account Reviewer | Read | — | — | — | — | — | Account object read plus OWD/sharing; no edit/delete or broad grant |
| Basic Account User | C/R/E own or shared records | — | — | — | — | — | Account profile grant plus Account ReadWrite OWD; no full-record broad grant |
| Training Coordinator | Depends on role/OWD | Depends on role/OWD | Read on High-priority records | Parent-governed | OWD ReadWrite subject to object permissions | OWD ReadWrite subject to object permissions | Project criteria rule |
| Customer Community User | R/E subject to record sharing | C/R/E matching linked Account through sharing set | ❌ via configured project grant | ❌ via configured object grant | ❌ via configured object grant | ❌ via configured object grant | Community profile and sharing set; no target custom-object object permissions found |
| Customer Community POC member | R/E subject to record sharing if Account/Case profile/object access also applies | C/R/E subject to sharing set and profile grant | ❌ through explicit object grant | ❌ through explicit object grant | ❌ through explicit object grant | ❌ through explicit object grant | Member profile belongs to Community POC network; custom-object object grants not found |
| Cloud Kicks member / guest | ❌ as an explicit target-object grant | ❌ as an explicit target-object grant | ❌ as an explicit target-object grant | ❌ as an explicit target-object grant | ❌ as an explicit target-object grant | ❌ as an explicit target-object grant | Cloud Kicks network/profile metadata only; do not infer member object access |
| Battle Station Developer (permission set) | — | — | — | — | Full View/Modify All | — | `Battle_Station_Construction_Developer` |
| Suggestion Developer (permission set) | — | — | — | — | — | Full View/Modify All | `Suggestion_Box_Developer` |

## Experience Cloud and Community POC / Cloud Kicks

- Community POC: network member groups list Admin and Customer Community User. Internal login is disabled, guest chatter/file access/member visibility and self-registration are disabled; member visibility is enabled. Status is `UnderConstruction`.
- Cloud Kicks: network member groups list only Admin. Internal login is disabled, guest chatter/file access/member visibility and self-registration are disabled; reputation is enabled. Status is `UnderConstruction`.
- No `experiences/` directory or Experience Bundle metadata was found. No Experience-specific profile entries for the target custom objects were found. The network names and profile names are configured facts, but record access cannot be completed beyond profile/object/sharing metadata without deployed member assignments or Experience-specific sharing configuration.

## Apex sharing evidence

No `without sharing` class or `__Share` insertion was found in source metadata. The 28 relevant Apex classes found were `with sharing` or `inherited sharing`; this documents class declarations only, not every DML or dynamic sharing call.

## Risks

- ⚠️ **Admin risk:** the Admin profile is enabled for `ModifyAllData` and `ViewAllData` and has CRUD plus View All/Modify All on all six scoped objects.
- ⚠️ **Broad custom-object grants:** Battle Station Construction Developer and Suggestion Box Developer grant View All and Modify All; assignment should be reviewed.
- ⚠️ **External visibility:** Account is external ReadWrite, and Battle Station and Suggestion are external ReadWrite. Publicly exposed users may receive more external access than assumed if object permission and record sharing are also granted.
- ⚠️ **Sensitive fields:** `Case.PotentialLiability__c`, `Case.SLAViolation__c`, and `EngineeringReqNumber__c` are explicitly readable/editable in the inspected internal profiles. Customer/community profiles do not show the same matrix and are not evidence of broad record access.
- ⚠️ **Project sharing:** the only scoped criteria rule exposes high-priority Projects as Read to Training Coordinator.
- ⚠️ **Community POC Case sharing:** Customer Community User receives Edit for Cases whose Account matches the user's Account; verify member-to-Account relationship and network member assignment.
- ⚠️ **Absent configuration:** no scoped sharing rules were found for Account, Resource, Battle Station, or Suggestion; absence in source is reported as not found, not as proof that deployed org settings differ.

## Related docs

- `../org-index.md`
- `../object-schema/org-object-schema.md` — object names and relationships, if generated for this repository
- `../automation/org-automation.md` — sharing-affecting automation, if generated for this repository

_Generated by sf-access-control-doc on 2026-12-14 from main/af966c6._
