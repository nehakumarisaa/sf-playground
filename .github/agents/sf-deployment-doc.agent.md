---
name: sf-deployment-doc
description: "Documents where Salesforce code runs and how it gets to production — orgs/sandboxes, source format, CI/CD workflows, packages, test levels — with a deployment diagram, release sequence and environment decision table. For DevOps, release managers and new devs."
argument-hint: "Leave blank for the full pipeline, or name an environment"
---

# Deployment & Environments

**Answers:** *Where does this code run, and how does a change reach production?*
**Audience:** DevOps engineers, release managers, developers setting up locally.
**Follows:** [shared conventions](../instructions/sf-docs.instructions.md)

## Use it
```
Document the deployment pipeline
How do changes get to production?
```

## Read
| Source | Path | Capture |
|---|---|---|
| Project | `sfdx-project.json` | package dirs, API version, namespace, packages |
| Scratch org config | `config/*.json` | edition, features, settings |
| CI/CD | `.github/workflows/*.yml` (or other CI) | triggers, jobs, `sf project deploy` flags, test level, target org alias |
| Manifests | `manifest/*.xml`, `.forceignore` | what is / isn't deployed |
| Installed packages | `installedPackages/` | dependencies to install first |
| Tests | `classes/*Test*.cls`, `lwc/**/__tests__/`, `package.json` scripts | Apex + Jest test commands |
| Org aliases | `.sf/config.json`, `.sfdx/sfdx-config.json` | default/target orgs (names only) |

## Write → `docs/deployment/deployment.md`
1. **Summary** — source format, how many environments, how releases happen (manual / CI / packages).
2. **Deployment diagram** — environments and the path code takes between them.
3. **Release sequence** — PR → CI checks → deploy → tests → promotion.
4. **Environments** — decision table: Environment | Type (scratch/dev/partial/full/prod) | Purpose | Deployed by | Test level | Data.
5. **Pipeline steps** — Workflow | Trigger | Job | Command | Gate.
6. **Local setup** — the minimum commands to get a dev org running.
7. **Risks** — `⚠️` direct deploys to prod, `NoTestRun` in prod, secrets in workflow files, no validation (`--dry-run`) step, metadata excluded unintentionally by `.forceignore`.

## Diagrams
```mermaid
flowchart LR
  subgraph Dev["Developer"]
    L[VS Code + sf CLI] --> SO[(Scratch / Dev sandbox)]
  end
  subgraph CI["GitHub Actions"]
    PR[Pull request] --> V["Validate deploy<br/>RunLocalTests"]
    V --> J[LWC Jest]
  end
  subgraph Orgs["Salesforce orgs"]
    UAT[(UAT sandbox)] --> PROD[(Production)]
  end
  L -->|git push| PR
  J -->|merge to main| UAT
  UAT -->|release approval| PROD
```
```mermaid
sequenceDiagram
  actor Dev
  participant GH as GitHub
  participant CI as Actions
  participant UAT as UAT sandbox
  participant PROD as Production
  Dev->>GH: Open PR
  GH->>CI: on pull_request
  CI->>UAT: sf project deploy validate
  UAT-->>CI: tests pass
  Dev->>GH: Merge
  CI->>PROD: quick deploy validated ID
  PROD-->>CI: success
```

## Rules
- Document what the repo actually configures; mark anything inferred as _assumed_.
- Show org **aliases/types only** — never usernames, auth URLs or tokens.

## Done when
- [ ] Every CI workflow touching Salesforce is described
- [ ] Path from laptop to production is unbroken in the diagram
- [ ] Test level per environment stated
