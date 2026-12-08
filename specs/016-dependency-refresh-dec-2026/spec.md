# Feature Specification: Dependency refresh (December 2026)

**Feature**: `016-dependency-refresh-dec-2026` | **Created**: 2026-12-08 | **Status**: Implemented (written before the changes)

## Original Request

> Do updates again

- **Source**: Message from Garrett, sent from his machine
- **Date**: 2026-12-08

This follows the earlier full refresh in [013](../013-full-dependency-refresh/spec.md) and the
.NET 11 upgrade in [015](../015-dotnet-11/spec.md). The weekly Dependabot runs last ran on
2026-12-07; the .NET 11.0.1 servicing release (SDK 11.0.101) shipped on 2026-12-08, after them.

This PR also ticks [015](../015-dotnet-11/tasks.md) T010: PR #14 was squash-merged as
[`83adb8a`](https://github.com/gkizior/blazor-2048/commit/83adb8a), and the live footer and the repo
description/topics were confirmed to say .NET 11 after the deploy.

## User Scenarios & Testing

### User Story 1 - Everything is on its latest stable version (Priority: P1)

The .NET SDK, every NuGet package, the npm diagram tooling and every GitHub Action are on their
highest stable version, with a free-to-use license that did not change between old and new.

**Why this priority**: This is the request.

**Independent Test**: `dotnet list package --outdated` reports nothing for top-level packages;
`npm outdated` in `tools/mermaid` reports only puppeteer 26 (held back); `npm audit` reports no
vulnerabilities.

**Acceptance Scenarios**:

1. **Given** `global.json`, **When** it is read, **Then** the SDK is the latest stable 11.0.x (11.0.101), with `rollForward: latestFeature` and the Microsoft.Testing.Platform runner kept.
2. **Given** the csproj files, **When** they are read, **Then** the WebAssembly packages are 11.0.1 and Microsoft.NET.Test.Sdk is 18.13.0, and the files are otherwise unchanged (still simple, spec 014).
3. **Given** `tools/mermaid/package-lock.json`, **When** it is read, **Then** transitive packages are current within their parents' ranges, including dompurify 3.5.1 (fixes the high-severity advisory GHSA-qm7q-q8h9-jg8q / GHSA-hrxw-jjj6-2g2j in dompurify ≤ 3.4.18) and mermaid 12.4.1.
4. **Given** the workflow, **When** it is read, **Then** every Action uses a plain `@vN` major tag that is the latest major.

### User Story 2 - Majors that need a decision stay held (Priority: P1)

**Acceptance Scenarios**:

1. **Given** puppeteer 26.0.0, **When** mermaid-cli is checked, **Then** the latest mermaid-cli (12.2.0) still declares peer `puppeteer ^25`, so puppeteer stays on 25.19.0 and the Dependabot ignore rule from PR #20 stays.
2. **Given** .NET, **When** the release index is checked, **Then** there is no .NET 12 channel; the repo stays on .NET 11, and any future .NET major is Garrett's decision.

### User Story 3 - Docs and specs match (Priority: P2)

**Acceptance Scenarios**:

1. **Given** spec 008's version table and spec 006's dependency line, **When** they are read, **Then** they list the current versions.
2. **Given** the docs sidebar and spec index, **When** they are read, **Then** 016 is listed like the earlier specs.

### Edge Cases

- The diagram file names include the locked mermaid version, so the mermaid 12.4.1 lockfile change renames every SVG. The SVG content is compared and is identical apart from the hash-based ids.
- No prereleases.

## Requirements

### Functional Requirements

- **FR-001**: `global.json` MUST pin SDK 11.0.101.
- **FR-002**: `Microsoft.AspNetCore.Components.WebAssembly` and `.DevServer` MUST be 11.0.1; `Microsoft.NET.Test.Sdk` MUST be 18.13.0.
- **FR-003**: `tools/mermaid/package-lock.json` MUST be refreshed to the latest versions allowed by the parents' ranges; mermaid-cli stays 12.2.0 and puppeteer stays 25.19.0.
- **FR-004**: The puppeteer-major ignore rule in `.github/dependabot.yml` MUST stay while mermaid-cli only supports puppeteer 25.
- **FR-005**: GitHub Actions MUST stay on plain `@vN` tags.
- **FR-006**: Spec 008, spec 006, the docs sidebar and the spec index MUST be updated; spec 015 T010 MUST be ticked.
- **FR-007**: The change MUST go through a PR that is squash-merged after CI passes. Nothing is pushed to `main` directly.

## Success Criteria

- **SC-001**: All test suites pass with `RUN_E2E=1` (at least 375 tests), and CI on `main` deploys the merge commit.
- **SC-002**: The live footer shows .NET 11.0.1 and the merge SHA.

## Assumptions

- Transitive NuGet packages pinned by their parents (bunit's Microsoft.AspNetCore.* 11.0.0, AngleSharp; xunit's Microsoft.Bcl.AsyncInterfaces 6.0.0; the test SDK's ApplicationInsights 2.23.0) are left to their parents; no overrides are added to keep csproj files clean.
- Node 24 stays in CI: it is an active LTS line, and Node 26 is also LTS now. Switching CI's Node major is not needed for any update here.
