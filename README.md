# Salesforce Delta Pipeline

`SfOrgValidateDeploy` validates or deploys a Salesforce metadata delta. Install extension **1.0.8** (publisher `GouravPragvamsaPwC`) from the `vsix` folder. The task name in YAML is `SfOrgValidateDeploy@1`.

How to install it in Azure DevOps, store the JWT key, and create the pipeline: [Set up the pipeline in Azure DevOps](docs/azure-devops-setup.md).

The pipeline that sets every input is [pipelines/example-azure-pipelines.yml](pipelines/example-azure-pipelines.yml). Repository: [Salesforce Delta Pipeline](https://github.com/WryCathedral/SF_Delta_Deployment).

## What the task does

1. Fetches full git history when the checkout is shallow, so `HEAD~1` exists.
2. Installs the latest stable Salesforce CLI unless you pin a version or skip installation.
3. Installs `sfdx-git-delta`, and installs Code Analyzer when that option is on for a validation run.
4. Downloads the JWT or Auth URL secure file selected on the task.
5. Builds the delta between `deltaFromRef` and `deltaToRef` (default `HEAD~1`..`HEAD`). Paths listed in the repository `.forceignore` are excluded from that delta. The log then prints the full contents of `package/package.xml` and `destructiveChanges/destructiveChanges.xml` under the **Delta package generated.** banner.
6. On validation only, optionally scans the delta with Code Analyzer.
7. Expands Flow deletions to every flow version that exists in the target org (see [Deleting flows](#deleting-flows)).
8. Validates (`--dry-run`) or deploys `package/package.xml`, including destructive changes when the delta produced them. On a sandbox, the selected Apex test level runs only when the delta contains a metadata type you listed (default `ApexClass`, `ValidationRule`, `Flow`). A production org runs that test level for every delta.
9. Publishes the delta package and Code Analyzer report even when validation, deployment, or the scan fails.
10. Writes a one-sentence status banner after each step. Validation and deployment each report succeeded, failed, or canceled, and list rejected components.

`operationMode: auto` validates when a pull request **targets** `targetBranch`, and deploys when a non-PR build runs on that same branch. Other branches are skipped. Code Analyzer does not run on deploy. A task cannot add pipeline stages or jobs.

## Deleting flows

From Metadata API 44 onward, a destructive change that names a Flow by API name alone fails with `insufficient access rights on cross-reference id`. Each version has to be named `ApiName-N`.

Before every validation and deployment, the task reads `destructiveChanges.xml` and handles each `Flow` member that has no version suffix:

1. It queries the target org through the Tooling API (`sf data query --use-tooling-api`) for every version of that flow.
2. It rewrites the member into one entry per version, for example `Account_Flow` becomes `Account_Flow-1`, `Account_Flow-2`, and `Account_Flow-3`.
3. Members that already end in `-N` are left as they are. Other metadata types are not touched.
4. A flow that has no versions in the org is dropped from the manifest, so a re-run after a successful delete does not fail. If that leaves nothing to deploy and `package.xml` is empty too, the task logs `No components remain after Flow version expansion` and skips the org operation.

The log shows the manifest before and after the rewrite, and the delta artifact gets an extra `destructiveChanges_flow-versions_<timestamp>.xml` with what was actually sent to the org. No input is needed. If the Tooling API query fails, the task stops before deploying and still publishes the delta artifact. The login user must be able to query `Flow` through the Tooling API.

This is the same fix as `version-flow-destructive.js` in the LSCCRM `.azure` folder, built into the task.

## Tests

These run on Windows with Windows PowerShell 5.1 and Node.js. They do not need a Salesforce org.

```powershell
# Unit tests for the manifest display and the Flow version expansion
powershell -NoProfile -File tests/Test-FlowDestructive.ps1

# Runs the whole task against a temporary git repo with a fake sf CLI.
# -BaselineRef compares the sf calls with an earlier version of the task.
powershell -NoProfile -File tests/Test-EndToEnd.ps1 -BaselineRef <git ref>
```

## Release notes

- **1.0.8**: runs the selected Apex tests on a sandbox only when the delta contains a listed metadata type (`ApexClass`, `ValidationRule`, and `Flow` by default). Production runs that test level for every delta. sfdx-git-delta uses the repository `.forceignore`, so the separate `ignoreFile` input is removed. Pipeline runs are named `Validate_develop_20251015.1` or `Deploy_develop_20251015.1`.
- **1.0.7**: prints `package.xml` and `destructiveChanges.xml` in the log, and expands Flow deletions to every version.
- **1.0.6**: downloads the JWT or Auth URL secure file inside the task, reports validation and deployment status, and checks per-class Apex coverage.

## Set up a pipeline

1. Install **1.0.8** in **Organization settings → Extensions**.
2. Create a variable group, for example `QA-Org`, with `alias`, `client_id`, and `username`.
3. Upload the unencrypted PEM private key, or an Auth URL file, under **Pipelines → Library → Secure files**, and authorize the pipeline to use it.
4. Add the YAML from [pipelines/example-azure-pipelines.yml](pipelines/example-azure-pipelines.yml). Set `targetBranch`, the variable group, and `jwtKeySecureFile` to your secure file name.
5. Set the job timeout higher than `deployWaitTime` (default 120 minutes). The example uses 180 minutes.

Use `ubuntu-latest` or `windows-latest`. Both include PowerShell 7. For JWT, `orgType: sandbox` logs in at `https://test.salesforce.com` and `orgType: production` logs in at `https://login.salesforce.com`, unless `instance_url` is set.

For an Auth URL, set `authMethod: authUrl` and `sfdxAuthUrlSecureFile` to the secure file name. Leave the JWT inputs unused.

## Inputs

Required for the default JWT pipeline: `operationMode`, `alias`, `authMethod`, `orgType`, `client_id`, `username`, `jwtKeySecureFile` (or an existing key path), `targetBranch`, `validateTestLevel`, and `deployTestLevel`.

| Input | Required | Default | What you enter |
|---|---|---|---|
| `operationMode` | Yes | `auto` | `auto`, `validate`, or `deploy`. |
| `alias` | Yes | `$(alias)` | Salesforce CLI org alias used after login and as `--target-org`. |
| `authMethod` | Yes | `jwt` | `jwt` or `authUrl`. |
| `orgType` | Yes | `sandbox` | `sandbox` or `production`. For JWT, selects the login host when `instance_url` is blank. Production always runs the selected Apex tests. |
| `client_id` | Yes for JWT | `$(client_id)` | Connected app consumer key. |
| `username` | Yes for JWT | `$(username)` | Salesforce username for the JWT user. |
| `instance_url` | No | empty | Optional `--instance-url`, such as a My Domain URL. |
| `jwtKeySecureFile` | Yes for JWT unless a path is set | empty | Secure file from **Pipelines → Library → Secure files**. The task downloads that file id. |
| `jwt_key_file` | No | empty | Path when a previous step already downloaded the key. |
| `jwt_token_path` | No | empty | If this path exists, it is used instead of the secure file. |
| `sfdxAuthUrlSecureFile` | One Auth URL source when `authMethod` is `authUrl` | empty | Secure file containing one `force://...` line. |
| `sfdx_auth_url_file` | No | empty | Path to an Auth URL file. |
| `sfdx_auth_url` | No | empty | Auth URL secret. Used when no Auth URL file is set. Prefer a secure file. |
| `sfCliVersion` | No | empty | Blank installs `@salesforce/cli@latest`. Set a version only to pin one. |
| `skipInstallSfCli` | No | `false` | Skip CLI install when `sf` is already on the agent. |
| `deltaFromRef` | No | `HEAD~1` | Git ref for `sfdx-git-delta --from`. |
| `deltaToRef` | No | `HEAD` | Git ref for `--to`. |
| `targetBranch` | Yes for `auto` | `develop` | Branch that pull requests validate against and that post-merge builds deploy. |
| `validateTestLevel` | Yes | `NoTestRun` | `NoTestRun`, `RunRelevantTests`, `RunLocalTests`, `RunAllTestsInOrg`, or `RunSpecifiedTests`. On a sandbox this runs only when the delta contains a type in `testTriggerMetadataTypes`. |
| `validateSpecifiedTests` | When validate level is `RunSpecifiedTests` | empty | Comma-separated Apex test class names. |
| `deployTestLevel` | Yes | `NoTestRun` | Same five values as the validate level. The sandbox metadata-type gate applies here too. |
| `deploySpecifiedTests` | When deploy level is `RunSpecifiedTests` | empty | Comma-separated Apex test class names. |
| `testTriggerMetadataTypes` | No | `ApexClass,ValidationRule,Flow` | Comma or line separated metadata types. When one of these is in `package.xml` or `destructiveChanges.xml`, the selected test level runs. Otherwise a sandbox uses `NoTestRun`. Production ignores this list. Leave blank to always use the selected test level. |
| `codeCoveragePercent` | No | empty, which means 75 | Whole number from 0 to 100. Every Apex class in the test run must meet it. Skipped for `NoTestRun`. |
| `deployWaitTime` | No | `120` | Minutes passed to `sf project deploy start --wait`. |
| `ignoreWarnings` | No | `false` | Add `--ignore-warnings` on validate and deploy. |
| `ignoreConflicts` | No | `true` | Add `--ignore-conflicts` on deploy only. |
| `runCodeAnalyzer` | No | `false` | Scan delta sources during validation. |
| `useCustomPmdRuleset` | No | `false` | Use a PMD ruleset instead of the default rule selector. |
| `pmdRulesetPath` | When custom PMD is on | empty | Path to the PMD ruleset XML. |
| `codeAnalyzerRuleSelector` | No | `all` | `--rule-selector` when custom PMD is off. |
| `codeAnalyzerSeverityThreshold` | No | `2` | `--severity-threshold` for the scan. |
| `enforceSeverityGate` | No | `true` | Fail when any finding severity is greater than `maxAllowedSeverity`. |
| `maxAllowedSeverity` | No | `2` | Highest numeric severity that still passes. |
| `publishDeltaArtifact` | No | `true` | Publish the delta package even when the org operation fails. |
| `deltaArtifactName` | No | `Delta-Package` | Artifact name. The example uses `$(Build.DefinitionName)-Delta-Package`. |
| `publishCodeAnalyzerArtifact` | No | `false` | Publish the scan report even when the scan fails. |
| `codeAnalyzerArtifactName` | No | `sf-code-analyzer` | Artifact name. The example uses `$(Build.DefinitionName)-Code-Analyzer`. |

Field-level help is also on the task in the pipeline editor. The setup guide explains secure-file permissions, checkout credentials, job timeout, and the JWT connected app.
