# Implementation Plan: Dependency refresh (December 2026)

**Feature**: `016-dependency-refresh-dec-2026` | **Date**: 2026-12-08 | **Spec**: [spec.md](spec.md)

## Summary

Bump the .NET SDK 11.0.100 → 11.0.101 (security servicing release of 2026-12-08), the Blazor
WebAssembly packages 11.0.0 → 11.0.1 and Microsoft.NET.Test.Sdk 18.12.0 → 18.13.0. Refresh the
`tools/mermaid` lockfile (`npm update`) so transitive packages, including the vulnerable dompurify,
are current, and re-render the diagrams whose file names change with the locked mermaid version.
Puppeteer 26 stays held back. Ship through a PR, squash-merged after CI.

## Technical Context

- **Language/Version**: C# / .NET 11 (Blazor WebAssembly)
- **Primary Dependencies** (licenses checked on the old and new version of each bump):

| Package / tool | From | To | License (old → new) |
|---|---|---|---|
| .NET SDK (`global.json`) | 11.0.100 | 11.0.101 | MIT → MIT |
| Microsoft.AspNetCore.Components.WebAssembly | 11.0.0 | 11.0.1 | MIT → MIT |
| Microsoft.AspNetCore.Components.WebAssembly.DevServer | 11.0.0 | 11.0.1 | MIT → MIT |
| Microsoft.NET.Test.Sdk (3 test projects) | 18.12.0 | 18.13.0 | MIT → MIT |
| mermaid (locked, transitive in `tools/mermaid`) | 12.3.0 | 12.4.1 | MIT → MIT |
| dompurify (locked, transitive) | 3.4.17 | 3.5.1 | (MPL-2.0 OR Apache-2.0) → same |
| other locked npm transitives (fonts OFL-1.1, elkjs EPL-2.0 OR GPL-3.0-or-later, commander, cytoscape, react-aria, …) | various | latest in range | unchanged |

- **Unchanged (already latest stable)**: bunit 2.15.2, xunit.v3 4.0.4, xunit.runner.visualstudio 4.0.2, Microsoft.Playwright (+ .Xunit.v3) 1.65.2, Markdig 1.6.0, YamlDotNet 18.1.1, @mermaid-js/mermaid-cli 12.2.0, puppeteer 25.19.0, every GitHub Action (latest major tags), Node 24 in CI.
- **Held back**: puppeteer 26.0.0 (Apache-2.0), because mermaid-cli 12.2.0 declares peer `puppeteer ^25`. No .NET 12 exists yet.
- **Testing**: xUnit v3, bUnit, Playwright for .NET; full suite with `RUN_E2E=1`
- **Constraints**: PR, then squash-merge; Actions on `@vN`; csproj files stay slim

## Constitution Check

| Principle | Status | Notes |
|---|---|---|
| I. Blazor/C# first, minimal JS | ✅ | No interop change. |
| II. .NET 11 | ✅ | SDK 11.0.101, still 11. |
| III. Tested, green before deploy | ✅ | Full suite including E2E. |
| IV. Latest stable, free licenses | ✅ | Every bump keeps its free license. |
| V. Deploy through GitHub Pages | ✅ | PR, then squash-merge. |
| VI. Accessible by default | ✅ | No UI change. |
| VII. Documented, with diagrams | ✅ | Specs 006/008, sidebar, index. |
| VIII. Spec first | ✅ | This spec. |
| IX. Snappy and lean at every scale | ✅ | Engine unchanged. |

## Design

`npm update` in `tools/mermaid` only moves packages inside the ranges their parents declare, so
mermaid-cli and puppeteer stay where they are. The diagram hash includes the locked mermaid
version (`SettingsFingerprint`), so the lockfile refresh renames all 32 SVGs; DocsBuilder
re-renders them and deletes the old ones. Content comparison showed no visual change.

## Project Structure

```text
global.json
src/Blazor2048/Blazor2048.csproj
tests/Blazor2048.Tests/Blazor2048.Tests.csproj
tests/Blazor2048.ComponentTests/Blazor2048.ComponentTests.csproj
tests/Blazor2048.E2ETests/Blazor2048.E2ETests.csproj
tools/mermaid/package-lock.json
docs/diagrams/*.svg
docs/toc.yml
docs/spec-driven-development.md
specs/016-dependency-refresh-dec-2026/
specs/015-dotnet-11/tasks.md
specs/008-dependency-policy/plan.md
specs/006-in-app-docs/plan.md
```

## Complexity Tracking

None.
