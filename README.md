# Mcp.Connector.Template

[![.NET](https://img.shields.io/badge/.NET-10.0-512bd4)](https://dotnet.microsoft.com/)
[![MCP SDK](https://img.shields.io/badge/MCP_SDK-1.0-blue)](https://github.com/modelcontextprotocol/csharp-sdk)
[![Build and Test](https://github.com/ADASK-B/Mcp.Connector.Template/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/ADASK-B/Mcp.Connector.Template/actions/workflows/build-and-test.yml)
[![CodeQL](https://github.com/ADASK-B/Mcp.Connector.Template/actions/workflows/codeql.yml/badge.svg)](https://github.com/ADASK-B/Mcp.Connector.Template/actions/workflows/codeql.yml)
[![Docker](https://img.shields.io/badge/Docker-GHCR-2496ed?logo=docker&logoColor=white)](https://github.com/ADASK-B/Mcp.Connector.Template/pkgs/container/platform-test-app)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Reusable template and deliberately small Platform Test Application** for
> [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) services in C#.
> The runnable reference is intentionally synthetic and does not claim production readiness.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Run Locally](#run-locally)
  - [Run in Docker](#run-in-docker)
- [Adding a New MCP Tool](#adding-a-new-mcp-tool)
- [Testing](#testing)
- [CI/CD Pipeline](#cicd-pipeline)
  - [Build and Test](#build-and-test)
  - [Signed App Release to F1](#signed-app-release-to-f1)
  - [CodeQL Analysis](#codeql-analysis)
  - [Dependency Review](#dependency-review)
  - [Dependabot](#dependabot)
- [GitHub Copilot Integration](#github-copilot-integration)
  - [Custom Agents](#custom-agents)
  - [Prompt Files](#prompt-files)
  - [Skills](#skills)
  - [Hooks](#hooks)
  - [Instruction Files](#instruction-files)
- [Governance & Templates](#governance--templates)
- [Container Configuration](#container-configuration)
- [Security](#security)
- [MCP Protocol Reference](#mcp-protocol-reference)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This repository has two deliberately compatible roles:

- the reusable C# MCP connector source template; and
- the independent runnable Platform Test Application/reference publisher used
  by the ADASK Platform program.

Keeping both roles here preserves the canonical four-repository reference
workspace. A fifth test-only repository would duplicate the same App publisher
boundary without proving a different contract.

The repository provides the following scaffolding:

- **ASP.NET Core Minimal API** exposing MCP tools over Streamable HTTP transport
- **Multi-stage Docker image** with a non-root runtime baseline on port 8080
- **GitHub Actions workflows** for CI, repository hygiene, security scanning, and signed OCI publishing
- **5 custom Copilot agents** with orchestrator pattern for AI-assisted development
- **6 prompt files** for common development workflows
- **3 skill guides** with step-by-step instructions for tools, TDD, and security hardening
- **Copilot hooks** for automatic build verification and test coverage enforcement
- **Dependabot** for automated dependency updates (NuGet + GitHub Actions)
- **CodeQL** for static application security testing (SAST)
- **Pull request template**, issue templates, and CODEOWNERS for governance

New connectors are created by using this repo as a GitHub template and adding
tool/service/model classes. The checked-in runnable reference stays intentionally
small so failures point to the Platform rather than application logic.

This repository currently proves that the independent Test App source builds
and that its liveness, readiness, and exact release-identity endpoints satisfy
their local contract tests. It also proves the local chart-to-file-to-`/config`
contract for one non-sensitive `application.message` value, without a chart,
environment, CLI, or application default. The tag-only publisher source defines
the same signed Application/Zarf evidence path used by independent Apps, but
source code alone is not publication evidence. Live setup-to-cluster
configuration, Secret, storage, controlled egress, metrics, a qualifying signed
release, delivery, activation, convergence, security, rollback, recovery,
air-gap, and production gates remain separate Platform-plan work.

---

## Included Example: Synthetic Echo Tool

The runnable reference exposes one deterministic, side-effect-free MCP tool.
It makes no network calls, reads no Secret, stores no state, and needs no public
Internet access.

| Component | File | Description |
|-----------|------|-------------|
| **Tool** | `Tools/SyntheticEchoTool.cs` | `echoSynthetic` - returns supplied synthetic test text and its length |
| **Model** | `Models/SyntheticEchoResponse.cs` | Deterministic response DTO |

**Example interaction:**
```
User:  "Echo the synthetic Platform test payload"
LLM:   → calls echoSynthetic(message: "platform-test-payload")
Tool:  → returns {"message":"platform-test-payload","length":21}
```

The input is limited to 256 characters and must not contain secrets or personal
data. The example demonstrates tool discovery, input validation,
`CancellationToken` handling, structured JSON, and unit/integration testing
without hiding Platform behavior behind an external service.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | .NET 10 (LTS), C# 14 |
| Framework | ASP.NET Core Minimal API - no controllers |
| MCP SDK | [`ModelContextProtocol.AspNetCore`](https://github.com/modelcontextprotocol/csharp-sdk) (Streamable HTTP) |
| Container | Docker multi-stage, Linux, port 8080 |
| Testing | xUnit, FluentAssertions, `Microsoft.AspNetCore.Mvc.Testing` |
| CI/CD | GitHub Actions → GHCR |
| SAST | GitHub CodeQL (C#) |
| Dependency Management | Dependabot (NuGet + GitHub Actions) |
| AI Assistance | GitHub Copilot (agents, prompts, skills, hooks) |

---

## Architecture

```mermaid
graph TD
    Client["MCP Client<br/>(Claude Desktop, VS Code Copilot, OpenAI)"]
    Client -->|"Streamable HTTP (JSON-RPC)"| Host

    subgraph Host["ASP.NET Core Host"]
        direction TB
        Endpoints["GET /healthz - Process health<br/>GET /readyz - Traffic readiness<br/>GET /version - Exact release identity<br/>GET /config - Non-sensitive generated value<br/>POST /mcp - MCP JSON-RPC"]
        SDK["MCP SDK Middleware<br/>initialize → tools/list → tools/call"]
        Tools["Synthetic Echo Tool [McpServerToolType]<br/>Auto-discovered via assembly scan"]
        Model["Deterministic response model"]

        Endpoints --> SDK
        SDK --> Tools
        Tools --> Model
    end
```

### Key Design Decisions

- **Tools are static classes** with `[McpServerToolType]` - the SDK discovers them automatically via `WithToolsFromAssembly()`
- **Method-level DI** - dependencies are injected as tool method parameters, not via constructors
- **No routing changes needed** - adding a new `[McpServerToolType]` class is enough; the SDK handles `tools/list` and `tools/call`
- **No OpenAPI** - tool discovery happens through the MCP protocol itself
- **No HTTPS** - TLS termination is handled at the PaaS/ingress level; the container listens on plain HTTP
- **No reference-app dependencies** - the checked-in Test App makes no external calls; connectors created from the template may add explicit typed services
- **Immutable runtime identity** - `/version` reads release identity embedded at build time from `release/release-input.json`; there is no environment or runtime fallback
- **One configuration path** - the chart requires centrally generated `application.message`, mounts one typed JSON file, and the process fails startup if that file is absent or invalid
- **One generated runtime boundary** - labels, ServiceAccount selection, probes, security context and optional generic Secret wiring come only from `platformRuntime`; the App chart does not install parallel RBAC, NetworkPolicy, routing or customer values

---

## Project Structure

```
Mcp.Connector.Template/
├── README.md                              # ← You are here
├── Mcp.Connector.Template.slnx           # Solution file
├── Directory.Build.props                 # Global build settings (TFM, nullable, warnings)
├── .editorconfig                          # Code style and formatting rules
│
├── .vscode/
│   └── mcp.json                          # VS Code Copilot MCP server configuration
│
├── Mcp.Connector.Template/               # Main application project
│   ├── Program.cs                        # Host, DI, MCP and lifecycle endpoints
│   ├── Tools/                            # MCP tool classes ([McpServerToolType])
│   │   └── SyntheticEchoTool.cs
│   ├── Models/                           # Typed tool and lifecycle contracts
│   │   ├── ApplicationConfiguration.cs
│   │   ├── ApplicationConfigurationResponse.cs
│   │   ├── ApplicationReleaseIdentity.cs
│   │   ├── ApplicationVersionResponse.cs
│   │   ├── HealthStatusResponse.cs
│   │   └── SyntheticEchoResponse.cs
│   ├── Dockerfile                        # Multi-stage container build
│   ├── appsettings.json                  # Framework logging/host settings only
│   └── Properties/
│       └── launchSettings.json           # Local dev (port 5076) + Docker profile
│
├── Mcp.Connector.Template.Tests/         # Test project
│   ├── Unit/                             # Tool logic and fail-closed contract parsing
│   │   ├── ApplicationConfigurationTests.cs
│   │   ├── ApplicationReleaseIdentityTests.cs
│   │   └── SyntheticEchoToolTests.cs
│   ├── Fixtures/                         # Synthetic local-test input only
│   │   └── application-configuration.json
│   ├── Integration/                      # WebApplicationFactory-based tests
│   │   ├── LifecycleEndpointTests.cs
│   │   └── McpEndpointTests.cs
│   └── TestInfrastructure/               # Shared test setup
│       └── CustomWebApplicationFactory.cs
│
└── .github/                              # GitHub configuration (see below)
    ├── copilot-instructions.md
    ├── dependabot.yml
    ├── CODEOWNERS
    ├── pull_request_template.md
    ├── ISSUE_TEMPLATE/
    ├── workflows/
    ├── agents/
    ├── prompts/
    ├── skills/
    ├── hooks/
    └── instructions/
```

---

## Getting Started

### Prerequisites

| Requirement | Version |
|-------------|---------|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0+ |
| [Docker](https://www.docker.com/get-started) | 20.10+ (optional, for container builds) |
| [VS Code](https://code.visualstudio.com/) | Latest, with GitHub Copilot extension |

### Run Locally

```bash
# Clone from template
gh repo create my-connector --template ADASK-B/Mcp.Connector.Template --clone

# Restore, build, test
cd my-connector
dotnet restore --locked-mode
dotnet build --configuration Release --no-restore
dotnet test --configuration Release --no-build --verbosity normal

```

The production entrypoint intentionally refuses to start without the generated
configuration file at `/etc/adask/platform-test/configuration.json`. Integration
tests inject an exact synthetic value without introducing a runtime fallback.

### Run in Docker

```bash
# Build the image
docker build -f Mcp.Connector.Template/Dockerfile -t mcp-connector .

# Run with the explicitly test-only synthetic fixture
docker run -p 8080:8080 \
  --mount type=bind,src="$(pwd)/Mcp.Connector.Template.Tests/Fixtures/application-configuration.json",dst=/etc/adask/platform-test/configuration.json,readonly \
  mcp-connector
```

The containerized server listens on `http://localhost:8080`; `/config` returns
the exact synthetic fixture value. Customer operation does not use this mount
command: `platformctl` generates the Helm value from the canonical resolved
setup model, and the release chart renders and mounts the file.

### Connect an MCP Client

Point any MCP-compatible client to the server URL:

| Client | Configuration |
|--------|--------------|
| **VS Code Copilot** | Already preconfigured in `.vscode/mcp.json` - just start the Docker container |
| **Claude Desktop** | Add to `claude_desktop_config.json` as remote MCP server |
| **OpenAI Responses API** | Use as remote MCP server URL |

**Local test with Docker + VS Code Copilot:**

```bash
# This fixture is for local source testing only, not customer desired state.
docker run -p 8080:8080 \
  --mount type=bind,src="$(pwd)/Mcp.Connector.Template.Tests/Fixtures/application-configuration.json",dst=/etc/adask/platform-test/configuration.json,readonly \
  mcp-connector
```

The `.vscode/mcp.json` in this repo is preconfigured to connect to `http://localhost:8080/mcp`. Once the container is running, VS Code Copilot can use the `echoSynthetic` tool directly in chat.

---

## Adding a New MCP Tool

> **AI-Assisted:** Use the `@mcp-tool-creator` agent in VS Code Copilot Chat or the `/add-mcp-tool` prompt file to scaffold a complete tool automatically.

### Manual Steps

1. **Create the Tool class** in `Tools/<Name>Tool.cs`:

   ```csharp
   [McpServerToolType]
   public static class JiraTool
   {
       [McpServerTool(Name = "listIssues"), Description("Lists Jira issues for a project")]
       public static async Task<string> ListIssues(
           JiraService jiraService,
           [Description("Jira project key, e.g. 'PROJ'")] string projectKey,
           CancellationToken cancellationToken)
       {
           ArgumentException.ThrowIfNullOrWhiteSpace(projectKey);
           var result = await jiraService.GetIssuesAsync(projectKey, cancellationToken);
           return JsonSerializer.Serialize(result);
       }
   }
   ```

2. **Create the Service** in `Services/<ApiName>Service.cs` (if calling an external API)

3. **Create Models** in `Models/<Domain>Models.cs` (record types for DTOs)

4. **Register DI** in `Program.cs`: `builder.Services.AddHttpClient<JiraService>();`

5. **Add unit tests** in `Tests/Unit/<Name>ToolTests.cs`

6. **Add integration tests** in `Tests/Integration/`

7. **Done** - `WithToolsFromAssembly()` auto-discovers the new tool. No routing changes.

---

## Testing

### Framework

| Component | Package |
|-----------|---------|
| Test Framework | xUnit 2.9+ |
| Assertions | FluentAssertions (`Should().Be...()` style) |
| Integration Host | `Microsoft.AspNetCore.Mvc.Testing` (WebApplicationFactory) |
| Coverage | Coverlet |

### Conventions

- **Unit tests** cover tool logic, input validation, and DTO mapping in isolation
- **Integration tests** spin up an in-memory host via `WebApplicationFactory<Program>`
- **All external APIs are mocked** - zero real network calls in the test suite
- **TDD preferred** - Red → Green → Refactor

### Run Tests

```bash
# All tests
dotnet test --configuration Release --verbosity normal

# Specific test file
dotnet test --filter "FullyQualifiedName~SyntheticEchoToolTests"

# With coverage
dotnet test --collect:"XPlat Code Coverage"
```

---

## CI/CD Pipeline

The workflows pin actions by commit and scope permissions to each task. The [hygiene workflow](.github/workflows/repository-hygiene.yml) reports possible unused Python code and Actions storage. Review dynamic tool registration before removing code.

### Build and Test

The app and tests each commit a NuGet `packages.lock.json`. Restore runs in locked mode, including the container build. For an intentional dependency change, run `dotnet restore -p:RestoreLockedMode=false --force-evaluate`, review the direct and transitive changes and their content hashes, then run `dotnet restore --locked-mode` and the tests before committing the affected lock files.

**File:** `.github/workflows/build-and-test.yml`  
**Triggers:** Push to `main`, Pull Request to `main`

Runs `dotnet restore --locked-mode` → `dotnet build` → `dotnet test`. This is the primary CI gate - must pass before any PR can be merged.

| Step | Command |
|------|---------|
| Restore | `dotnet restore --locked-mode` |
| Build | `dotnet build --no-restore --configuration Release` |
| Test | `dotnet test --no-build --configuration Release --verbosity normal` |

### Signed App Release to F1

**File:** `.github/workflows/release.yml`
**Trigger:** reviewed SemVer tag (`v*`)

The tag workflow accepts only the exact `v1.1.1` release input and a source
commit already contained in `main`. It verifies a vendored snapshot of the
Foundation's ApplicationContract v1alpha9 and delivery-package schemas against
their immutable source commit and SHA-256 digests, runs unit/negative/chart
contract gates, builds one Linux/amd64 OCI layout, and scans the image plus
rendered chart before the first F1 mutation.

It publishes the image to `ghcr.io/adask-b/platform-test-app`, the chart to
`ghcr.io/adask-b/platform-test-app/charts/platform-test-app`, and an
availability-only signed Zarf package to
`ghcr.io/adask-b/platform-test-app/packages/application-platform-test-app`.
The image and chart each receive an exact keyless signature plus SPDX, SLSA v1,
typed vulnerability-scan and reviewed release-owned MIT licence attestations;
all are read back against the exact tag-workflow identity. The Zarf package is
created from those digest-bound subjects, keyless-signed, published and
re-verified. A separately keyless-signed publisher manifest records only gates
that actually completed.

The blocking Trivy reports and immutable evidence are retained even when the
best-effort image SARIF mirror is unavailable. The workflow never writes to F2,
never activates Git or Kubernetes desired state, never uses ORAS and never
publishes `latest`. `release/release-input.json` keeps production eligibility
false and explicitly records the still-open F2, complete OSS-distribution,
runtime-convergence, production-gate and server-side branch-protection gaps.

| Step | Action |
|------|--------|
| Validate | Exact tag/main ancestry; closed source, .NET, CUE, Helm and negative contract gates |
| Build | One verified Linux/amd64 OCI layout; exact pinned SDK/runtime materials |
| Evidence | Blocking image/chart Trivy results, separate SPDX SBOMs, SLSA v1 and narrow licence evidence |
| Trust | Keyless Cosign signatures/attestations plus a keyless signed Zarf package, all read back against the exact workflow identity |
| Availability | Image, chart and package in Publisher F1 only; customer-selected Approved Delivery to F2b remains separate |

### CodeQL Analysis

**File:** `.github/workflows/codeql.yml`  
**Triggers:** Push to `main`, Pull Request to `main`, Weekly (Monday 03:27 UTC)

GitHub's static application security testing (SAST). Scans C# code for vulnerabilities like SQL injection, XSS, path traversal, and more. Results appear under **Security → Code scanning alerts**.

### Dependency Review

**File:** `.github/workflows/dependency-review.yml`  
**Triggers:** Pull Request to `main`

Checks every PR for newly introduced dependencies with known vulnerabilities. Blocks the PR if any dependency has a security advisory with severity ≥ `moderate`. Posts a summary comment directly in the PR.

### Dependabot

**File:** `.github/dependabot.yml`  
**Schedule:** Weekly (Monday)

Automatically creates PRs for outdated dependencies:

| Ecosystem | Directory | Prefix | Labels |
|-----------|-----------|--------|--------|
| GitHub Actions | `/` | `ci:` | `dependencies`, `github-actions` |
| NuGet | `/Mcp.Connector.Template` | `deps:` | `dependencies`, `nuget` |

---

## GitHub Copilot Integration

This template includes a comprehensive Copilot configuration that turns VS Code into an AI-powered development environment tailored to this project.

### Custom Agents

Five specialist agents follow an **orchestrator pattern** - use the orchestrator for cross-domain tasks, or call specialists directly for single-domain work.

| Agent | File | Purpose |
|-------|------|---------|
| **orchestrator** | `.github/agents/orchestrator.agent.md` | Plans, delegates, and reviews multi-step tasks. Has access to all tools and all subagents (`agents: ['*']`). Use for tasks spanning 2+ domains. |
| **mcp-tool-creator** | `.github/agents/mcp-tool-creator.agent.md` | Scaffolds complete MCP tools: Tool class, Service, Models, DI registration, and test stubs. |
| **test** | `.github/agents/test.agent.md` | TDD specialist - writes, fixes, and improves unit and integration tests. |
| **security** | `.github/agents/security.agent.md` | Hardens GitHub Actions workflows, audits dependencies, checks for secrets exposure. |
| **docs** | `.github/agents/docs.agent.md` | Creates and maintains PR/issue templates, developer documentation, and governance files. |

**Usage in VS Code:**
```
@orchestrator Add a new tool that calls the Jira API to list issues
@mcp-tool-creator Create a tool that queries a documented external API
@test Write tests for the SyntheticEchoTool class
@security Review the CI workflows for supply chain risks
```

### Prompt Files

Reusable prompt templates for common development tasks. Access them in VS Code Copilot Chat.

| Prompt | File | Description |
|--------|------|-------------|
| **Add MCP Tool** | `.github/prompts/add-mcp-tool.prompt.md` | Full scaffolding for a new MCP tool (Tool + Service + Models + DI + Tests) |
| **TDD Feature** | `.github/prompts/tdd-feature.prompt.md` | Red → Green → Refactor workflow for a new feature |
| **Write Tests** | `.github/prompts/write-tests.prompt.md` | Generate tests for the currently open file |
| **Security Review** | `.github/prompts/security-review.prompt.md` | Lightweight threat model for code changes |
| **Harden Actions** | `.github/prompts/harden-actions.prompt.md` | SHA pinning, least-privilege permissions audit |
| **PR Ready** | `.github/prompts/pr-ready.prompt.md` | Pre-merge readiness checklist |

### Skills

Detailed step-by-step guides that agents and prompts reference for domain-specific tasks.

| Skill | Directory | Steps | Description |
|-------|-----------|-------|-------------|
| **MCP Tool Creation** | `.github/skills/mcp-tool-creation/` | 7 | Complete guide for adding a new MCP tool to the project |
| **TDD for MCP** | `.github/skills/tdd-mcp/` | Multi-phase | Red/Green/Refactor workflow tailored to MCP tools |
| **Actions Security** | `.github/skills/actions-security/` | 8 | Hardening GitHub Actions - SHA pinning, permissions, CodeQL, Dependabot |

### Hooks

VS Code Copilot hooks that run automatically during agent interactions to enforce quality standards.

| Hook | File | Trigger | Purpose |
|------|------|---------|---------|
| **Build Check** | `.github/hooks/build-check.json` | Agent Stop | Runs `dotnet build` after code generation to catch compile errors immediately |
| **Test Nudge** | `.github/hooks/test-nudge.json` | Agent Stop | Scans for Tool/Service classes without corresponding unit test files. Blocks the agent and requests test creation if coverage gaps are found. |
| **README Check** | `.github/hooks/readme-check.json` | Session Start | Verifies README.md is in sync with the codebase — file references, counted items (workflows, agents, prompts, skills, hooks), and test count. |

The Test Nudge hook uses OS-specific scripts:
- **Windows:** `.github/hooks/scripts/check-missing-tests.ps1` (PowerShell 5.1 compatible)
- **Linux/macOS:** `.github/hooks/scripts/check-missing-tests.sh` (Bash)

The README Check hook uses OS-specific scripts:
- **Windows:** `.github/hooks/scripts/check-readme-freshness.ps1` (PowerShell 5.1 compatible)
- **Linux/macOS:** `.github/hooks/scripts/check-readme-freshness.sh` (Bash)

### Instruction Files

| File | Scope | Purpose |
|------|-------|---------|
| `.github/copilot-instructions.md` | All files | Project overview, architecture rules, coding conventions, security rules, testing standards |
| `.github/instructions/csharp-mcp.instructions.md` | `**/*.cs` | C#-specific coding guidelines for MCP development |

---

## Governance & Templates

### CODEOWNERS

**File:** `.github/CODEOWNERS`

Automatically assigns reviewers based on file paths. The `@ADASK-B/platform` team is configured as the default owner for all files, with specific entries for:

- `.github/` - CI/CD and configuration
- `Tools/`, `Services/`, `Models/` - Application code
- `Tests/` - Test code
- `Dockerfile` - Container configuration

### Pull Request Template

**File:** `.github/pull_request_template.md`

Every PR is pre-populated with a structured checklist covering:

- **Code Quality** - Conventions, English-only, conventional commits
- **MCP Tools** - Descriptions, validation, error handling, CancellationToken
- **Testing** - Unit tests, integration tests, mocked HTTP, green test suite
- **Security** - No secrets, no TODO placeholders, trusted dependencies

### Issue Templates

| Template | File | Labels |
|----------|------|--------|
| Bug Report | `.github/ISSUE_TEMPLATE/bug_report.md` | `bug` |
| Feature Request | `.github/ISSUE_TEMPLATE/feature_request.md` | `enhancement` |

---

## Container Configuration

| Setting | Value |
|---------|-------|
| Base Image | `mcr.microsoft.com/dotnet/aspnet:10.0` |
| Build Image | `mcr.microsoft.com/dotnet/sdk:10.0` |
| Port | 8080 |
| User | Non-root (`USER $APP_UID`) |
| Build | Multi-stage (SDK excluded from final image) |
| State | Stateless - no volumes, no persistent storage |

The Dockerfile uses a multi-stage build:

1. **base** - ASP.NET runtime, non-root user, port 8080
2. **build** - SDK image, restores and compiles the project
3. **publish** - Publishes the project for release
4. **final** - Copies published output into the base image

---

## Security

This template enforces security at multiple levels:

### Code Level
- **Input validation** on all MCP tool parameters before use
- **No secrets in code** - use environment variables or secrets managers
- **Structured logging** - never log tokens, passwords, or sensitive request bodies
- **Error handling** - wrap external API calls, never leak raw exceptions to MCP clients

### Container Level
- **Non-root execution** (`USER $APP_UID`)
- **Multi-stage builds** - SDK and build tools excluded from the final image
- **No secrets in images** - environment variables only
- **Plain HTTP** - TLS terminated at PaaS/ingress, not in the container

### CI/CD Level
- **SHA-pinned actions** - all GitHub Actions use full commit SHAs, not mutable tags
- **Least-privilege permissions** - minimal read access or empty permissions by default, scoped per job
- **CodeQL SAST** - weekly and on every PR
- **Dependency Review** - blocks PRs with vulnerable dependencies (severity ≥ moderate)
- **Dependabot** - weekly automated dependency updates for NuGet and Actions

### Supply Chain
- **Dependabot** monitors NuGet packages and GitHub Actions for vulnerabilities
- **Dependency Review** prevents introducing known-vulnerable dependencies
- **CODEOWNERS** requires team review for all changes

---

## MCP Protocol Reference

| Concept | Details |
|---------|---------|
| **Endpoint** | `POST /mcp` - JSON-RPC over Streamable HTTP |
| **Transport** | Streamable HTTP (`WithHttpTransport` + `MapMcp`) |
| **Tool Discovery** | `WithToolsFromAssembly()` scans for `[McpServerToolType]` classes |
| **Tool Invocation** | `[McpServerTool]` methods are called by the SDK on `tools/call` |
| **Parameter Schema** | Auto-generated from `[Description]` attributes |
| **Liveness** | `GET /healthz` - process health for container orchestration |
| **Readiness** | `GET /readyz` - whether this dependency-free Test App can accept traffic |
| **Release Identity** | `GET /version` - exact `applicationId` and `releaseVersion` baked from release input |
| **Configuration** | `GET /config` - exact non-sensitive value received through the generated mounted-file contract |
| **Compatible Clients** | OpenAI Responses API, Claude Desktop, VS Code Copilot, and any MCP client |

### Resources

| Resource | URL |
|----------|-----|
| MCP C# SDK | https://github.com/modelcontextprotocol/csharp-sdk |
| MCP Specification | https://modelcontextprotocol.io/specification |
| ASP.NET Core Transport | https://github.com/modelcontextprotocol/csharp-sdk/blob/main/src/ModelContextProtocol.AspNetCore/README.md |
| SDK Samples | https://github.com/modelcontextprotocol/csharp-sdk/tree/main/samples |
| OpenAI MCP Guide | https://platform.openai.com/docs/guides/tools-remote-mcp |

---

## Contributing

### Quick Start

1. Create a feature branch from `main`
2. Make changes following the conventions in `.github/copilot-instructions.md`
3. Write/update tests (TDD preferred)
4. Verify locally:
   ```bash
   dotnet restore --locked-mode
   dotnet build --configuration Release --no-restore
   dotnet test --configuration Release --no-build --verbosity normal
   ```
5. Push and open a PR - the PR template checklist will guide you through the review

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add connector status tool
fix: reject oversized synthetic payload
test: add unit tests for input validation
ci: pin actions/checkout to SHA
docs: update README with new tool guide
```

### PR Guidelines

- **Small, focused PRs** - one tool, one bug fix, or one refactoring per PR
- **Clear descriptions** - what changed, why, and how to verify
- **Example tool calls** - include request/response examples for new MCP tools
- **All checks must pass** - Build, CodeQL, Dependency Review

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
