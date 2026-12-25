# Dependency Security Exception Register

## 1. Purpose

This document maintains a record of known dependency vulnerabilities, upstream security concerns, dependency compatibility exceptions, and associated remediation decisions within Yak Ledger.

An accepted security exception does not indicate that a vulnerability has been resolved or that an affected dependency is inherently safe. Exceptions are time-limited, subject to review, and must include documented justification and mitigation requirements.

Temporary acceptance authorizes continued development within the documented scope. It does not independently authorize production deployment.

## 2. Security Policy

- Production dependencies must have zero known vulnerabilities.
- Security exceptions must reference specific advisory identifiers when available.
- Security concerns without published advisory identifiers must receive a unique internal exception identifier.
- New vulnerabilities require independent assessment and approval.
- Security advisories must not be globally suppressed.
- Node.js security-related deprecation warnings must not be suppressed to conceal underlying issues.
- Accepted exceptions must be reviewed every 30 days.
- Expired exceptions require explicit renewal or remediation.
- Dependency overrides must be narrowly scoped, documented, and regression-tested.
- Major-version dependency overrides require explicit compatibility assessment and approval.
- Development and testing servers must not be publicly exposed.
- CI/CD environments must use isolated execution and least-privilege credentials.
- Production deployment artifacts must be inspected for unintended inclusion of vulnerable development tooling.
- Successful regression testing does not independently establish the absence of security vulnerabilities.
- Dependency exceptions must be reassessed whenever application architecture, dependency usage, or deployment infrastructure changes.

## 3. Current Security Baseline

**Assessment date:** 2026-12-25

**Final post-regression audit:** Completed — 2026-12-25; matches approved exception baseline

### 3.1 Dependency Security Audit

The following results represent the final post-regression dependency security audits completed on 2026-12-25.

| Severity  | Full dependency audit | Production dependency audit |
| --------- | --------------------: | --------------------------: |
| Critical  |                     0 |                           0 |
| High      |                     2 |                           0 |
| Moderate  |                    11 |                           0 |
| Low       |                     0 |                           0 |
| **Total** |                **13** |                       **0** |

The final full audit matched all 13 accepted advisory identifiers. All reported affected paths were classified as development dependencies. The deprecation audit reported five distinct packages across six deprecated versions, and peer verification reported the two previously accepted EMNAPI warnings. No unexpected findings were identified.

### 3.2 Development Environment

| Component                    | Version |
| ---------------------------- | ------- |
| Node.js                      | 24.24.0 |
| pnpm                         | 12.30.1 |
| Nx                           | 24.2.1  |
| Angular                      | 22.3.4  |
| Angular build tooling        | 22.3.2  |
| Webpack                      | 5.110.3 |
| Webpack Dev Server           | 6.4.1   |
| Vite                         | 8.3.8   |
| Vitest                       | 4.1.12  |
| Jest                         | 30.5.2  |
| Development operating system | macOS   |
| Development architecture     | ARM64   |

### 3.3 Exception Summary

| Identifier | Description                                       | Status               | Next review |
| ---------- | ------------------------------------------------- | -------------------- | ----------- |
| SEC-001    | Transitive development dependency vulnerabilities | Approved — Temporary | 2027-01-24  |
| SEC-002    | Nx static file server shell argument handling     | Approved — Temporary | 2027-01-24  |
| DEP-001    | Targeted minimatch dependency override            | Approved — Temporary | 2027-01-24  |
| DEP-002    | Deprecated transitive dependencies                | Approved — Temporary | 2027-01-24  |
| DEP-003    | EMNAPI peer dependency incompatibility warnings   | Approved — Temporary | 2027-01-24  |

SEC identifiers represent security exceptions.

DEP identifiers represent dependency maintenance and compatibility exceptions.

The SEC-002 warning is separate from the 13 published security advisories recorded under SEC-001.

## 4. Approved Security Exceptions

### 4.1 SEC-001 — Transitive Development Dependencies

| Attribute                           | Value                                        |
| ----------------------------------- | -------------------------------------------- |
| Status                              | Approved — Temporary                         |
| Approved by                         | Project owner                                |
| Responsible owner                   | Project maintainer                           |
| Approval date                       | 2026-12-25                                   |
| Next review date                    | 2027-01-24                                   |
| Expiration date                     | 2027-01-24                                   |
| Review interval                     | 30 days                                      |
| Advisory count                      | 13                                           |
| Scope                               | Development, build, and testing dependencies |
| Production deployment authorization | Not granted                                  |

#### 4.1.1 Affected Dependencies

| Package   | Affected installed versions |  High | Moderate | Remediation target |
| --------- | --------------------------- | ----: | -------: | ------------------ |
| domutils  | 3.2.2                       |     2 |        4 | 4.1.0              |
| css-what  | 7.0.0                       |     0 |        3 | 8.1.0              |
| minimatch | 9.0.9, 10.2.6               |     0 |        2 | 11.0.10            |
| glob      | 10.5.0, 13.0.7              |     0 |        2 | 14.0.6             |
| **Total** |                             | **2** |   **11** |                    |

