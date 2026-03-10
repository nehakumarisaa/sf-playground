# Salesforce Documentation Agents

Ten Copilot agents that turn the metadata in `force-app/` into Markdown docs with Mermaid diagrams under `docs/`.
Each agent owns **one area**, so docs don't overlap.

## Quick start

1. Open Copilot Chat in VS Code → pick an agent from the agent dropdown (or type its name).
2. Start with **`salesforce-doc-generator`** → it writes `docs/org-index.md` and tells you which agent to run next.
3. Run a specialist with a scope: an object, app, feature, or `org`.

```
Generate Salesforce documentation               → org index
Document the object schema for Account          → docs/schema/
Document access control for Account             → docs/access-control/
```

## The agents

| Area | Agent | Answers | Diagrams | Output |
|---|---|---|---|---|
| 🗺 Org map | `salesforce-doc-generator` | What's in this org? | C4 Context, C4 Container | `docs/org-index.md` |
| 📋 Business process | `sf-business-flow-doc` | What does this process do for the business? | Flowchart, State, Decision table | `docs/business-flows/` |
| ⚙️ Technical flow | `sf-technical-flow-doc` | What runs, in what order, when a user does X? | Sequence, Transaction boundary | `docs/technical-flows/` |
| 🗄 Data model | `sf-object-schema-doc` | How is the data structured? | ER, State | `docs/schema/` |
| 🖥 UI & journeys | `sf-ui-screens-doc` | What does each persona see and do? | Navigation flowchart, Journey, State | `docs/ui/` |
| 🔐 Access control | `sf-access-control-doc` | Who can see/edit what, and why? | Access flowchart, Role tree, Decision tables | `docs/access-control/` |
| 🧱 Apex architecture | `sf-apex-architecture-doc` | How is the code organised; what's the blast radius? | C4 Component, Class, Decision table | `docs/apex/` |
| 🔌 Integrations | `sf-integration-doc` | What talks to Salesforce and how? | C4 Context, Sequence, Event flow | `docs/integrations/` |
| ⚡ Automation | `sf-automation-inventory-doc` | What fires on save, in what order? | Order-of-execution flowchart, Conflict table | `docs/automation/` |
| 🚀 Deployment | `sf-deployment-doc` | Where does code run; how does it reach prod? | Deployment, Sequence, Environment table | `docs/deployment/` |

## How to invoke each agent

**Steps (VS Code):** open Copilot Chat (`⌃⌘I` on Mac / `Ctrl+Alt+I` on Windows) → click the agent picker at the bottom of the chat box → choose the agent → type a prompt below → Enter.
Replace `<…>` with your scope (an object, app, flow, class, or `org`). The agent writes its doc file and shows you where.

| Agent | Prompt to type | Writes |
|---|---|---|
| `salesforce-doc-generator` | `Generate Salesforce documentation`<br/>`Show me the org index for <App>` | `docs/org-index.md` |
| `sf-business-flow-doc` | `Document the business flow for <FlowName>`<br/>`Document the approval process for <Process>` | `docs/business-flows/<Process>-business-flow.md` |
| `sf-technical-flow-doc` | `Document the technical flow for <Feature>`<br/>`Trace the execution path for <Component>` | `docs/technical-flows/<Feature>-technical-flow.md` |
| `sf-object-schema-doc` | `Document the object schema for <Object>`<br/>`Document the data model for <App>` | `docs/schema/<Scope>-schema.md` |
| `sf-ui-screens-doc` | `Document the UI for <App>`<br/>`Generate the user journey for <Persona> in <App>` | `docs/ui/<App>-ui.md` |
| `sf-access-control-doc` | `Document access control for <Object>`<br/>`Show me what <Profile> can access`<br/>`Document the role hierarchy` | `docs/access-control/<Scope>-access-control.md` |
| `sf-apex-architecture-doc` | `Document the Apex architecture for <Object>`<br/>`Document the trigger framework`<br/>`Show the dependencies of <ClassName>` | `docs/apex/<Scope>-apex-architecture.md` |
| `sf-integration-doc` | `Document all integrations in the org`<br/>`How does Salesforce connect to <System>?` | `docs/integrations/<Scope>-integrations.md` |
| `sf-automation-inventory-doc` | `Document all automation for <Object>`<br/>`Why does <Field> keep changing on <Object>?` | `docs/automation/<Object>-automation-inventory.md` |
| `sf-deployment-doc` | `Document the deployment pipeline`<br/>`How do changes get to production?` | `docs/deployment/deployment.md` |

**Tips**
- Run `salesforce-doc-generator` first. Its *Where to go next* table lists ready-made prompts with your org's real names filled in.
- If you don't give a scope, the agent asks once and then defaults to `org`.
- Re-running an agent replaces its file, so re-run after metadata changes to keep docs current.

## Which agent do I need?

- *"Explain this to the business"* → business-flow
- *"Why did this field change?"* → automation
- *"What happens when I click Save?"* → technical-flow
- *"Can this user see that record?"* → access-control
- *"What does this object look like?"* → schema
- *"What breaks if I change this class?"* → apex-architecture
- *"Where is the data going externally?"* → integration
- *"How do I release this?"* → deployment

## How it's organised

```
.github/
├── agents/*.agent.md                  # one agent per documentation area
└── instructions/sf-docs.instructions.md  # shared rules: style, diagram choice, Mermaid syntax, output format
```

Shared rules live in **one** file and apply automatically to anything written under `docs/**`. To change house style (footer, colours, diagram rules), edit that file — not the ten agents.

Diagram choices follow [Best diagrams for software engineering docs](https://pearpages.com/blog/2026/06/14/best-diagrams-for-software-engineering-docs): one diagram per question, Mermaid by default, C4 for architecture, decision tables where a diagram would be noisy.

## Adding a new agent

Copy any `sf-*.agent.md` and keep its shape:
**Answers / Audience / Not this agent → Use it → Read → Write (sections) → Diagrams → Rules → Done when.**
Add it to the table above and to the routing table in `salesforce-doc-generator.agent.md`.
