> 🔒 Security sensitive — review before sharing.

# Org Integrations

## Summary

The source org contains one confirmed outbound Slack automation for opportunities, one confirmed Telegram send/receive integration, one Yelp/Proxy location lookup, and one read-only OData external data source for mobile devices. The Slack package also provides active Case escalation messaging and Salesforce UI actions, and Account change events are exposed on the standard `ChangeEvents` channel.

Several other systems are represented only by active Remote Site Settings: Google Maps, AWS EC2, AWS S3, ApexDevNet, and Slack. No Named Credentials, External Credentials, or Connected Apps are present in the source metadata. Because this repository is metadata, it does not prove that external services are reachable or that credentials outside source are valid.

## Diagrams

**This diagram shows which external systems the org is configured or observed to use and the main direction of communication.**

```mermaid
C4Context
  title Org integration map
  System(sf, "Salesforce Org")
  System_Ext(slack, "Slack")
  System_Ext(telegram, "Telegram")
  System_Ext(yelp, "Yelp locator proxy")
  System_Ext(mobile, "Mobile Devices OData service")
  System_Ext(google, "Google Maps")
  System_Ext(aws, "AWS EC2 / S3")
  System_Ext(apex, "ApexDevNet")
  Rel(sf, slack, "Lead, opportunity and case alerts", "HTTPS / webhook or Slack package")
  Rel(telegram, sf, "Webhook registration/reply", "HTTPS REST")
  Rel(sf, telegram, "Send contact messages", "HTTPS Bot API")
  Rel(sf, yelp, "Search by location and term", "HTTPS GET")
  Rel(mobile, sf, "Read mobile and plan data", "OData / anonymous")
  Rel(sf, google, "Remote Site configured; no callout observed", "HTTPS")
  Rel(sf, aws, "Remote Sites configured; no callout observed", "HTTPS")
  Rel(sf, apex, "Remote Site configured; no callout observed", "HTTP")
```

## Details

### Inventory

| System | Direction | Protocol | Auth | Trigger | Implemented in | Data (by domain) | Sync/Async | Status |
|---|---|---|---|---|---|---|---|---|
| Slack | Salesforce → Slack | HTTPS webhook | Slack webhook credential | Lead status becomes New | Active flow `Lead: Send to Slack` → `SlackLeadPublisher` | Lead name, status, email | Queueable, async | _Configured in metadata but lead webhook URL is empty_ |
| Slack | Salesforce → Slack | HTTPS webhook | Slack webhook credential | Opportunity stage changes | Active flow `Opportunity : Send to Slack` → `SlackOpportunityPublisher` | Opportunity name, stage | Queueable, async | Source contains a webhook URL; live delivery not verified |
| Slack | Salesforce → Slack | Slack package Apex action | Slack package authentication/configuration | Case becomes escalated | Active flow `Send new Cases to Slack` → `slackv2__invokePostMessage` | Escalated Case record ID and fixed alert text | Apex action in current transaction | Confirmed package automation in source |
| Telegram | Telegram → Salesforce | HTTPS webhook | Bot/API credential; inbound payload parsing | Telegram update POST | `TelegramWebhook` REST service | Telegram sender/chat identity and names | Sync REST, then future callout | Confirmed code |
| Telegram | Salesforce → Telegram | HTTPS Bot API | Bot API key from `CustomLabel.Telegram_Bot_API_key` | Aura component or registered Telegram reply | `TelegramCmpRemoter` / `TelegramUtility`; `TelegramWebhook` future method | Contact chat ID and message text | Sync or future callout | Confirmed code; live bot configuration not verified |
| Yelp locator proxy | Salesforce → proxy → Yelp data | HTTPS GET | Not declared in source | Local-area Aura request | `InTheArea.getLocal` | Search term and latitude/longitude | Sync | Confirmed callout |
| Mobile Devices OData | External OData → Salesforce | OData/ATOM over HTTPS | None / anonymous | Query or external object access | `Mobile_Devices` + `Phone__x` + `Phone_Plan__x` | Phone and phone-plan external data | Sync, timeout 120 seconds | Confirmed external data configuration |
| Google Maps | Salesforce → Google Maps | HTTPS | API credential not declared | None observed | Active `Google_Maps_API` Remote Site | None observed | — | Configured endpoint only |
| AWS EC2 | Salesforce → AWS EC2 | HTTPS | AWS auth not declared | None observed | Active `EC2` Remote Site | None observed | — | Configured endpoint only |
| AWS S3 | Salesforce → AWS S3 | HTTPS | AWS auth not declared | None observed | Active `S3` Remote Site | None observed | — | Configured endpoint only |
| ApexDevNet | Salesforce → ApexDevNet | HTTP | None declared | None observed | Active `ApexDevNet` Remote Site | None observed | — | Configured endpoint only |

### Slack integrations

**Lead automation**

- `Lead_Send_to_Slack` is an active Workflow/Process Builder automation. When a Lead status is `New`, it calls `SlackLeadPublisher`.
- The Apex action sends lead name, status and email.
- `SlackLeadPublisher.slackURL` is empty, so the metadata defines no destination and does not establish a live Lead-to-Slack integration.
- The call is queued, but the class only logs the response and does not inspect status, throw a retryable error or retry failed deliveries.