The remediation targets represent identified patched versions. They do not authorize direct major-version overrides or establish that those versions are compatible with their respective upstream consumers.

#### 4.1.2 Accepted Advisories

| Advisory ID         | Package   | Severity | Description                                      |
| ------------------- | --------- | -------- | ------------------------------------------------ |
| GHSA-42h4-gpjh-8xhf | domutils  | High     | Excessive CPU consumption in removeSubsets()     |
| GHSA-67qx-9g9r-35qr | domutils  | High     | Excessive memory allocation in getFeed()         |
| GHSA-qx47-vpjg-465w | domutils  | Moderate | Quadratic search complexity                      |
| GHSA-f3vc-4w2g-4762 | domutils  | Moderate | Stack overflow during text extraction            |
| GHSA-5pwf-qwq7-cwxj | domutils  | Moderate | Stack overflow during node searches              |
| GHSA-pvqx-4ghw-x6gp | domutils  | Moderate | Inefficient node position comparisons            |
| GHSA-4x64-245j-54h4 | css-what  | Moderate | Potential CSS injection or selector scope escape |
| GHSA-2xp8-p559-r942 | css-what  | Moderate | Parser stack overflow                            |
| GHSA-9j36-46c5-8qff | css-what  | Moderate | Serialization stack overflow                     |
| GHSA-g3hv-75wg-m249 | minimatch | Moderate | Denial of service through pattern amplification  |
| GHSA-c859-jr93-m5j4 | minimatch | Moderate | Incorrect pattern escaping                       |
| GHSA-3g3m-2fjr-6pw4 | glob      | Moderate | Filesystem traversal cancellation bypass         |
| GHSA-qxr8-q827-836c | glob      | Moderate | Unbounded ignore-pattern expansion               |

Advisory details are available through the GitHub Advisory Database:

https://github.com/advisories

Acceptance applies only to the specifically listed advisories and assessed dependency paths. Newly disclosed advisories affecting the same packages require independent assessment.

#### 4.1.3 Dependency Origins

The affected dependencies originate primarily from the following development tooling.

**Build tooling:**

- Webpack
- minimizer-webpack-plugin
- cssnano
- cssnano-preset-default
- postcss-svgo
- SVGO
- css-select

**Testing tooling:**

- Jest
- Jest runtime
- Babel coverage instrumentation
- test-exclude
- glob

These dependency chains are associated with development, build, and testing operations.

#### 4.1.4 Risk Assessment

The identified vulnerabilities primarily concern resource exhaustion, stack exhaustion, inefficient processing, filesystem traversal cancellation, and incorrect handling of CSS selectors or file-matching patterns.

Direct exposure through the production application is currently assessed as limited because:

- The affected dependency paths are classified as development dependencies.
- The most recent production-only dependency audit reports zero known vulnerabilities.
- The current application architecture does not intentionally expose these development tools through public application endpoints.

Residual risks include:

- Processing malicious or excessively complex source files.
- Processing untrusted SVG, CSS, or other structured build inputs.
- Resource exhaustion during automated builds or testing.
- Incorrect file matching during testing and coverage operations.
- Compromised or malicious contributions to the source repository.
- Unintentional inclusion of development dependencies in deployment artifacts.

Function-level reachability and final production artifact composition have not yet been independently verified.

The absence of reported production dependency vulnerabilities does not establish that development tooling is free from security risk.

#### 4.1.5 Acceptance Justification

The affected packages are transitive dependencies managed by established build and testing frameworks.

Forcing patched major versions through dependency overrides may introduce compatibility problems because upstream packages currently declare dependency ranges that do not include the required patched versions.

Replacing the existing build or testing architecture solely to eliminate these advisories is not currently considered proportionate to the assessed exposure.

The existing Webpack build architecture and Jest API end-to-end testing infrastructure are therefore retained.

Temporary acceptance is authorized, subject to the mitigation, verification, and expiration requirements documented in this register.

#### 4.1.6 Required Mitigations

- Retain visibility of all accepted advisories in dependency audit output.
- Do not introduce additional major-version overrides without compatibility assessment and approval.
- Restrict development tooling to trusted development environments.
- Review source changes and external assets before integration.
- Prevent public exposure of development servers.
- Configure appropriate execution timeouts and resource limits in future CI/CD pipelines.
- Restrict CI/CD credentials and access permissions.
- Isolate untrusted pull request execution from privileged deployment environments.
- Verify production dependency composition before deployment.
- Reassess exceptions whenever dependency usage or application architecture changes.

#### 4.1.7 Remediation Criteria

This exception may be closed when:

- Compatible upstream dependency updates resolve the affected advisories.
- The updated dependencies pass applicable regression tests.
- Dependency audits confirm that the corresponding advisories are no longer present.

