# Deployment and Environments

## Summary

This repository is configured as Salesforce source format under the default `force-app` package directory, with source API version `66.0`; the project name is `nehakum` and it has no namespace. The only explicitly configured local Salesforce targets are a scratch-org definition and the local alias `sandbox`; no CI/CD workflow, UAT environment, production target, or promotion path is configured in the current working tree.

The repository has npm-based lint, formatting, Husky/lint-staged preparation, and Jest tooling for LWC tests, plus 26 Apex test classes and an `ApexTestSuite` manifest entry named `TestSuite`. There is no configured Salesforce deployment command or release automation, so deployment to any org would currently be manual unless an external process is added.

## Diagrams

How code currently travels from a developer workspace to Salesforce:

```mermaid
flowchart LR
  DEV["VS Code + sf CLI"] --> SCR["Scratch org<br/>Developer edition"]
  DEV --> SB["Sandbox alias<br/>sandbox"]
  DEV -.->|"No configured CI/CD"| CI["CI/CD<br/>Not configured"]
  CI -.-> UAT["UAT<br/>Not configured"]
  UAT -.-> PROD["Production<br/>Not configured"]
```

## Details

### Release sequence

No automated release sequence is configured. The repository supports the following manual sequence, shown as an assumed developer workflow rather than an enforced pipeline:

1. **Prepare locally:** edit metadata in `force-app/main/default`, run `npm run lint`, `npm run prettier:verify`, and available test commands.
2. **Create or select an org:** create a scratch org from `config/project-scratch-def.json`, or authenticate and select the local alias `sandbox`.
3. **Deploy manually:** use the Salesforce CLI to deploy or retrieve source. The repository does not define a standard project command or target alias for this step.
4. **Test manually:** run Jest tests and Apex tests through the Salesforce CLI or org UI where applicable; no test level is configured for production or other environments.
5. **Promote:** _Not configured_. No UAT or production deployment workflow or approval step exists.

### Environments

| Environment | Type | Purpose | Deployed by | Test level | Data |
|---|---|---|---|---|---|
| Developer workspace | Local source checkout | Author, lint, format, and run LWC tests | Developer | npm lint/Jest scripts; Apex tests not scripted at repository level | None stored in source |
| Scratch org | Scratch (Developer edition) | Disposable development/test org | Developer, using the `project-scratch-def.json` configuration | No project-level test level configured; 26 Apex test classes are in source | No source-defined sample data; empty at creation is _assumed_; scratch definition enables Set Password API and Lightning Desktop; mobile encrypted storage is disabled |
| `sandbox` | Sandbox alias | Locally selected Salesforce org | Developer, manually | No project-level test level configured | Unknown; determined by the org—not documented in source |
| UAT | Not configured | _Not found in metadata_ | _Not found in metadata_ | _Not found in metadata_ | _Not found in metadata_ |
| Production | Not configured | _Not found in metadata_ | _Not found in metadata_ | _Not found in metadata_ | _Not found in metadata_ |

The local `.sf/config.json` and `.sfdx/sfdx-config.json` files identify the alias `sandbox` for local CLI use. Usernames and authentication details are intentionally omitted.

### Source and package configuration

| Item | Configured value |
|---|---|
| Format | Salesforce source format |
| Package directory | `force-app` (default) |
| Project name | `nehakum` |
| Namespace | None |
| Source API version | `66.0` |
| Manifest | `manifest/package.xml` |
| Scratch definition | `config/project-scratch-def.json` |
| Installed-package metadata | `force-app/main/default/installedPackages/` contains `sf_com_apps` and `slackv2` |

The manifest includes metadata such as 68 Apex classes, 4 triggers, 48 Visualforce pages, 20 Aura bundles, 9 LWC bundles, 7 flows, custom objects/fields, Experience Cloud metadata, profiles, permissions, sharing, reports, dashboards, and settings. It explicitly declares two installed packages:

| Package in manifest | Release/dependency handling |
|---|---|
| `sf_com_apps` | Install dependency first in each target org—assumed; no package installation command is configured |
| `slackv2` | Install dependency first in each target org—assumed; no package installation command is configured |

The Salesforce metadata directory is present under `force-app/main/default/installedPackages/`; no package installation command or package installation workflow is configured in the repository.

### Manifest and exclusions

`manifest/package.xml` is a broad, explicit metadata package manifest. `.forceignore` excludes:

- `**/jsconfig.json`
- `**/.eslintrc.json`

