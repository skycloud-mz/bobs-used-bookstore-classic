# Bob's Used Books Classic — .NET Framework 4.8 → .NET 8 Upgrade Plan

> **Scope**: Planning only. No code or project changes are performed here.
>
> **Explicit constraint from the owner**: **WebForms, WinForms, and WCF projects remain on .NET Framework.** This solution contains none of those three project types. `Bookstore.Web` is an **ASP.NET MVC 5** web application (not WebForms). The plan below treats MVC 5 as *in-scope* for the .NET 8 migration because it is neither WebForms, WinForms, nor WCF. A decision gate is called out in §1.3 in case the constraint was intended to cover "classic System.Web" hosts as well.
>
> **Artifacts analyzed**:
> - `BobsBookstoreClassic.sln`
> - `app/Bookstore.Web/Bookstore.Web.csproj` + `packages.config` + `Web.config`
> - `app/Bookstore.Data/Bookstore.Data.csproj` + `App.config`
> - `app/Bookstore.Domain/Bookstore.Domain.csproj`
> - `app/Bookstore.Cdk/Bookstore.Cdk.csproj`
> - `app/Bookstore.Common/Bookstore.Common.csproj`

---

## 0. Executive Summary

| Project | TFM today | Role | Target |
|---|---|---|---|
| `Bookstore.Common` | `netstandard2.0` (SDK-style) | Shared constants | `net8.0` (or keep `netstandard2.0` if published as NuGet to both .NET Fx and .NET 8) |
| `Bookstore.Domain` | `net48` (classic) | POCOs, DTOs, service abstractions | `net8.0` (SDK-style) |
| `Bookstore.Data` | `net48` (classic, mixed `PackageReference` + `Reference` + `packages.config`-style) | EF6 DbContext, repositories, AWS S3/Rekognition, Magick.NET | `net8.0` (SDK-style) |
| `Bookstore.Web` | `net48` (classic, MVC 5, Owin, EF6, Autofac.Mvc5) | ASP.NET MVC 5 admin + storefront | `net8.0` ASP.NET Core MVC (rewritten hosting layer; controllers/views largely portable) |
| `Bookstore.Cdk` | `net6.0` (SDK-style) | AWS CDK deployment | `net8.0` |

**Risk level: HIGH**. The web tier drags in the heaviest incompatibilities: System.Web, OWIN, WebGrease, `Microsoft.AspNet.Mvc` 5, `Microsoft.AspNet.Web.Optimization`, Autofac.Mvc5, and the classic `Web.config` binding-redirect / configSections pipeline. None of these survive on .NET 8 unchanged. The data/domain layers are straightforward to port.

**Key architectural decisions to make before starting**:
1. ASP.NET Core MVC vs staying on MVC 5 (see §1.3).
2. Entity Framework 6.5.1 (runs on .NET 8) vs EF Core 8 migration.
3. OWIN authentication vs ASP.NET Core authentication (`Microsoft.AspNetCore.Authentication.OpenIdConnect`).

---

## 1. Solution Architecture

### 1.1 Current structure

```
BobsBookstoreClassic.sln
├── app/
│   ├── Bookstore.Common   (netstandard2.0, SDK-style)
│   ├── Bookstore.Domain   (net48, legacy csproj)  ← depended on by Data, Web
│   ├── Bookstore.Data     (net48, legacy csproj)  ← depended on by Web
│   ├── Bookstore.Web      (net48 ASP.NET MVC 5)
│   └── Bookstore.Cdk      (net6.0, SDK-style)     ← references Bookstore.Common
├── config-scripts/Update-ConnectionString.ps1
├── db-scripts/bobs-used-bookstore-classic-db.sql
├── Dockerfile             (Windows container / IIS)
└── LogMonitorConfig.json  (Windows container logging)
```

Observations:
- `Bookstore.Web` uses `packages.config` + `HintPath`-style references — NuGet restore is not transitive.
- `Bookstore.Data` already mixes `packages.config`-style `Reference` entries with SDK-style `PackageReference` blocks. This is a sign of partial modernization; it will compile, but NuGet resolution is inconsistent.
- `Bookstore.Domain` has **no** NuGet packages — pure .NET Framework BCL consumer. Portable with minimal effort.
- `Bookstore.Common` is already multi-targetable; recommend it be the first artifact published to an internal feed.

### 1.2 Target structure (recommended)