Individual advisories may be removed from the exception register as they are resolved, provided the resolution is recorded in the review history.

### 4.2 SEC-002 — Nx Static File Server Shell Argument Handling

| Attribute                           | Value                              |
| ----------------------------------- | ---------------------------------- |
| Status                              | Approved — Temporary               |
| Approved by                         | Project owner                      |
| Responsible owner                   | Project maintainer                 |
| Approval date                       | 2026-12-25                         |
| Next review date                    | 2027-01-24                         |
| Expiration date                     | 2027-01-24                         |
| Review interval                     | 30 days                            |
| Package                             | @nx/web                            |
| Affected installed version          | 24.2.1                             |
| Warning identifier                  | DEP0190                            |
| Vulnerability class                 | Potential command injection        |
| Assessed current risk               | Low — Conditional                  |
| Scope                               | Development and end-to-end testing |
| Production deployment authorization | Not granted                        |

#### 4.2.1 Description

The Nx static file server executor invokes Node.js `execFileSync()` with an argument array and `shell: true`.

This implementation triggers Node.js deprecation warning DEP0190 because arguments passed through a shell are concatenated rather than safely escaped.

The implementation may introduce command injection risks when supplied with untrusted arguments.

The warning was identified during web end-to-end regression testing using Node.js 24.24.0.

#### 4.2.2 Technical Evidence

The responsible implementation was identified using Node.js deprecation stack tracing.

**Affected implementation:**

`node_modules/@nx/web/dist/src/executors/file-server/file-server.impl.js`

**Affected function call:** Approximately line 169 in version 24.2.1.

```javascript
const args = getBuildTargetCommand(buildTarget, options, context);

execFileSync(pmc.exec, args, {
  stdio: [0, 1, 2],
  shell: true,
  windowsHide: true,
});
```

The argument construction function derives command arguments from:

- Hardcoded Nx command arguments.
- Workspace project names.
- Workspace target names.
- Workspace configuration names.
- Developer-controlled executor options.
- Optional parallel execution settings.

The current resolved static server configuration is:

```json
{
  "executor": "@nx/web:file-server",
  "options": {
    "buildTarget": "web:build",
    "port": 4200,
    "staticFilePath": "dist/apps/web/browser",
    "spa": true
  }
}
```

The resulting build command is effectively:

```bash
pnpm exec nx run web:build
```

#### 4.2.3 Exposure Assessment

The current Yak Ledger implementation constructs build arguments from trusted workspace configuration and developer-controlled executor options.

No application-user-controlled argument sources or production runtime execution paths have been identified.

The current assessed exposure is limited to development and testing infrastructure.

The conditional low-risk classification applies specifically to the inspected Yak Ledger configuration. It does not establish that the upstream implementation is inherently secure or that other configurations are unaffected.

The warning is not counted as an additional published security advisory in the dependency audit baseline.

#### 4.2.4 Acceptance Justification

The affected implementation belongs to upstream Nx tooling rather than Yak Ledger application source code.

The existing web end-to-end tests successfully completed using the inspected configuration.

No functional regression or application-level command injection path has been identified.

Replacing the static file server, modifying installed dependency files, or downgrading Node.js is not currently considered proportionate to the assessed exposure.

Temporary acceptance is authorized subject to the documented compensating controls and expiration requirements.

#### 4.2.5 Required Mitigations

- Restrict executor arguments to trusted workspace configuration.
- Do not construct build commands from application-user input.
- Do not interpolate untrusted external input into executor arguments.
- Do not expose development or testing servers publicly.
- Apply least-privilege execution principles to future CI/CD environments.
- Isolate untrusted build execution from privileged credentials.
- Preserve visibility of Node.js deprecation warnings.
- Reassess exposure when introducing new build or deployment infrastructure.
- Retain Node.js 24.24.0 as the current development baseline.
- Verify production deployment dependency composition before deployment.

#### 4.2.6 Remediation Criteria

This exception may be closed when:

- An upstream Nx correction resolves the unsafe shell argument handling.
- A compatible corrected version has been installed.
- Applicable regression tests pass.
- The affected execution path no longer produces DEP0190.
- The implementation correction has been verified.

The absence of the warning alone is not sufficient evidence of remediation if the underlying execution path has changed or the warning has been suppressed.

Do not manually modify installed dependency files, suppress the warning, or downgrade Node.js solely to conceal the issue.

## 5. Dependency Maintenance and Compatibility Exceptions

The following exceptions concern dependency maintenance and compatibility rather than independently accepted published security advisories.

These exceptions follow the same 30-day review and explicit renewal requirements as security exceptions.

### 5.1 DEP-001 — Targeted minimatch Dependency Override