This prevents JavaScript config metadata from being treated as deployable source. The exclusion patterns should be reviewed if JavaScript tooling metadata needs deployment in the future.

### Scratch configuration

`config/project-scratch-def.json` creates a `Developer` edition scratch org. Its configured settings are:

- Org name label: `neha company`
- Feature: `EnableSetPasswordInApi`
- Lightning Experience desktop: enabled
- Mobile encrypted storage: disabled

No sample data, snapshot, shape, duration, or namespace configuration is present.

### Pipeline steps

| Workflow | Trigger | Job | Command | Gate |
|---|---|---|---|---|
| LWC lint | Manual or local developer invocation | ESLint | `npm run lint` | ESLint exit status |
| Unit test | Manual or local developer invocation | LWC Jest | `npm test` (runs `npm run test:unit`) | Jest exit status |
| Unit test watch | Manual local invocation | LWC Jest watch | `npm run test:unit:watch` | Developer stops watch process |
| Unit test debug | Manual local invocation | LWC Jest debug | `npm run test:unit:debug` | Debug process result |
| Unit test coverage | Manual local invocation | LWC Jest coverage | `npm run test:unit:coverage` | Coverage command exit status |
| Formatting | Manual or lint hook | Prettier | `npm run prettier` or `npm run prettier:verify` | Prettier exit status |
| CI/CD | Not configured | Not configured | No `.github/workflows/*` files | None |

No GitHub Actions or other CI/CD workflow touching Salesforce is present in the current repository.

### Tooling and hooks

Root `package.json` defines the repository scripts shown above. It also defines:

- `prepare`: `husky || true`
- `precommit`: `lint-staged`
- A lint-staged rule that formats metadata and source files with Prettier.
- A lint-staged rule that runs `sfdx-lwc-jest -- --bail --findRelatedTests --passWithNoTests` for changed `lwc/**` paths.

No `.husky/` directory or hook scripts are present in the working tree, even though Husky and lint-staged are configured as npm dependencies. `prepare` will attempt to initialize Husky if dependencies are installed, but no repository hook currently exists.

No Salesforce CLI plugin hooks are configured in `sfdx-project.json` or repository scripts. The project name, scratch definition, and local alias are the only CLI-target configuration found.

### Tests

The source tree contains 26 Apex classes whose names end in `Test` or include `Test`/`TestFactory` patterns, and the manifest declares `ApexTestSuite` member `TestSuite`. There is no repository script that invokes an Apex test suite or specifies `--test-level`.

No LWC `__tests__` directories were found in the source tree. Jest is available through `@salesforce/sfdx-lwc-jest`, and lint-staged can run related Jest tests for changed LWC files.

### Local setup

Minimum commands, based on the repository configuration:

```bash
npm install
sf org login web
sf org create scratch --definition-file config/project-scratch-def.json --alias <scratch-alias>
sf project deploy start --source-dir force-app --target-org <scratch-alias>
npm run lint
npm run prettier:verify
npm test
npm run test:unit:coverage
```

The local alias `sandbox` is already recorded for CLI use:

```bash
sf project deploy start --source-dir force-app --target-org sandbox
```

Scratch-org creation and deploy commands are standard CLI examples; the repository itself does not supply wrapper scripts for them.

## Risks

- ⚠️ **No CI/CD or validation step:** source changes can reach an org without automated validation or dry-run deployment.
- ⚠️ **No configured promotion path:** UAT and production environments, release approval, and quick-deploy behavior are absent.
- ⚠️ **No production test level:** no `--test-level` or Apex test-run configuration is recorded for production.
- ⚠️ **Manual target selection:** developers must select the target org themselves; misspelled or incorrect aliases could cause unintended deployments.
- ⚠️ **Installed packages not automated:** manifest entries for `sf_com_apps` and `slackv2` do not include dependency-install commands.
- ⚠️ **Hook bootstrap incomplete:** `prepare` references Husky, but no `.husky/` hook directory is present, so lint-staged behavior may not run in a fresh checkout.
- ⚠️ **Manifest exclusion risk:** `.forceignore` excludes every `jsconfig.json` and `.eslintrc.json`; verify this is intentional for each LWC/Aura environment.
- ⚠️ **No Apex test command:** despite 26 test classes and a manifest test suite, no package script documents the Apex test run or test level.

## Related docs

- [Salesforce app overview](../org-index.md)
- No specialist Apex or UI documentation was found for linking.

_Generated by sf-deployment-doc on 2026-12-14 from main/af966c6._