```
BobsBookstoreClassic.sln
├── src/
│   ├── Bookstore.Common   (multi-target: netstandard2.0;net8.0)  → published as NuGet
│   ├── Bookstore.Domain   (net8.0, SDK-style)                   → published as NuGet
│   ├── Bookstore.Data     (net8.0, SDK-style)                   → published as NuGet (optional)
│   ├── Bookstore.Web      (net8.0 ASP.NET Core MVC, SDK-style)
│   └── Bookstore.Cdk      (net8.0, SDK-style)
├── tests/
│   ├── Bookstore.Domain.Tests
│   ├── Bookstore.Data.Tests (integration, uses Testcontainers SQL Server)
│   └── Bookstore.Web.Tests  (WebApplicationFactory)
├── Directory.Build.props          ← central MSBuild properties
├── Directory.Packages.props       ← Central Package Management (CPM)
├── global.json                    ← pins .NET 8 SDK
├── nuget.config                   ← adds internal feed
└── Dockerfile                     ← switch to Linux container base (mcr.microsoft.com/dotnet/aspnet:8.0)
```

Adopt:
- **Central Package Management** (`Directory.Packages.props`) to unify versions across projects and remove `packages.config`.
- **`global.json`** pinning the .NET 8 SDK band for reproducible builds.
- **`Directory.Build.props`** with `<TargetFramework>net8.0</TargetFramework>`, `<Nullable>enable</Nullable>` (progressive), `<ImplicitUsings>enable</ImplicitUsings>`, `<TreatWarningsAsErrors>` on per-phase basis.

### 1.3 Decision gate — Web hosting model
The customer directive "do not upgrade WebForms/WinForms/WCF" suggests preserving the *classic* Windows-hosted tier. `Bookstore.Web` is ASP.NET MVC 5 (not WebForms) but sits on the same `System.Web` pipeline and IIS-hosted Docker image. Choose one of:

| Option | Outcome |
|---|---|
| **A. Keep `Bookstore.Web` on .NET Framework 4.8** | Minimum risk. Business logic in `Domain`/`Data` can still move to .NET 8 **only if** they are published as NuGet targeting `netstandard2.0` so both `Bookstore.Web` (net48) and any new .NET 8 consumer can reference them. Deployment artifact stays Windows. |
| **B. Migrate `Bookstore.Web` to ASP.NET Core 8 MVC** (recommended for a full .NET 8 landing) | Larger effort — controllers and Razor views port relatively cleanly; Startup/OWIN/Global.asax/Bundling/Config are replaced. Deployment becomes Linux-capable. |
| **C. Hybrid — new admin area in ASP.NET Core, old storefront stays on MVC 5** | Only worth it if there is a business reason to preserve specific URLs/behaviors. Adds operational complexity (two pipelines, shared auth). |

Confirm with the owner which option applies; the remainder of this plan assumes **Option B**, with callouts where Option A would diverge.

### 1.4 Packaging shared components for a NuGet feed