| Attribute               | Value                |
| ----------------------- | -------------------- |
| Status                  | Approved — Temporary |
| Approved by             | Project owner        |
| Responsible owner       | Project maintainer   |
| Approval date           | 2026-12-25           |
| Next review date        | 2027-01-24           |
| Expiration date         | 2027-01-24           |
| Package                 | minimatch            |
| Original version        | 11.0.8               |
| Override version        | 11.0.10              |
| Configuration file      | pnpm-workspace.yaml  |
| Regression verification | Passed               |

#### 5.1.1 Description

A narrowly scoped dependency override was introduced to replace vulnerable instances of minimatch 11.0.8 with version 11.0.10.

The override is defined in the workspace configuration:

```yaml
overrides:
  'minimatch@11.0.8': '11.0.10'
```

The override applies only to the specified affected version.

Older minimatch major versions remain present through other dependency chains and are covered by SEC-001 where applicable.

#### 5.1.2 Acceptance Justification

The override remains within the same major and minor release series and avoids forcing incompatible major-version upgrades across unrelated dependency consumers.

The override was followed by successful dependency installation, workspace validation, linting, TypeScript checking, unit testing, production builds, and end-to-end regression testing.

The dependency audit following installation reported a reduction from 14 to 13 outstanding advisories.

#### 5.1.3 Required Mitigations

- Retain the narrowly scoped version selector.
- Do not expand the override to unrelated minimatch versions.
- Do not introduce additional overrides without independent assessment.
- Review upstream dependency declarations every 30 days.
- Repeat applicable regression tests whenever the override changes.

#### 5.1.4 Removal Criteria

Remove the override when upstream dependency declarations and the resolved dependency graph adopt an appropriately patched version without requiring the override.

Following removal:

- Regenerate the lockfile.
- Verify frozen lockfile installation.
- Repeat dependency security audits.
- Repeat applicable regression tests.
- Confirm that the previously remediated vulnerability has not been reintroduced.

### 5.2 DEP-002 — Deprecated Transitive Dependencies

| Attribute                    | Value                |
| ---------------------------- | -------------------- |
| Status                       | Approved — Temporary |
| Approved by                  | Project owner        |
| Responsible owner            | Project maintainer   |
| Approval date                | 2026-12-25           |
| Next review date             | 2027-01-24           |
| Expiration date              | 2027-01-24           |
| Distinct deprecated packages | 5                    |
| Deprecated package versions  | 6                    |

#### 5.2.1 Affected Dependencies

| Package               | Installed deprecated version | Primary dependency origin                    |
| --------------------- | ---------------------------- | -------------------------------------------- |
| dts-resolver          | 3.0.0                        | Angular build tooling / rolldown-plugin-dts  |
| glob                  | 10.5.0                       | Jest coverage tooling / test-exclude         |
| glob                  | 13.0.7                       | Jest runtime                                 |
| memfs                 | 3.6.0                        | Nx Webpack / fork-ts-checker-webpack-plugin  |
| node-abort-controller | 3.1.1                        | Nx Webpack / fork-ts-checker-webpack-plugin  |
| whatwg-encoding       | 2.0.0                        | Nx web / http-server / html-encoding-sniffer |

#### 5.2.2 Risk Assessment

Package deprecation indicates that a package or version is no longer recommended or maintained according to its published deprecation notice.

Deprecation does not independently establish that a package contains a security vulnerability.

However, deprecated dependencies may introduce:

- Reduced upstream maintenance.
- Delayed security corrections.
- Future runtime incompatibilities.
- Increased dependency maintenance costs.
- Dependence on obsolete implementations.

Published security advisories affecting these packages remain subject to the security exception process independently of their deprecation status.

#### 5.2.3 Acceptance Justification

The identified deprecated dependencies are transitive dependencies managed by upstream build and testing frameworks.

Direct replacement or forced major-version upgrades may introduce compatibility problems.

All existing automated regression tests have passed with the current dependency graph.

Temporary retention is approved while compatible upstream replacements are monitored.

#### 5.2.4 Remediation Criteria

- Monitor upstream dependency updates.
- Prefer supported replacements adopted by upstream maintainers.
- Avoid introducing new direct dependencies on deprecated packages.
- Repeat dependency deprecation audits during scheduled reviews.
- Close individual entries when the deprecated versions are no longer present.
- Repeat applicable regression testing following remediation.

### 5.3 DEP-003 — EMNAPI Peer Dependency Warnings

| Attribute                 | Value                                    |
| ------------------------- | ---------------------------------------- |
| Status                    | Approved — Temporary                     |
| Approved by               | Project owner                            |
| Responsible owner         | Project maintainer                       |
| Approval date             | 2026-12-25                               |
| Next review date          | 2027-01-24                               |
| Expiration date           | 2027-01-24                               |
| Warning count             | 2                                        |
| Primary dependency origin | Angular build tooling / OXC WASM binding |

#### 5.3.1 Affected Dependencies

