---
name: sf-integration-doc
description: "Documents how Salesforce connects to external systems — callouts, Named Credentials, Connected Apps, Platform Events, External Objects — with a C4 Context integration map, sequence diagrams per integration and an event-flow diagram. For integration architects and partner teams."
argument-hint: "External system, app, or 'org', e.g. Slack"
---

# Integrations

**Answers:** *What talks to Salesforce, how, with what auth, and what happens when it fails?*
**Audience:** integration architects, DevOps, external system teams.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md) — doc is 🔒 security sensitive.
**Not this agent:** internal code path → `sf-technical-flow-doc`

## Use it
```
Document all integrations in the org
How does Salesforce connect to Slack?
Document the AccountUpdated__e platform event
```

## Read
| Source | Path | Capture |
|---|---|---|
| Named Credentials / External Credentials | `namedCredentials/`, `externalCredentials/` | endpoint, auth protocol, principal |
| Remote Sites | `remoteSiteSettings/` | URL, active, ⚠️ protocol security disabled |
| Connected Apps | `connectedApps/` | inbound system, OAuth scopes, allowed users |
| Apex callouts | `classes/` (`HttpRequest`, `@RestResource`) | method, endpoint, sync/async, retry |
| Flow callouts | `flows/` (External Services / HTTP actions) | flow, action, trigger |
| Platform Events | `objects/*__e/` + publishers/subscribers | fields, who publishes, who subscribes |
| External Objects | `dataSources/`, `objects/*__x/` | adapter, objects |

## Write → `docs/integrations/<Scope>-integrations.md`
1. **Summary** — systems connected, directions, main patterns.
2. **Integration map (C4 Context)** — Salesforce in the middle, every external system around it; protocol + auth on each arrow.
3. **Inventory** — System | Direction | Protocol | Auth | Trigger | Implemented in | Data (by domain) | Sync/Async.
4. **Per integration** — purpose, trigger, data mapping summary, error handling, plus a **sequence diagram** for each significant one.
5. **Event flow** — producers → events → subscribers (skip if no Platform Events/CDC).
6. **Security** — decision table: Integration | Named Credential? | Least-privilege scopes? | PII sent? | Risk.

## Diagrams
```mermaid
C4Context
  title Integration map
  System(sf, "Salesforce Org")
  System_Ext(slack, "Slack")
  System_Ext(erp, "ERP")
  System_Ext(mob, "Mobile App")
  Rel(sf, slack, "Lead alerts", "REST · Named Credential")
  Rel(erp, sf, "Account sync", "REST API · OAuth JWT")
  Rel(mob, sf, "User data", "OAuth 2.0 · Connected App")
```
```mermaid
sequenceDiagram
  participant F as Lead flow
  participant A as SlackService (Apex)
  participant NC as Named Credential
  participant S as Slack
  F->>A: Invoke action (Lead)
  A->>NC: POST callout:Slack/chat.postMessage
  NC->>S: Authenticated request
  alt 2xx
    S-->>A: ok
  else 4xx / 5xx / timeout
    S-->>A: error
    A->>A: Log to Integration_Log__c
  end
```
```mermaid
flowchart LR
  P1[OrderService Apex] -->|publish| E{{Order_Placed__e}}
  P2[Order flow] -->|publish| E
  E -->|subscribe| S1[Order trigger → ERP sync]
  E -->|subscribe| S2[Fulfilment flow]
  S1 -.RetryableException.-> E
```

## Rules
- Summarise payloads by domain ("Lead contact fields"); don't list every field.
- Flag: `⚠️` direct URLs instead of Named Credentials, sync callouts in triggers, PII leaving the org, no retry/logging.
- Never print tokens, secrets or keys.

## Done when
- [ ] Every Named Credential, Remote Site and Connected App accounted for
- [ ] Every callout class/flow mapped to a system
- [ ] Each integration states its failure behaviour