Publish the following as internal NuGet packages (feed: **AWS CodeArtifact** or **GitHub Packages** or **Azure Artifacts** — owner's choice):

| Package | Multi-target | Rationale |
|---|---|---|
| `Bookstore.Common` | `netstandard2.0;net8.0` | Consumable by both a fallback net48 Web tier (Option A) and by .NET 8 services. |
| `Bookstore.Domain` | `netstandard2.0;net8.0` | Pure POCOs; `netstandard2.0` keeps options open. |
| `Bookstore.Data` | `net8.0` only | EF6 can target .NET 8 but not netstandard2.0; cross-compiling adds little value. |

**Per-package checklist**:
- Strong-name optional (skip unless already signed).
- SourceLink enabled: `Microsoft.SourceLink.GitHub` package.
- Symbols via `<IncludeSymbols>true</IncludeSymbols>` + `<SymbolPackageFormat>snupkg</SymbolPackageFormat>`.
- Deterministic builds: `<Deterministic>true</Deterministic>` + `<ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>` in CI.
- Package metadata (Authors, Description, PackageProjectUrl, RepositoryUrl, PackageLicenseExpression).
- Version scheme: SemVer 2, GitHub-Actions/CodeBuild driven via `MinVer` or `Nerdbank.GitVersioning`.
- Pipeline: build → test → pack → push to internal feed on tag (e.g. `v1.0.0`).

### 1.5 `nuget.config` additions
```xml
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="internal" value="https://<internal-feed>/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="internal">
      <package pattern="Bookstore.*" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

---

## 2. Upgrade Sequencing

**Principle**: upgrade bottom-up in the dependency graph, keep each intermediate state buildable, and release internal NuGet packages *before* the consumer upgrade.

### Dependency graph (source → dependencies)
```
Bookstore.Web   → Bookstore.Data → Bookstore.Domain
                                      ↑
Bookstore.Cdk   → Bookstore.Common
```

### Phase 0 — Discovery and baseline (1–3 days)
- Run **.NET Upgrade Assistant** (`upgrade-assistant upgrade`) in analyze-only mode against each legacy project — generates a machine-readable compatibility report.
- Run `dotnet-apiport` / `try-convert --dry-run` on `Bookstore.Domain` and `Bookstore.Data`.
- Run ILSpy / `Microsoft.DotNet.Analyzers.Compatibility` on built output to surface platform-compat issues.
- Capture current behaviour: seed DB via `db-scripts/`, walk admin + storefront use cases, record request/response pairs and UI screenshots as regression oracle.
- Inventory every AWS service touched (S3, Rekognition, Cognito, CloudWatch Logs, SSM) — confirm AWS SDK v3.7.x supports .NET 8 (yes).

### Phase 1 — SDK-style conversion on current TFM (reversible)
Convert *all* legacy csprojs to SDK-style **while keeping `TargetFrameworkVersion` = `net48`**. This normalizes the build system without changing runtime.
1. `Bookstore.Domain` — convert to SDK-style, `<TargetFramework>net48</TargetFramework>`.
2. `Bookstore.Data` — convert to SDK-style, move remaining `Reference`s to `PackageReference` (EF6, Magick.NET, AWSSDK.*).
3. `Bookstore.Web` — convert to SDK-style using the community ASP.NET MVC template (`Project Sdk="Microsoft.NET.Sdk.Web"` doesn't support net48; stay on `Microsoft.NET.Sdk` with a `<UseWebMvcTargetFramework>` workaround or keep a minimal legacy csproj until Phase 4).
4. Delete `packages.config` after all entries have migrated.
5. Verify build, unit tests, IIS run via Docker still work.

**Exit criteria**: green build on net48, no `packages` folder, deterministic CI.

### Phase 2 — Port `Bookstore.Common` and `Bookstore.Domain`
1. Multi-target `Bookstore.Common` to `netstandard2.0;net8.0`.
2. Multi-target `Bookstore.Domain` to `netstandard2.0;net8.0`. Expect almost no code changes — it references only `System`, `System.ComponentModel.DataAnnotations`, `System.Net.Http`, `System.Xml`.
3. Enable nullable reference types progressively (file-scoped).
4. Publish both to the internal feed at `0.1.0-preview`.
5. Change consumers (`Bookstore.Data`, `Bookstore.Cdk`) to consume via `PackageReference` (locally via a `PackageReference` + local feed, then replace with internal feed after release).

**Exit criteria**: Domain and Common available as NuGet packages. `Bookstore.Data` and `Bookstore.Cdk` consume them transparently.

### Phase 3 — Port `Bookstore.Data` to `net8.0`
1. Change TFM to `net8.0`.
2. Replace `System.Configuration.ConfigurationManager`-based config with `IConfiguration` (or the `System.Configuration.ConfigurationManager` NuGet package for interim compatibility).
3. EF choice:
   - **Option 3a — Keep EF6**: EntityFramework 6.5.1 runs on .NET 8. Minimal code changes. Lose the ability to use `IServiceCollection`-first DI of `DbContext`; lose newer EF Core features (bulk operations, compiled queries, JSON columns). Configuration via `App.config`/`entityFramework` section is obsolete on Core — configure `DbConfiguration` programmatically.
   - **Option 3b — Migrate to EF Core 8**: Rewrite `ApplicationDbContext`. Migrations must be recreated. `DbSet` usage and most LINQ stays the same but `Include`/`ThenInclude` semantics changed; `Database.ExecuteSqlCommand` → `ExecuteSqlRaw`; `Find` async-only in some shapes. Recommended long-term.
4. Re-verify Magick.NET (`Magick.NET-Q8-AnyCPU` 14.6.0 supports .NET 8).
5. Re-verify AWSSDK packages (3.7.x supports `net6.0`/`net8.0`).

**Exit criteria**: `Bookstore.Data` targets `net8.0`, runs integration tests against SQL Server (Testcontainers), published as NuGet `0.2.0-preview`.

### Phase 4 — Migrate `Bookstore.Web` to ASP.NET Core 8
This is the bulk of the work. Order inside this phase:
1. Create new SDK-style web project using `Microsoft.NET.Sdk.Web`, `TargetFramework=net8.0`.
2. Port **configuration**:
   - Replace `Web.config` `<appSettings>` and `<connectionStrings>` with `appsettings.json` + `appsettings.Development.json`.
   - Replace `configSections`/`entityFramework` with programmatic EF configuration.
   - Keep `web.config` *only* if hosting under IIS with the ASP.NET Core Module (it then contains `aspNetCore` element, not app config).
3. Port **startup**:
   - `Global.asax.cs` + `Startup.cs` (OWIN) → `Program.cs` (minimal hosting) + `WebApplicationBuilder`.
   - `App_Start/*` (`AuthenticationSetup`, `BundleConfig`, `ConfigurationSetup`, `DependencyInjectionSetup`, `FilterConfig`, `LoggingSetup`, `RouteConfig`) → equivalent calls on `builder.Services` and `app.Use*`.
4. Port **dependency injection**:
   - `Autofac` + `Autofac.Integration.Mvc` + `Autofac.Integration.Owin` → `Microsoft.Extensions.DependencyInjection` (first choice). Autofac still supports .NET 8 via `Autofac.Extensions.DependencyInjection` if you need advanced features (property injection, named registrations).
5. Port **authentication**:
   - `Microsoft.Owin.Security.OpenIdConnect` → `Microsoft.AspNetCore.Authentication.OpenIdConnect` + `Microsoft.AspNetCore.Authentication.Cookies`.
   - Keep the Cognito configuration keys (`Authentication/Cognito/*`); only the auth handler wiring changes.
6. Port **controllers** (`Controllers/*.cs`, `Areas/Admin/Controllers/*.cs`):
   - `System.Web.Mvc.Controller` → `Microsoft.AspNetCore.Mvc.Controller`.
   - `HttpContextBase` / `IOwinRequest` → `HttpContext` / `HttpRequest`.
   - `ActionResult` largely API-compatible; `HttpStatusCodeResult` → `StatusCodeResult`.
   - `[Authorize]` stays, but attribute arguments differ (`Roles` parameter still supported).
   - `ModelState` and `ViewBag` unchanged.
7. Port **views** (`Views/**/*.cshtml`):
   - Razor syntax is source-compatible in most cases.
   - `@Html.ActionLink`, `@Html.BeginForm` still work.
   - `@Scripts.Render` / `@Styles.Render` (from `Microsoft.AspNet.Web.Optimization`) → `<script asp-src-include>` + **WebOptimizer** (`LigerShark.WebOptimizer.Core`) **or** a Node-based pipeline (webpack / esbuild).
   - Tag Helpers replace some `Html` helpers; adoption is optional.
8. Port **middleware / filters**:
   - `Helpers/LocalAuthenticationMiddleware.cs` (OWIN middleware) → ASP.NET Core middleware.
   - Custom validation attributes (`ImageTypesAttribute`, `MaxFileSizeAttribute`) — mostly compatible, re-validate `HttpPostedFileBase` → `IFormFile`.
9. Port **bundling / static assets**:
   - `Content/`, `Scripts/` directories move to `wwwroot/`.
   - Replace `BundleConfig.cs` + `System.Web.Optimization` with WebOptimizer or Node pipeline.
10. **Remove** dependencies that don't exist on ASP.NET Core:
    - `Antlr` (only needed by WebGrease/Optimization — gone).
    - `WebGrease`.
    - `Microsoft.Web.Infrastructure`.
    - `Microsoft.AspNet.Mvc`, `Microsoft.AspNet.Razor`, `Microsoft.AspNet.WebPages`.
    - `Microsoft.AspNet.Web.Optimization`.
    - `Owin`, `Microsoft.Owin.*` (all).
    - `Microsoft.CodeDom.Providers.DotNetCompilerPlatform`.
    - `Modernizr`, `jQuery`, `jQuery.Validation`, `Microsoft.jQuery.Unobtrusive.Validation` — served via LibMan / npm (decision per team standards).
11. **Replace** with ASP.NET Core equivalents:
    - `Microsoft.AspNetCore.App` (framework reference — implicit via SDK).
    - `Microsoft.AspNetCore.Authentication.OpenIdConnect`.
    - `Microsoft.AspNetCore.Authentication.Cookies`.
    - `Microsoft.EntityFrameworkCore.SqlServer` (if Option 3b).
    - `AWSSDK.Extensions.NETCore.Setup` (for IConfiguration-based AWS option wiring).
    - `AWS.Logger.AspNetCore` (replaces `AWS.Logger.NLog` + `NLog.AWS.Logger` if moving to `ILogger`).
    - `LigerShark.WebOptimizer.Core` (bundling).
12. Re-verify NLog on .NET 8 — NLog 5.x supports `net8.0`; `NLog.Web.AspNetCore` is the integration package for ASP.NET Core.
13. Swap base container image: `mcr.microsoft.com/dotnet/framework/aspnet` → `mcr.microsoft.com/dotnet/aspnet:8.0` (Linux), update `LogMonitorConfig.json` or drop it (Linux uses stdout directly).

**Post-phase steps** (per phase):
- Tag release.
- Deploy via CDK to a staging environment.
- Run regression suite (§5 of upgrade testing in this doc).
- Smoke test all AWS integrations (auth switch `local`↔`aws`).

### Phase 5 — Update `Bookstore.Cdk` to `net8.0`
1. Change `TargetFramework` from `net6.0` to `net8.0`.
2. Update `Amazon.CDK.Lib` to latest 2.x (the pinned `2.188.0` may still work; bump to keep up with AWS service features).
3. Update the `Dockerfile` path to build an ASP.NET Core 8 image (`dotnet publish` with `/p:PublishProfile=DefaultContainer` or classic Dockerfile multi-stage).
4. Verify `EcsStack.cs` still matches the new Linux container (task definition, port mappings, CPU/memory).

### Phase 6 — Hardening
- Turn on `<Nullable>enable</Nullable>` globally; triage warnings.
- Turn on `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`.
- Remove remaining synchronous I/O (`File.ReadAllText` in request paths) if any.
- Add health checks (`Microsoft.Extensions.Diagnostics.HealthChecks`) for SQL Server / S3 reachability.
- Add OpenTelemetry exporter for CloudWatch / X-Ray if operational telemetry is required.

---

## 3. External Dependency Assessment

Source of truth: `app/Bookstore.Web/packages.config` and `app/Bookstore.Data/Bookstore.Data.csproj`. Package support confirmed against author-published metadata as of the codebase snapshot; re-verify at upgrade time.

### 3.1 Packages that **work on .NET 8** (no replacement needed; bump versions)
| Package | Current | Notes |
|---|---|---|
| `Autofac` | `8.2.1` | .NET 8 supported. If Autofac is kept, add `Autofac.Extensions.DependencyInjection`. |
| `EntityFramework` | `6.5.1` | EF6 runs on .NET 6/7/8. App.config/entityFramework section is ignored — configure via `DbConfiguration`. |
| `AWSSDK.Core`, `AWSSDK.CloudWatchLogs`, `AWSSDK.Rekognition`, `AWSSDK.S3`, `AWSSDK.SimpleSystemsManagement` | `3.7.x` | Supports `net8.0`. |
| `AWS.Logger.Core` | `3.3.3` | Supports .NET 8. Companion ASP.NET Core logger: `AWS.Logger.AspNetCore`. |
| `NLog` | `5.4.0` | Supports .NET 8. Pair with `NLog.Web.AspNetCore` for ASP.NET Core. |
| `Newtonsoft.Json` | `13.0.3` | Compatible. Prefer `System.Text.Json` where feasible. |
| `Magick.NET-Q8-AnyCPU`, `Magick.NET.Core` | `14.6.0` | Supports .NET 8. |
| `System.Text.Json`, `System.Buffers`, `System.Memory`, `System.Diagnostics.DiagnosticSource`, `System.IO.Pipelines`, `System.Numerics.Vectors`, `System.Runtime.CompilerServices.Unsafe`, `System.Text.Encodings.Web`, `System.Threading.Tasks.Extensions`, `System.ValueTuple`, `System.IdentityModel.Tokens.Jwt`, `Microsoft.IdentityModel.*`, `Microsoft.Bcl.*`, `Microsoft.Extensions.DependencyInjection.Abstractions`, `Microsoft.Extensions.Logging.Abstractions` | various 8.7.0 / 9.0.3 / 6.1.2 / etc. | **Most of these become redundant** on .NET 8 — they are ship-along packages already included in the BCL / Microsoft.AspNetCore.App. Remove them after migration. |

### 3.2 Packages that **do not support .NET 8** and need replacements

| Package | Current | Why it fails on .NET 8 | Replacement |
|---|---|---|---|
| `Microsoft.AspNet.Mvc` | `5.3.0` | `System.Web`-based MVC 5, .NET Framework only | Rewrite against `Microsoft.AspNetCore.App` (ASP.NET Core MVC built-in). |
| `Microsoft.AspNet.Razor` | `3.3.0` | `System.Web`-based | ASP.NET Core Razor (built-in). |
| `Microsoft.AspNet.WebPages` | `3.3.0` | `System.Web`-based | No direct equivalent; Razor Pages or MVC views. |
| `Microsoft.AspNet.Web.Optimization` | `1.1.3` | `System.Web.Optimization`, depends on WebGrease | **WebOptimizer** (`LigerShark.WebOptimizer.Core`) *or* Node-based pipeline (webpack/esbuild/Vite). |
| `WebGrease` | `1.6.0` | Depends on `System.Web`, unmaintained | Drop; bundling handled by WebOptimizer. |
| `Antlr` | `3.5.0.2` | Transitive of WebGrease | Drop with WebGrease. |
| `Autofac.Mvc5` | `6.1.0` | ASP.NET MVC 5 integration | Use `Autofac.Extensions.DependencyInjection` if keeping Autofac, else use built-in DI. |
| `Autofac.Owin` | `7.1.0` | OWIN integration | Drop; ASP.NET Core middleware uses `IServiceProvider` directly. |
| `Owin` | `1.0` | OWIN abstractions, .NET Framework only | Drop. |
| `Microsoft.Owin` | `4.2.2` | Katana host | Drop. |
| `Microsoft.Owin.Host.SystemWeb` | `4.2.2` | IIS-on-System.Web host | Drop; Kestrel is the ASP.NET Core host. |
| `Microsoft.Owin.Security` | `4.2.2` | OWIN security pipeline | `Microsoft.AspNetCore.Authentication.*`. |
| `Microsoft.Owin.Security.Cookies` | `4.2.2` | — | `Microsoft.AspNetCore.Authentication.Cookies`. |
| `Microsoft.Owin.Security.OpenIdConnect` | `4.2.2` | — | `Microsoft.AspNetCore.Authentication.OpenIdConnect`. |
| `Microsoft.Web.Infrastructure` | `2.0.1` | `System.Web` | Drop. |
| `Microsoft.CodeDom.Providers.DotNetCompilerPlatform` | `4.1.0` | Runtime Roslyn for ASP.NET build provider | Not needed; Razor compiles via `Microsoft.CodeAnalysis.Razor`. |
| `AWS.Logger.NLog` | `3.3.4` | .NET Framework targets via `net45` reference; package itself has `netstandard2.0` TFM, so it does support .NET 8 — **verify at upgrade time**. If the ASP.NET Core path adopts `ILogger`, prefer `AWS.Logger.AspNetCore`. |
| `Modernizr` | `2.8.3` | Legacy client library distributed as a NuGet — packaged scripts for WebForms | Use LibMan, npm, or a CDN; source the actual JS directly. |
| `jQuery` | `3.7.1` | Same — front-end JS packaged as NuGet | Use LibMan / npm. |
| `jQuery.Validation` | `1.21.0` | Same | LibMan / npm. |
| `Microsoft.jQuery.Unobtrusive.Validation` | `4.0.0` | Ships alongside MVC 5 unobtrusive validation | Switch to `jquery-validation-unobtrusive` via LibMan/npm. ASP.NET Core includes equivalent `_ValidationScriptsPartial.cshtml`. |

### 3.3 Packages to **audit at upgrade time**
| Package | Concern |
|---|---|
| `Cdklabs.CdkNag` | Currently `2.35.66`; newer versions target `net8.0`. Ensure version chosen matches the Amazon.CDK.Lib upgrade. |
| `Amazon.Jsii.Analyzers` | Source-only analyzer; should work across .NET 6/8. Verify. |
| `Magick.NET` native binaries | Linux base images require the appropriate native `.so` (Q8-x64). If switching the container to Linux, validate Magick works inside the image; otherwise use `Magick.NET-Q8-x64` explicitly. |

---

## 4. Internal Dependency Verification

The solution has **no third-party internal packages** today; internal dependencies are project-to-project references. After publishing the shared libraries to a NuGet feed, the verification matrix is:

| Internal package | Consumers | Validation |
|---|---|---|
| `Bookstore.Common` (`netstandard2.0;net8.0`) | `Bookstore.Cdk`, `Bookstore.Data`, `Bookstore.Domain`, `Bookstore.Web` | Unit test the `Constants` class; confirm IL identical across TFMs (no runtime-version branching). Ship with symbols + SourceLink to debug from consumers. |
| `Bookstore.Domain` (`netstandard2.0;net8.0`) | `Bookstore.Data`, `Bookstore.Web` | Unit tests: entity validation, DTO round-trips, enum extension edge cases. API compatibility check via `Microsoft.DotNet.ApiCompat` between versions. |
| `Bookstore.Data` (`net8.0`) | `Bookstore.Web` | Integration tests with SQL Server Testcontainers: repository happy paths, migrations apply cleanly (Option 3a: EF6 existing migrations; Option 3b: re-scaffolded EF Core migrations). |

**Feed / publish verification**:
- `dotnet nuget verify <pkg>.nupkg` passes.
- Package metadata visible via `dotnet list package --vulnerable --include-transitive` returns no criticals.
- Consumer project can restore with the internal feed first in the source-mapping list (see §1.5).
- CI builds a "consumer smoke" project that only references the published packages and runs a minimal scenario — detects missing `lib/<tfm>` folders or contentFiles accidentally excluded.

**Compatibility discipline**:
- Semantic version bumps: breaking API change → major, additive → minor, fix → patch.
- Use `PackageValidation` (`<EnablePackageValidation>true</EnablePackageValidation>` + `<PackageValidationBaselineVersion>`) to block accidental breaks.

---

## 5. Gap Analysis — easy-to-miss items

### 5.1 Configuration & secrets
- `Web.config` `connectionStrings` → `appsettings.json` + environment variables + AWS SSM. Today `connectionString="Server=(localdb)\\MSSQLLocalDB;..."` is Windows-only; plan for a Linux-friendly local dev story (SQL Server in Docker).
- `Update-ConnectionString.ps1` (Windows PowerShell) — either port to `pwsh` cross-platform or move the responsibility into the CDK stack / entry-point script.
- `Web.Debug.config` / `Web.Release.config` XDT transforms — gone in ASP.NET Core. Replace with per-environment `appsettings.*.json`.
- Binding redirects (the large `<assemblyBinding>` block in `Web.config`) — not applicable on .NET 8; assembly load context handles version resolution.

### 5.2 Hosting & deployment
- `Dockerfile` currently builds a **Windows container** (IIS + .NET Framework ASP.NET runtime) and is wired to **ECS on Fargate Windows**. Moving to .NET 8 enables switching to Linux base images, which has downstream implications:
  - `EcsStack.cs` — task CPU/memory and platform-family setting (`WINDOWS_SERVER_2019_CORE` → default Linux).
  - Much lower image size and faster cold starts (also cheaper Fargate Linux pricing).
  - `LogMonitorConfig.json` becomes unnecessary; ASP.NET Core logs to `stdout`/`stderr` natively.
  - IIS-specific request tracing and `web.config` `system.webServer` handlers disappear; if any were in use, port to Kestrel middleware.
- If staying on **Windows containers** for IIS, install the ASP.NET Core Hosting Bundle in the image and keep a reduced `web.config` with `aspNetCore` element.

### 5.3 Authentication
- Cognito Hosted UI callback URL — the sign-in redirect URI changes when the app moves from IIS to Kestrel (port, scheme). Update Cognito App Client redirect URIs and the SSM parameter backing `Authentication/Cognito/MetadataAddress`.
- README explicitly notes the Cognito Hosted UI requires HTTPS except `localhost`. Ensure the ASP.NET Core dev cert is trusted and the local URL matches the registered callback.
- Session/anti-forgery cookie flags — review `SameSite`, `Secure`, `HttpOnly` under the new pipeline.

### 5.4 Data layer specifics
- **Migrations**: EF6 migrations live in the Data project; if choosing EF Core (3b), **re-scaffold** against the existing DB schema (`dotnet ef dbcontext scaffold` from an empty folder, then compare) rather than re-running EF6 migrations on EF Core.
- **`BookstoreDbInitializer`** creates seed data. Port to EF Core's `HasData` seeding or an explicit `InitializeAsync` called once at startup behind a feature flag.
- **`ApplicationDbContext`** — review `DbContext.Configuration` usage; `Configuration.LazyLoadingEnabled`, `Configuration.ProxyCreationEnabled`, `Configuration.AutoDetectChangesEnabled` — EF Core has equivalent knobs with slightly different names (`ChangeTracker.LazyLoadingEnabled`, etc.).
- **`PaginatedList`** — ensure the `IPaginatedList` implementation doesn't rely on EF6-specific async extension methods (`ToListAsync` from `System.Data.Entity` vs `Microsoft.EntityFrameworkCore`).
- **Magick.NET native deps** on Linux — see §3.3.

### 5.5 Security
- Enable `System.Security.Cryptography` updates — .NET 8 removes several legacy crypto APIs; search for `TripleDES`, `MD5`, `RijndaelManaged`, `new SHA1CryptoServiceProvider()`.
- Scan for hard-coded secrets in `Web.config` / `App.config` during the config migration; move to SSM Parameter Store + IAM role for the ECS task.
- Enable the analyzers: `Microsoft.CodeAnalysis.NetAnalyzers` (on by default in .NET 8 SDK), consider `SecurityCodeScan.VS2019` or `Roslynator`.
- Dependency scanning: run `dotnet list package --vulnerable --include-transitive` in CI; gate merges on zero highs/criticals.

### 5.6 Observability
- Replace `System.Web` request tracing with `Microsoft.AspNetCore.Http.Extensions`'s `UseHttpLogging` middleware if desired.
- Replace the mix of NLog + AWS.Logger.NLog with `ILogger<T>` + `AWS.Logger.AspNetCore` *or* keep NLog via `NLog.Web.AspNetCore` + `AWS.Logger.NLog`. Choose **one** logging pipeline to simplify operations.
- Add OpenTelemetry (`OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`) if moving toward AWS Distro for OpenTelemetry (ADOT).

### 5.7 Testing gaps
- Existing solution has **no** test projects. Add at least:
  - `Bookstore.Domain.Tests` (xUnit) for entity/service unit tests.
  - `Bookstore.Data.Tests` (xUnit + Testcontainers.MsSql) for repository + EF integration.
  - `Bookstore.Web.Tests` (xUnit + `Microsoft.AspNetCore.Mvc.Testing` `WebApplicationFactory`) for end-to-end controller tests.
- Establish baseline coverage before the port; after each phase run both the baseline (net48) and upgraded (net8.0) suites and diff.
- Load test a representative storefront path (e.g. 100 concurrent book searches) before and after — the ASP.NET Core port should match or beat MVC 5 throughput; a regression signals misconfigured middleware or synchronous I/O.

### 5.8 Build / CI
- Pin SDK in `global.json`: `"sdk": { "version": "8.0.xxx", "rollForward": "latestFeature" }`.
- CI runner must have both the .NET 8 SDK and (for Phase 0/1) .NET Framework 4.8 developer pack. GitHub-hosted `windows-latest` has both.
- `TreatWarningsAsErrors` per phase (start off, turn on once nullable triage is done).
- Artifact naming: keep `Bookstore.Web` produced as a self-contained trim-safe deployment? Trimming is **not** recommended for MVC/Razor apps with runtime view compilation — expect reflection-based MVC model binding failures. Leave trimming off.

### 5.9 Documentation
- Update `README.md` to reflect .NET 8 SDK prerequisites, Linux container support, and the new dev workflow (`dotnet run`, `dotnet ef database update`).
- Update `CONTRIBUTING.md` if it references Visual Studio 2022 and .NET Framework 4.8 developer pack exclusively.

### 5.10 Licensing / third-party
- `System.Drawing.Common` is not present today (good); do not add it on Linux — it's Windows-only since .NET 6. Use Magick.NET (already present) or `SkiaSharp` for image work.
- `Microsoft.AspNet.*` packages drop — ensure no one relies on their specific licensing carve-outs.

### 5.11 Rollback plan
- Until Phase 4 completes, keep the classic `Bookstore.Web` deployable on Windows ECS by preserving its branch/tag.
- Use blue/green or weighted ECS service deployments for the cutover.
- Feature flags (`Microsoft.FeatureManagement`) around any behavior that changed semantics (auth redirect handling, cookie domain).

---

## 6. Condensed Phase Checklist

- [ ] Phase 0 — Discovery, baseline capture, Upgrade Assistant report.
- [ ] Phase 1 — All projects on SDK-style csproj, still net48, `packages.config` eliminated.
- [ ] Phase 2 — `Bookstore.Common` and `Bookstore.Domain` multi-targeted, published to internal feed.
- [ ] Phase 3 — `Bookstore.Data` on `net8.0` (EF6 kept or EF Core 8 adopted), published.
- [ ] Phase 4 — `Bookstore.Web` rewritten as ASP.NET Core 8 MVC, deployed on Linux container.
- [ ] Phase 5 — `Bookstore.Cdk` on `net8.0`, ECS stack updated for Linux Fargate.
- [ ] Phase 6 — Nullable / warnings-as-errors / analyzers / observability / docs.

End of plan.