| Package         | Installed version on affected path | Required peer dependency range         |
| --------------- | ---------------------------------- | -------------------------------------- |
| @emnapi/core    | 2.0.0-alpha.6                      | ^1.7.1 or 2.0.0-beta.2 or 2.0.0-beta.3 |
| @emnapi/runtime | 2.0.0-alpha.6                      | ^1.7.1 or 2.0.0-beta.2 or 2.0.0-beta.3 |

The incompatible peer dependency declarations originate from:

- `@angular/build@22.3.2`
- `@oxc-parser/binding-wasm32-wasi@0.158.0`
- `@napi-rs/wasm-runtime@1.2.7`

Other compatible EMNAPI versions exist within separate dependency paths.

The warning concerns the specific incompatible resolution described above rather than every installed instance of EMNAPI.

#### 5.3.2 Risk Assessment

The affected OXC WASM binding declares EMNAPI versions that do not satisfy the peer dependency range declared by its WASM runtime dependency.

Potential risks include:

- WASM initialization failures.
- Build tooling incompatibilities.
- Platform-specific execution failures.
- Unexpected behavior when native bindings are unavailable.
- Future dependency resolution failures.

The current development environment uses macOS ARM64.

Successful local regression testing does not establish compatibility across Linux, Windows, other processor architectures, or WASM fallback execution paths.

#### 5.3.3 Acceptance Justification

The incompatibility originates from upstream dependency declarations.

Independently overriding the EMNAPI versions or replacing Angular's selected OXC binding may introduce additional compatibility risks.

The current environment successfully completed all existing regression tests.

Temporary acceptance is approved pending compatible upstream dependency corrections.

#### 5.3.4 Required Mitigations

- Do not suppress peer dependency warnings.
- Do not independently override EMNAPI packages.
- Monitor Angular, OXC, and WASM runtime dependency updates.
- Repeat peer dependency verification during scheduled reviews.
- Validate the dependency graph in the future Linux CI/CD environment.
- Reassess the exception if WASM fallback execution becomes necessary.

#### 5.3.5 Remediation Criteria

This exception may be closed when:

- Compatible upstream dependency declarations are available.
- The corrected dependency graph installs successfully.
- Peer dependency verification no longer reports the identified incompatibilities.
- Applicable regression tests pass.
- Required development and CI/CD environments have been verified.

## 6. Supporting Architectural Decisions

### 6.1 Webpack Build Architecture

**Decision date:** 2026-12-25

**Status:** Approved

The existing Webpack-based NestJS build architecture is retained.

Webpack is required by the current API build and development serve configuration.

The Angular web application uses Angular build tooling independently of the API's Webpack configuration.

Replacing the API build architecture solely to eliminate transitive development dependency advisories is outside the current remediation scope.

Alternative build architectures may be evaluated through a separate architectural initiative.

### 6.2 API End-to-End Testing Framework

**Decision date:** 2026-12-25

**Status:** Approved

Jest is retained for API end-to-end testing.

Vitest remains the unit testing framework for the API and web applications.

API end-to-end testing must use the Nx `e2e` target rather than invoking the inferred Jest `test` target without its required server orchestration.

### 6.3 Playwright Browser Provisioning

**Decision date:** 2026-12-25

**Status:** Approved

Playwright browser binaries will be provisioned explicitly rather than installed automatically by Nx task orchestration.

The Nx Playwright plugin configuration retains:

```json
{
  "installBrowsers": false
}
```

Local browser provisioning:

```bash
pnpm exec playwright install
```

Recommended future Linux CI/CD browser provisioning:

```bash
pnpm exec playwright install --with-deps
```

Browser provisioning must be included explicitly in future CI/CD pipeline configuration.

This decision provides deliberate control over browser installation, network activity, and testing environment preparation.

Automatic browser installation compatibility has not been fully evaluated because explicit provisioning was selected as the preferred architecture.

### 6.4 Development Runtime

**Decision date:** 2026-12-25

**Status:** Approved

Node.js 24.24.0 remains the current development runtime.

Node.js versions must remain aligned with the repository's declared runtime configuration.

Developers must verify the active Node.js version when opening new terminal sessions or switching development environments.

Runtime downgrades must not be used solely to conceal dependency warnings.

## 7. Regression Verification

**Verification date:** 2026-12-25

**Environment:** macOS ARM64

**Branch:** chore/dependency-remediation

### 7.1 Verification Summary