**Opportunity automation**

- `Opportunity_Send_to_Slack` is active and invokes `SlackOpportunityPublisher` when an existing Opportunity stage changes.
- The payload contains the Opportunity name and new stage.
- The source contains a direct Slack webhook URL in Apex; it is intentionally omitted from this document. Rotate any exposed webhook and replace direct credentials with a secure Named Credential before production use.
- The queueable callout does not inspect HTTP status, retry or log structured failure data.

**Case automation through the Slack package**

- `Send_new_Cases_to_Slack` is active and runs when `Case.IsEscalated` becomes true.
- It calls installed package action `slackv2__invokePostMessage`, supplies an escalated Case record ID, a fixed alert message and a package destination ID.
- The package action and destination configuration are external to this source package metadata; delivery success and failure behavior cannot be determined here.

**Slack package and UI configuration**

- Installed package `slackv2`, version `1.73`, is present.
- Package namespaces are visible in utility-bar, layout, web-link and Flow metadata for Slack actions.
- A Slack Remote Site setting is active for `https://hooks.slack.com`; direct package authentication and channel configuration are not available in source.

**Lead/Opportunity sequence**

**This sequence confirms the source-level ordering for custom Lead and Opportunity Slack alerts.**

```mermaid
sequenceDiagram
  participant R as Lead or Opportunity record
  participant F as Active record Flow
  participant A as Slack publisher Apex
  participant Q as Queueable callout
  participant S as Slack
  R->>F: Status or stage change
  F->>A: Invoke publisher with record fields
  A->>Q: Enqueue async HTTP POST
  Q->>S: POST webhook payload
  alt 2xx
    S-->>Q: Success response
  else Error or timeout
    S-->>Q: Error response
    Q->>Q: Debug log only
  end
```

### Telegram integration

**This sequence shows inbound Telegram updates and Salesforce's outbound acknowledgement.**

```mermaid
sequenceDiagram
  participant T as Telegram
  participant W as TelegramWebhook REST service
  participant SF as Salesforce Contact data
  participant F as Future callout
  participant A as Telegram Bot API
  T->>W: POST /services/apexrest/telegramWebhook
  W->>W: Parse sender, chat and names
  W->>SF: Find Contact by Telegram user ID
  alt No matching Contact
    W->>SF: Create Contact and store Telegram user ID
  end
  W->>F: Enqueue acknowledgement callout
  F->>A: POST sendMessage
  alt 2xx
    A-->>F: Send result
  else 4xx, 5xx or timeout
    A-->>F: Error
    F->>F: No explicit retry or integration-log behavior
  end
```

- Outbound messages can also be initiated from the Aura component through `TelegramCmpRemoter` and `TelegramUtility`.
- Telegram delivery sends contact chat data and arbitrary message text.
- The bot credential is referenced from `CustomLabel.Telegram_Bot_API_key`; the actual value is not in the Apex source and is not reproduced here.
- Inbound webhook payload handling creates a Contact when no Telegram user ID match exists.
- The code does not validate signatures or Telegram origin in source, and it does not explicitly handle HTTP response codes or retries.

**This sequence shows a manual/outbound Telegram message from a Salesforce Contact UI.**

```mermaid
sequenceDiagram
  participant U as Salesforce user
  participant C as Telegram Aura component
  participant A as TelegramCmpRemoter
  participant SF as Salesforce Contact
  participant T as Telegram Bot API
  U->>C: Enter message and select Contact
  C->>A: sendMessage(Contact ID, text)
  A->>SF: Lookup registered Telegram user ID
  alt User ID found
    A->>T: POST sendMessage
    T-->>A: HTTP result
  else Unregistered
    A-->>C: AuraHandledException
  end
```

### Yelp locator proxy

**This sequence confirms the Salesforce-to-Yelp locator proxy lookup.**

```mermaid
sequenceDiagram
  participant U as Salesforce UI
  participant L as InTheArea LWC/Aura host
  participant A as InTheArea Apex
  participant P as Yelp locator proxy
  U->>L: Enter search term and location
  L->>A: getLocal(term, latitude, longitude)
  A->>P: GET search with location and URL-encoded term
  alt 2xx
    P-->>A: Search response body
    A-->>L: Return response
  else 4xx, 5xx or timeout
    P-->>A: Error response
    A-->>L: No explicit error mapping
  end
```

- The integration sends search terms and coordinates to `th-yelp-locator.herokuapp.com`.
- The Remote Site Setting is active and protocol security downgrade is not enabled.
- Source has no timeout override, HTTP-status validation, retry, or structured error logging.

### Mobile Devices external data source

**This sequence confirms read-only external OData access to the mobile-device dataset.**

```mermaid
sequenceDiagram
  participant U as Salesforce user or query
  participant SF as Salesforce external objects
  participant O as Mobile Devices OData service
  U->>SF: Search or open Phone / Phone Plan
  SF->>O: OData read request
  alt Service available
    O-->>SF: ATOM-compatible phone or plan data
    SF-->>U: External record representation
  else Service unavailable or timeout
    O-->>SF: Error or no response
    SF-->>U: Salesforce external-object error
  end
```

