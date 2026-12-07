# HardPoint.Testing

**HardPoint.Testing** is a .NET 10 NuGet package that provides reusable Playwright, MSTest and
Reqnroll building blocks for browser and API automation. It includes per-scenario browser and API
contexts, JSON configuration with environment overrides, scenario hooks, page-object helpers,
ExtentReports integration, tracing, screenshots and HAR capture.

## Repositories

| Repository | Responsibility |
|---|---|
| [playwright-dotnet-mstest-reqnroll](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll) | The `HardPoint.Testing` package, its unit tests and package smoke test |
| [hardpoint-tests](https://github.com/gromozeka1/hardpoint-tests) | The consuming browser and API test suite |
| [sut-hardpoint](https://github.com/gromozeka1/sut-hardpoint) | The system under test and its local infrastructure |

The framework repository contains neither application code nor the full behavioral suite. This
keeps the reusable package contract separate from scenario-specific pages, steps and features.

## Package architecture

| Project or area | Purpose |
|---|---|
| `HardPoint.Testing/` | Packable `net10.0` library exposing configuration, driver, hooks, page and API helpers, report management, artifacts and scenario tags |
| `HardPoint.Testing.Tests/` | MSTest unit coverage for configuration, context options, artifact paths, hooks, reports and API behavior |
| `HardPoint.Testing.SmokeTests/` | A real Reqnroll browser scenario that consumes the packed `.nupkg`; intentionally outside `TestAutomation.slnx` |
| `TestAutomation.slnx` | The package and unit-test build, pinned by `global.json` to .NET 10 |

The main runtime types are:

- `PlaywrightDriver`: lazy, per-scenario browser, browser-context and API request contexts.
- `BaseHook`: tag validation, Extent report nodes, `@ui` navigation, failure traces and screenshots,
  plus end-of-run cleanup.
- `BasePage`: async Playwright locators and click, fill, select, load-state and row-scoped helpers.
- `ApiClient`: JSON operations over the scenario API context, with failure request/response
  attachments.
- `ConfigReader` and `TestSettings`: file-based configuration and `TEST_` environment overrides.
- `ArtifactDirectory`: the shared root for reports, traces, screenshots and HAR files.

Resources are created on first use, so API-only scenarios do not launch a browser. The public
dependency surface is `Microsoft.Playwright`, `Reqnroll.MSTest` and `ExtentReports`.

## Consumer integration

Install the prerelease package, install the required Playwright browser, and provide an
`appsettings.json` copied to the test output directory:

```sh
dotnet add package HardPoint.Testing --prerelease
pwsh bin/Debug/net10.0/playwright.ps1 install chromium
```

At minimum, configuration requires `browserType` (`chromium`, `firefox` or `webkit`) and
`applicationUrl`:

```json
{
  "browserType": "chromium",
  "applicationUrl": "http://localhost:5168"
}
```

A consumer derives its hooks class from `BaseHook`. Reqnroll discovers the binding from the package
assembly, so `bindingAssemblies` is normally empty; an entry for `HardPoint.Testing` is only needed
if a future Reqnroll version stops scanning package assemblies.

Parallelism is consumer-owned because assembly attributes do not transfer through a package.
Declare `[assembly: Parallelize(Scope = ExecutionScope.MethodLevel)]` in the consuming test
assembly. `BaseHook` emits a one-time warning when it is absent and `warnOnSerialExecution` is
enabled.

During development, the suite can test these sources without publishing a package:

```sh
# Run from ../hardpoint-tests
dotnet test Tests/Tests.csproj -p:UseLocalFramework=true
```

Keep that switch off in CI and for package-level verification; published consumers should pin the
released package version in their own `Directory.Packages.props`.

## Build, test and pack

Run framework commands from the repository root:

```sh
# Build the solution
dotnet build TestAutomation.slnx

# Run unit tests
dotnet test HardPoint.Testing.Tests/HardPoint.Testing.Tests.csproj

# Check formatting
dotnet format TestAutomation.slnx --verify-no-changes

# Create the package and symbol package
dotnet pack HardPoint.Testing/HardPoint.Testing.csproj -c Release -o artifacts
```

Verify the `.nupkg` itself with the isolated smoke project:

```sh
dotnet pack HardPoint.Testing/HardPoint.Testing.csproj -c Release -p:Version=0.0.0-smoke -o artifacts-smoke
dotnet test HardPoint.Testing.SmokeTests/HardPoint.Testing.SmokeTests.csproj -c Release
```

The smoke pack proves that transitive dependencies, driver startup, Reqnroll binding discovery and
report generation work from a restored package rather than a project reference. CI also enforces a
55% line-coverage floor, scans dependencies for known vulnerabilities, and runs the smoke scenario
across Chromium, Firefox and WebKit.

## Package contract

- `appsettings.json` is loaded from the test output directory. When `CI` is `true` or `1`,
  `appsettings.CI.json` is selected if present.
- `browserType` and `applicationUrl` are required. `browserType` is validated and stored
  canonically.
- `TEST_<key>` overrides an existing configuration key; nested values use `__`.
  `TEST_CONFIG_FILE` replaces the configuration file.
- Only keys already present in the JSON can be overridden. Missing or malformed configuration
  reports the resolved path and a remedy.
- `enforceScenarioTags` defaults to `false`; when enabled, scenarios need a test-type tag
  (`@ui` or `@api`) and an environment tag.
- `warnOnSerialExecution` defaults to `true`; `trace` defaults to `retain-on-failure`.
- `browserOptions`, `browserContextOptions` and `apiOptions` are passed through to Playwright.
- `harOptions.recordHar` defaults to `true`, and `harOptions.urlFilter` defaults to `**/*`.
- `outputDirectory` is the artifact root; empty means the test output directory.

Artifacts are:

| Artifact | Content |
|---|---|
| `TestReports.html` | Extent HTML report with feature and scenario nodes |
| `traces/` | Playwright traces for failed UI scenarios by default, or all scenarios with `trace: on` |
| `screenshots/` | Screenshots attached to report steps |
| `sut-*.har` | One HAR archive per browser context when HAR recording is enabled |

Only the MSTest flavor of Reqnroll is supported. Binding signatures, configuration shape or tag
vocabulary changes require at least a minor version bump, and the package remains prerelease until
the consumer proves the API.

## Publishing

Pushing a `v*` tag runs the release workflow. It validates that the tag matches the project
version, builds and tests, runs the packed-package smoke test, then pushes the NuGet package and
symbols to nuget.org. Publishing waits on the smoke gate because published package versions can be
unlisted but not deleted.

The release uses GitHub OIDC Trusted Publishing, so no long-lived NuGet API key is stored.
`workflow_dispatch` follows the same release path without the tag check and still publishes; it is
reserved for deliberate manual releases.

Central package versions belong in `Directory.Packages.props`; individual project package
references must not specify versions. Public XML documentation, SourceLink and package validation
are part of the pack, and the packed [`HardPoint.Testing/README.md`](../HardPoint.Testing/README.md)
is the authoritative consumer-facing contract.

## Further reading

- [Repository build and release guide](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll/blob/main/README.md)
- [Architecture and repository decisions](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll/blob/main/ARCHITECTURE.md)
- [Consumer-facing package documentation](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll/blob/main/HardPoint.Testing/README.md)
- [Version history](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll/blob/main/CHANGELOG.md)