| Verification                               | Result                                |
| ------------------------------------------ | ------------------------------------- |
| Node.js version verification               | Passed                                |
| pnpm version verification                  | Passed                                |
| Nx version verification                    | Passed                                |
| Frozen lockfile installation               | Passed                                |
| Lockfile supply-chain policy validation    | Passed                                |
| Nx workspace reset                         | Passed                                |
| Nx project discovery                       | Passed                                |
| Nx project dependency graph                | Passed                                |
| Workspace linting                          | Passed                                |
| TypeScript type checking                   | Passed                                |
| API unit testing                           | 2/2 passed                            |
| Web unit testing                           | 1/1 passed                            |
| API production build                       | Passed                                |
| Web production build                       | Passed with warning                   |
| API end-to-end testing                     | 1/1 passed                            |
| Web end-to-end testing                     | 3/3 passed                            |
| Final full dependency security audit       | Verified — 13 accepted advisories     |
| Final production dependency security audit | Verified — 0 reported vulnerabilities |
| Final dependency deprecation audit         | Verified — 5 packages, 6 versions     |
| Final peer dependency verification         | Verified — 2 accepted warnings        |
| Production deployment artifact inspection  | Pending                               |

**Total automated tests passed:** 7/7

All existing automated tests completed successfully without relying on cached Nx test results.

These results establish compatibility within the current regression coverage and development environment. They do not establish complete application security or compatibility across all deployment environments.

### 7.2 Verification Commands

#### Environment Verification

```bash
node --version
pnpm --version
pnpm exec nx --version
```

#### Frozen Lockfile Installation

```bash
pnpm install --frozen-lockfile
```

#### Nx Workspace Validation

```bash
pnpm exec nx reset
pnpm exec nx show projects
pnpm exec nx graph
```

#### Linting

```bash
CI=true NX_TUI=false pnpm exec nx run-many -t lint --skip-nx-cache --outputStyle=static
```

#### TypeScript Type Checking

```bash
pnpm exec tsc --noEmit -p apps/api/tsconfig.app.json
pnpm exec tsc --noEmit -p apps/api/tsconfig.spec.json
pnpm exec tsc --noEmit -p apps/web/tsconfig.app.json
pnpm exec tsc --noEmit -p apps/web/tsconfig.spec.json
pnpm exec tsc --noEmit -p apps/api-e2e/tsconfig.spec.json
pnpm exec tsc --noEmit -p apps/web-e2e/tsconfig.json
```

The workspace does not currently expose dedicated Nx `typecheck` targets. TypeScript verification is therefore performed directly against the relevant TypeScript configurations.

Angular production compilation provides additional Angular-specific compilation verification.

#### Unit Testing

```bash
CI=true NX_TUI=false pnpm exec nx run-many -t test -p api web --skip-nx-cache --outputStyle=static
```

#### Production Builds

```bash
CI=true NX_TUI=false pnpm exec nx build api --configuration=production --skip-nx-cache --outputStyle=static
```

```bash
CI=true NX_TUI=false pnpm exec nx build web --configuration=production --skip-nx-cache --outputStyle=static
```

#### API End-to-End Testing

```bash
CI=true NX_TUI=false pnpm exec nx e2e api-e2e --skip-nx-cache --outputStyle=static
```

#### Web End-to-End Testing

```bash
pnpm exec playwright install
```

```bash
CI=true NX_TUI=false pnpm exec nx e2e web-e2e --skip-nx-cache --outputStyle=static
```

To investigate Node.js deprecation warnings:

```bash
CI=true NX_TUI=false NODE_OPTIONS="--trace-deprecation" pnpm exec nx e2e web-e2e --skip-nx-cache --outputStyle=static
```

#### Final Dependency Audits

```bash
pnpm audit
pnpm audit --prod
pnpm audit deprecations
pnpm peers check
pnpm audit --json
```

The full audit reports accepted findings and is not a clean audit. Verification means that the findings match the approved baseline, not that the vulnerabilities have been resolved.

### 7.3 Regression Findings

#### 7.3.1 Angular Component Stylesheet Budget

The generated `nx-welcome.ts` component exceeds its configured stylesheet warning budget.

| Attribute                 | Value                                        |
| ------------------------- | -------------------------------------------- |
| Configured warning budget | 4.00 kB                                      |
| Actual stylesheet size    | 7.03 kB                                      |
| Amount over budget        | 3.03 kB                                      |
| Build result              | Successful                                   |
| Classification            | Non-blocking development scaffolding warning |

The generated welcome component is temporary application scaffolding.

No stylesheet budget increase is authorized solely to eliminate this warning.

The warning should be resolved when the generated welcome component is replaced by the Yak Ledger application shell.

#### 7.3.2 API End-to-End Target Invocation

An initial workspace-wide invocation of the Nx `test` target included the inferred `api-e2e:test` target.

The Jest global setup failed while waiting for an API server that had not been started.

Inspection established that the dedicated `api-e2e:e2e` target declares the required API build and serve dependencies.

Repeating the tests using the dedicated E2E target completed successfully.

No dependency incompatibility was identified as the cause of the initial failure.

Future test orchestration must distinguish unit testing from end-to-end testing.

#### 7.3.3 API End-to-End Process Cleanup

The existing Jest global teardown terminates the process listening on the configured API port.

The current default port is 3000.

This behavior does not independently verify ownership of the process being terminated.

