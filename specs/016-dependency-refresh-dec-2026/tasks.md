# Tasks: Dependency refresh (December 2026)

**Input**: [spec.md](spec.md), [plan.md](plan.md)

- [x] T001 Spec, plan and tasks
- [x] T002 Tick spec 015 T010 (PR #14 / `83adb8a`, deploy and repo metadata confirmed)
- [x] T003 SDK 11.0.101 in `global.json`
- [x] T004 WebAssembly + DevServer 11.0.1; Microsoft.NET.Test.Sdk 18.13.0; verify licenses
- [x] T005 Refresh `tools/mermaid` lockfile (dompurify 3.5.1, mermaid 12.4.1, other transitives); re-render diagrams; confirm puppeteer 26 still unsupported by mermaid-cli 12.2.0
- [x] T006 Check Actions, Node in CI, Playwright browsers, workloads and dotnet tools; open PRs (none open)
- [x] T007 Update spec 008 version table, spec 006 dependency line, docs sidebar and spec index
- [ ] T008 Full suite with `RUN_E2E=1`; open the PR, squash-merge after CI, confirm the main deploy and live footer