- `Mobile_Devices` uses OData over `https://phone-odata-demo.herokuapp.com/devices.svc/`.
- Authentication is `NoAuthentication` with anonymous principal, and the source is not writable.
- External objects are `Phone__x` for phones and `Phone_Plan__x` for phone plans.
- Both external objects are in development status.
- The endpoint and source availability are not proven live, and no retry or custom integration logging is present in metadata.

### Account Change Event channel

**This event flow confirms the source metadata that publishes Account change events on the standard ChangeEvents channel.**

```mermaid
flowchart LR
  A[Account record changes] -->|Change Event| CE{{AccountChangeEvent}}
  CE -->|Channel member| CH[/ChangeEvents channel/]
  CH -.->|No subscriber metadata found| S1[_Subscriber not found in source_]
```

- Channel member `Account.platformEventChannelMember-meta.xml` selects `AccountChangeEvent` on the `ChangeEvents` channel.
- No custom Platform Event channel metadata or custom `__e` event definitions were found.
- No subscriber metadata or downstream consumer was found in source.
- Delivery retention, replay configuration and subscriber failure behavior are not available in source metadata.

### Remote-Site-only endpoints

| Remote Site | Endpoint | Protocol security disabled | Source evidence |
|---|---|---|---|
| Google Maps API | `https://maps.googleapis.com` | No | Active Remote Site only |
| EC2 | `https://ec2.amazonaws.com` | No | Active Remote Site only |
| S3 | `https://s3.amazonaws.com` | No | Active Remote Site only |
| Slack webhook | `https://hooks.slack.com` | No | Active Remote Site only |
| Telegram API | `https://api.telegram.org` | No | Active Remote Site plus callout classes |
| Yelp proxy | `https://th-yelp-locator.herokuapp.com` | No | Active Remote Site plus Apex callout |
| ApexDevNet | `http://www.apexdevnet.com` | No | Active Remote Site only |

No Named Credential or External Credential metadata was found. No Connected App metadata was found.

### Security

| Integration | Named Credential? | Least-privilege auth? | PII leaves org? | Risk |
|---|---|---|---|---|
| Lead → Slack | No | No; lead webhook destination is empty | Email, lead name and status | ⚠️ Not configured for delivery; no failure handling |
| Opportunity → Slack | No | Direct webhook credential in Apex | Opportunity name and stage | ⚠️ Secret in source must be rotated and removed; no Named Credential or retry |
| Case → Slack package | Not configured in source | Package-managed authentication | Case ID and escalation alert | ⚠️ Destination and auth behavior cannot be reviewed from source |
| Telegram | No | Bot key in custom label | Chat ID, contact names and arbitrary message text | ⚠️ No inbound signature validation or HTTP response handling |
| Yelp proxy | No | No auth declared | Search term and coordinates | ⚠️ External data disclosure; no timeout/retry/error mapping |
| Mobile Devices OData | Not applicable | Anonymous | Read-only mobile/plan data | ⚠️ Unauthenticated endpoint; write disabled but endpoint exposure remains |
| Google Maps Remote Site | No | None observed | No payload observed | Endpoint allowlist only |
| AWS EC2/S3 Remote Sites | No | AWS credentials not defined in source | No payload observed | Endpoint allowlist only; no confirmed AWS callout |
| ApexDevNet Remote Site | No | None declared | No payload observed | ⚠️ Plain HTTP allowlist endpoint |

## Risks

- ⚠️ `SlackOpportunityPublisher` contains a direct Slack webhook credential. Remove it from source, rotate the credential, and use a Named Credential or secure secret store.
- ⚠️ `SlackLeadPublisher` has an empty destination. It will enqueue a call with no usable endpoint; configure securely or disable the active automation.
- ⚠️ Custom Slack queueable classes inspect neither HTTP status nor exceptions and provide no retry or structured integration logging.
- ⚠️ Telegram inbound processing has no source-visible signature validation and creates Contacts for unknown senders.
- ⚠️ Telegram outbound and Yelp callouts do not explicitly handle HTTP status or implement retries.
- ⚠️ `Telegram_Bot_API_key` is a Custom Label reference. The value must remain secret and was not reproduced.
- ⚠️ The Mobile Devices external source is anonymous and points to a demo Heroku endpoint.
- ⚠️ The ApexDevNet Remote Site uses HTTP rather than HTTPS.
- 🧹 Google Maps, AWS EC2, AWS S3 and ApexDevNet are allowlist-only metadata; no implemented callout proves they are live integrations.
- 🧹 No live-org verification was performed. Metadata status is distinct from runtime delivery, subscription or credential validity.

## Related docs

- [Salesforce org index](../../docs/org-index.md) — _Do not treat stale specialist areas as integration truth._
- [Automation inventory](../automation-inventory/automation-inventory.md)
- [Apex architecture](../apex-architecture/apex-architecture.md)

_Generated by sf-integration-doc on 2026-12-14 from main/af966c6._