Before running API end-to-end tests, ensure that the configured port is not occupied by an unrelated application.

Future testing infrastructure should evaluate explicit process ownership and lifecycle management.

#### 7.3.4 Web End-to-End Port Isolation

An initial web end-to-end test execution encountered an existing development server listening on port 4200.

The existing process was identified as an older Yak Ledger Nx process using:

- Node.js 22.16.0.
- Nx 24.1.1.

Nx started the static server on port 4201 during the initial execution.

Although all three Playwright tests passed, the initial results were not formally accepted because the exact application instance tested had not been independently established.

The outdated development process was terminated, and ports 4200 and 4201 were confirmed available.

Web end-to-end testing was repeated successfully using the newly generated production build served on port 4200.

All three tests passed, and the static server reported successful shutdown.

The isolated regression results were accepted.

#### 7.3.5 Playwright Existing Server Reuse

The current Playwright configuration permits reuse of an existing server.

This behavior is convenient during local development but requires appropriate environment isolation during regression testing.

Future CI/CD testing infrastructure should evaluate environment-specific server reuse behavior while preserving compatibility with Nx server orchestration.

No Playwright server reuse configuration changes are authorized as part of the current remediation.

#### 7.3.6 Node.js DEP0190

The Nx static file server produces Node.js deprecation warning DEP0190.

The warning has been investigated and temporarily accepted under SEC-002.

#### 7.3.7 Terminal Output Formatting

Some Nx and test runner executions produced incorrectly formatted terminal output.

CI-style execution, disabled Nx terminal UI, and static output formatting were used during subsequent verification.

The underlying terminal formatting cause has not been independently established.

No functional dependency regression has been attributed to this behavior.

## 8. Outstanding Verification and Release Requirements

### 8.1 Completed Verification

- [x] Verify the active Node.js version.
- [x] Verify the active pnpm version.
- [x] Verify the installed Nx version.
- [x] Verify installation using the frozen lockfile.
- [x] Verify lockfile supply-chain policy compliance.
- [x] Reset the Nx workspace.
- [x] Verify Nx project discovery.
- [x] Inspect the Nx project dependency graph.
- [x] Complete workspace linting.
- [x] Complete TypeScript type checking.
- [x] Complete API unit testing.
- [x] Complete web unit testing.
- [x] Complete API production compilation.
- [x] Complete web production compilation.
- [x] Complete API end-to-end testing.
- [x] Complete isolated web end-to-end testing.
- [x] Investigate the initial API E2E setup failure.
- [x] Investigate the web E2E port conflict.
- [x] Identify the source of Node.js DEP0190.
- [x] Assess and approve the temporary DEP0190 exception.

### 8.2 Pending Dependency Remediation Verification

- [x] Repeat the full dependency security audit.
- [x] Confirm that the full audit matches the accepted advisory identifiers.
- [x] Repeat the production-only dependency security audit.
- [x] Confirm zero reported production dependency vulnerabilities.
- [x] Repeat the dependency deprecation audit.
- [x] Confirm that no unexpected deprecated dependency versions have been introduced.
- [x] Repeat peer dependency verification.
- [x] Confirm that no unexpected peer dependency warnings have been introduced.
- [ ] Review the final dependency and workspace configuration changes.
- [ ] Review and remove unnecessary migration artifacts.
- [ ] Complete final Git diff and whitespace verification.
- [ ] Finalize the dependency remediation acceptance record.
- [ ] Commit the approved remediation changes.
- [ ] Push the remediation branch.
- [ ] Complete pull request review and merge approval.

### 8.3 Production Deployment Requirements

The following requirements must be completed before production deployment authorization:

- [ ] Verify the final production deployment dependency composition.
- [ ] Confirm that vulnerable development tooling is not unintentionally included in production artifacts.
- [ ] Verify the actual production runtime dependency graph.
- [ ] Repeat applicable security audits against the deployment dependency graph.
- [ ] Verify the intended production Node.js runtime.
- [ ] Validate the target CI/CD execution environment.
- [ ] Validate explicit Playwright browser provisioning in CI/CD.
- [ ] Validate Linux dependency compatibility where applicable.
- [ ] Establish isolated CI/CD execution environments.
- [ ] Establish least-privilege CI/CD credentials.
- [ ] Establish appropriate build and testing resource limits.
- [ ] Establish appropriate build and testing execution timeouts.
- [ ] Reassess all outstanding security exceptions against the deployment architecture.
- [ ] Obtain explicit production deployment authorization.

Successful local regression testing and temporary security exception acceptance do not satisfy these requirements independently.

## 9. Review Procedure

### 9.1 Scheduled Review

All active exceptions must be reviewed every 30 days.

**Current review cycle:**

- Initial approval: 2026-12-25
- Next review: 2027-01-24
- Current expiration: 2027-01-24

### 9.2 Review Activities

At each scheduled review:

1. Execute the full dependency security audit.
2. Execute the production-only dependency security audit.
3. Execute the dependency deprecation audit.
4. Execute peer dependency verification.
5. Identify newly disclosed vulnerabilities.
6. Compare reported advisory identifiers against the accepted exception register.
7. Check upstream packages for compatible security updates.
8. Review deprecated dependency replacements.
9. Review peer dependency compatibility corrections.
10. Review the continued necessity of dependency overrides.
11. Review upstream Nx corrections for DEP0190.
12. Reassess the exposure and justification of existing exceptions.
13. Apply available compatible remediation.
14. Run applicable regression tests.
15. Close, renew, or escalate each outstanding exception.
16. Update the security baseline and review history.

### 9.3 Recommended Audit Commands

```bash
pnpm audit
pnpm audit --prod
pnpm audit deprecations
pnpm peers check
pnpm outdated
```

For detailed advisory inspection:

```bash
pnpm audit --json
```

For dependency origin investigation:

```bash
pnpm why <package-name>
```

For installed dependency inspection:

```bash
pnpm list <package-name> --depth Infinity
```

### 9.4 Immediate Review Triggers

An exception must be reassessed before its scheduled review date when:

- A new critical or high-severity advisory is disclosed.
- An accepted advisory's severity or affected version range changes.
- A compatible upstream correction becomes available.
- The affected dependency becomes part of a production runtime dependency graph.
- Application-user-controlled input becomes accessible to affected tooling.
- New build or deployment infrastructure changes the exposure assessment.
- A new operating system or processor architecture is introduced.
- A previously passing regression test fails.
- A security incident involves an affected dependency.
- Existing compensating controls can no longer be maintained.

## 10. Review History

| Date       | Exception | Action                                                                                                                 | Next review |
| ---------- | --------- | ---------------------------------------------------------------------------------------------------------------------- | ----------- |
| 2026-12-25 | SEC-001   | Initial assessment and temporary acceptance approved                                                                   | 2027-01-24  |
| 2026-12-25 | SEC-002   | DEP0190 implementation investigated and temporary acceptance approved                                                  | 2027-01-24  |
| 2026-12-25 | DEP-001   | Targeted minimatch override approved and regression-tested                                                             | 2027-01-24  |
| 2026-12-25 | DEP-002   | Six deprecated transitive dependency versions temporarily accepted                                                     | 2027-01-24  |
| 2026-12-25 | DEP-003   | Two EMNAPI peer dependency warnings temporarily accepted                                                               | 2027-01-24  |
| 2026-12-25 | All       | Local regression testing completed successfully; final dependency audits remain pending                                | 2027-01-24  |
| 2026-12-25 | All       | Final audits verified: 13 accepted advisories, zero production findings, six deprecated versions and two peer warnings | 2027-01-24  |

## 11. Exception Lifecycle

Exceptions may have the following statuses:

- **Pending:** Assessment or approval is outstanding.
- **Approved — Temporary:** Risk has been accepted for a defined period and scope.
- **Remediation in Progress:** Corrective work is underway.
- **Expired:** The approved acceptance period has elapsed.
- **Closed:** Remediation or removal has been implemented and verified.
- **Rejected:** Temporary acceptance has not been authorized.

### 11.1 Approval Requirements

Every approved exception must include:

- A unique exception identifier.
- A description of the underlying issue.
- Affected dependencies and versions.
- Applicable advisory identifiers, where available.
- An exposure and risk assessment.
- Documented acceptance justification.
- Required compensating controls.
- A responsible owner.
- An approval date.
- A review date.
- An expiration date.
- Defined remediation or closure criteria.

### 11.2 Renewal Requirements

Renewal requires:

- A current dependency assessment.
- Verification that the original justification remains valid.
- Verification that compensating controls remain effective.
- Assessment of available upstream remediation.
- Explicit approval from the project owner.
- Updated review and expiration dates.
- An updated review history entry.

Expired exceptions must not be treated as implicitly renewed.

### 11.3 Closure Requirements

An exception may be closed only when:

- The underlying issue has been remediated or removed.
- Applicable dependency audits confirm remediation where relevant.
- Applicable regression testing has completed successfully.
- The closure decision has been recorded in the review history.

Suppressing an advisory, deprecation warning, or peer dependency warning does not constitute remediation.

## 12. Current Acceptance Statement

The Yak Ledger project owner has authorized temporary acceptance of the specifically documented security and dependency maintenance exceptions within the current development, build, and testing scope.

All existing local automated regression tests have passed.

Final post-regression dependency audits have been completed. All 13 reported advisories match the approved exception register, the production-only audit reports zero known vulnerabilities, and the deprecation and peer dependency findings remain consistent with the approved baseline.

Final repository acceptance and production deployment artifact verification remain outstanding.

The accepted exceptions remain subject to their documented compensating controls, review dates, expiration dates, and remediation requirements.

No production deployment authorization is granted by this document.
