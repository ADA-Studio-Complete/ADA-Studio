# ADA Project Manifest

> This file is the working contract for ADA (AFP Datastream Assistant). It records the problem, the verified product baseline, the decisions that shape implementation, and the next useful work. Update it when behavior, scope, or priorities change.

**Last reviewed:** 2026-08-21  
**Repository:** `AFP-Datastream-Assistant-ADA-V2.0`  
**Active branch:** `epub-featuresv2`  
**Default branch:** `main`

---

## Executive Summary

ADA is a Windows desktop engineering tool for inspecting, validating, rendering, and comparing IBM Advanced Function Presentation (AFP) and MO:DCA datastreams. It helps print engineers and support teams move from raw bytes to structured fields, from structured fields to a visual page, and from a visual discrepancy back to the exact source location.

The problem is not simply that AFP is complex. The costly problem is that diagnosing an AFP output issue requires several disconnected tools and a large amount of specialist knowledge. ADA brings those investigation steps into one local-first workflow: open a file, browse its hierarchy, decode fields from definitions, render the page, compare revisions, inspect resources, validate structure, and extract text.

The core experience is deterministic and works without an external service. AI assistance is optional and provides explanations or natural-language discovery; it is never the authority for parsing or validation. The current implementation is feature-rich and usable, with active work focused on rendering fidelity, parser resilience, visual diff traceability, documentation, and regression coverage.

## Project Status

**Status: Active development; core workflows implemented; rendering and release hardening in progress.**

Verified baseline:

- `dotnet build ADA.sln` succeeds locally.
- `dotnet test ADA.Tests\ADA.Tests.csproj --no-build` succeeds locally with 54 passing tests in the current runtime-aware setup.
- The solution build completes for both the ADA application and ADA.Tests projects.
- The application targets `.NET 8` and WPF on Windows.
- AI-assisted workflows are stabilized to Azure OpenAI configuration using `AZURE_OPENAI_API_KEY` / `ADA_AI_API_KEY` and optional `ai_api_key.txt` file sources.
- The active branch contains uncommitted rendering/parser and documentation work. Treat the working tree as the current development baseline, not as a released package.
- The current VS Code task `shell: build run` is not reliable in `cmd` because it uses `;` command chaining. Use the CLI commands in [Validation](#validation) until that task is corrected.

## Problem and Users

### Problem Statement

AFP/MO:DCA files encode document structure, text, graphics, images, overlays, fonts, and routing metadata in binary structured fields. When output is wrong, teams need to answer questions such as:

- Which field or resource caused the visible difference?
- Is the difference intentional, structural, positional, or merely byte noise?
- Where is the affected content on the page and in the source file?
- Does the file contain invalid grouping, missing references, or suspicious payloads?

Today, answering those questions often means switching between hex viewers, AFP utilities, image tools, and ad hoc scripts. That slows diagnosis, makes results difficult to reproduce, and forces non-specialists to rely on a small number of experts.

### Primary Users

- Print and composition engineers diagnosing AFP output.
- CCM developers investigating document changes and resource usage.
- QA analysts comparing baseline and revised datastreams.
- Production support teams triaging malformed or unexpected files.

### Secondary Users

- Maintainers who need repeatable parser and renderer diagnostics.
- Analysts who need searchable text, TLE metadata, or extracted resources.
- New team members learning AFP and MO:DCA through the data itself.

## Desired Outcome

For a representative AFP file, a user should be able to:

1. Open the file and understand its document/page/object hierarchy.
2. Inspect a structured field at its exact byte offset with decoded properties and hex data.
3. Render the relevant page well enough to connect source data to visible output.
4. Compare two files and navigate from a difference to the affected page and source context.
5. Validate structural issues and inspect embedded resources without leaving ADA.
6. Export evidence that another engineer can reproduce and verify.

Success means shorter diagnosis time, fewer tool changes, clearer handoffs, and a trustworthy link between binary evidence and visual behavior. It does not require perfect standards coverage for every opaque AFP payload on day one.

## Product Boundaries

### In Scope

- Schema-driven AFP structured-field, triplet, and PTOCA decoding.
- Hierarchical Explore navigation with offsets, lengths, properties, hex, and EBCDIC-aware views.
- Approximate page rendering for PTX text, GOCA graphics, IOCA/object-container images, overlays, page segments, and placeholders.
- Semantic comparison with bypass rules, coordinate tolerances, page synchronization, and visual highlights.
- Resource discovery, preview, dependency inspection, and raw extraction.
- TLE dashboard and configurable validation rules.
- PTX text extraction, filtering, search highlighting, page navigation, copy, and CSV export.
- MO:DCA health checks with summary and issue-level drill-down.
- Local settings, light/dark themes, optional AI assistance, speech dictation, and Windows distribution support.

### Explicitly Out of Scope

- Authoring or rewriting AFP documents.
- A cloud-hosted processing backend for core functionality.
- Claiming complete standards conformance for every opaque payload.
- Treating AI responses as parse truth, validation evidence, or a substitute for source bytes.
- Broad architectural rewrites that do not improve a user workflow, testability, or reliability.

## Product Principles

### Evidence Before Interpretation

Every explanation, highlight, or health finding should be traceable to a structured field, payload, offset, resource, or rendering decision. Keep raw data available when decoding is partial.

### Deterministic Core, Optional Assistance

Parsing, rendering, comparison, validation, and extraction must work without a token or network call. AI can explain and search, but it must not silently change deterministic results.

### Visual Results Must Keep Their Coordinates

AFP positions are resolution-based, not pixel-based. Convert AFP units to WPF device-independent pixels using the page/text descriptor resolution, and preserve enough source metadata to explain a rendered or highlighted result.

### Prefer Focused, Testable Improvements

Use the existing services, definitions, and models before adding abstractions. Extract logic from `MainWindow.xaml.cs` when it creates a clear test boundary or reduces rendering/compare risk, not merely to move code.

## Current Architecture

ADA is a local-first WPF desktop application. The main window currently orchestrates many user workflows, while focused services own reusable parsing, validation, settings, extraction, and geometry behavior.

```text
AFP / MO:DCA file
	|
	v
Structured-field scanner and hierarchy
	|
	+--> MappingService + definitions --> Explore / hex / triplets
	+--> Render pipeline ---------------> page canvas / placeholders
	+--> Semantic compare --------------> diff rows / highlights
	+--> Health check ------------------> summary / issue details
	+--> PTX extractor -----------------> searchable text / CSV
	+--> Resource discovery ------------> previews / exports
	|
	v
WPF UI, persisted settings, optional AI assistance
```

Important implementation surfaces:

- `ADA/MainWindow.xaml.cs`: current UI orchestration, parsing integration, rendering, compare synchronization, and workflow state.
- `ADA/Services/MappingService.cs`: schema-driven structured-field and triplet decoding.
- `ADA/Services/AfpHealthCheckService.cs`: structural and semantic validation.
- `ADA/Services/PtxTextExtractorService.cs`: PTX/TRN extraction and font context.
- `ADA/Services/BatchScannerService.cs`: file-level counts and scan metrics.
- `ADA/Services/SettingsService.cs` and `ADA/Models/AppSettings.cs`: persisted configuration.
- `ADA/Services/AfpRenderGeometry.cs`: AFP coordinate conversion, signed 24-bit offsets, and FS10 raster geometry decisions.
- `ADA/Services/GocaOrderParser.cs`: GOCA order boundary parsing and truncated-order handling.
- `definitions/`: structured-field, triplet, layout, and PTOCA definitions copied into builds.
- `ADA.Tests/`: focused regression tests for services, navigation, parsing helpers, and rendering geometry.

## Functional Requirements

The following requirements describe the working product contract. Status reflects the current repository, not a future promise.

| ID | Requirement | Status | Evidence / next check |
| --- | --- | --- | --- |
| FR-001 | Open AFP-compatible `.afp`, `.out`, and `.prn` files and build a navigable structured-field hierarchy; automatically populate the Explore, TLE Dashboard, Text Content, and Resources tabs on open. | Complete | `MainWindow.xaml.cs`; `MappingService.cs`; post-open tab population verified in file-open path. |
| FR-002 | Decode known structured fields, triplets, and PTOCA control sequences from repository definitions while preserving byte offsets, payload visibility, and hex dump access per field. | Complete | `definitions/`; `MappingService.cs`; Explore workflow; field-decode and mapping tests in `ADA.Tests`. |
| FR-003 | Render text, graphics, images, overlays, page segments, and object-container resources using descriptor-based AFP-unit to WPF-DIP coordinate conversion and accumulated include-page-overlay offsets. | In progress | PTX, GOCA, and IOCA/BOC render paths active; expand fixture-based visual regression coverage and image-encoding edge cases. |
| FR-004 | Parse GOCA variable-length orders without losing stream alignment on observed page streams, including truncated-input boundary safety and current-position tracking. | In progress | `GocaOrderParser.cs`; unit tests exist; broaden command coverage and integrate all render paths. |
| FR-005 | Compare baseline and candidate AFP files semantically using structure-aware field alignment, configurable bypass lists, and coordinate tolerances instead of raw binary diff. | Complete | Compare workflow in `MainWindow.xaml.cs`; `DiffResultNode` model; bypass and tolerance settings persisted in `AppSettings`. |
| FR-006 | Synchronize selected semantic diff rows to the corresponding baseline page and show precise PTX run-level or fallback visual highlights on the rendered canvas. | In progress | PTX run highlights active with hover-tooltip detail; continue validating non-PTX and multi-element bounds. |
| FR-007 | Discover, preview, and export embedded resources including images, PDFs, overlays, page segments, and coded-font relationships from the open datastream. | In progress | Embedded-signature and include-resource fallbacks active; expand format coverage and dependency-tracking (orphan/duplicate). |
| FR-008 | Run structural and semantic health checks reporting issue severity, category, message, detail, and byte offset without hiding opaque-payload limitations; expose issue drill-down in a detail window. | Complete | `AfpHealthCheckService.cs`; detail window opened via the "View Full Issue List" button on the Diagnostics tab; add corpus-based edge cases. |
| FR-009 | Extract searchable PTX text fragments with document number, page number, PTX offset, and font metadata; support filtered views, copy to clipboard, CSV export to the Downloads folder, and double-click navigation back to the source page. | Complete | `PtxTextExtractorService.cs`; Text Content tab; CSV export and source navigation verified. |
| FR-010 | Keep all core workflows — parsing, rendering, comparison, health check, and extraction — fully operational without AI credentials or a network call; surface AI availability state clearly when credentials are absent. | Complete | API-key-gated AI entry points with deterministic fallbacks verified in `App.xaml.cs` and `MainWindow.xaml.cs`. |
| FR-011 | Ship a repeatable Windows build and publish path that produces a self-contained single-file x64 executable with definitions, user manual, and technical specification included. | In progress | `ADA.csproj` publish targets and PowerShell documentation-generation scripts; verify complete artifacts in clean publish output. |
| FR-012 | Present a File Summary dialog immediately after a file opens showing file name, file size, document count, page count, average pages per document, detected resource group counts, and a persisted tip of the day. | Complete | `FileSummaryWindow.xaml.cs`; invoked in `MainWindow.xaml.cs` post-parse; `TipOfDayService` tracks shown tips. |
| FR-013 | Provide a TLE Dashboard that aggregates Tag Logical Elements across the open file with search and filter, configurable required and optional validation categories, per-TLE validation status, and CSV export to the Windows Downloads folder. | Complete | TLE Dashboard tab; `TleSettingsWindow.xaml.cs`; CSV export in `MainWindow.xaml.cs`; validation lists driven by `AppSettings`. |
| FR-014 | Support optional AI-assisted features including natural-language AI Find for field discovery, Explain Field and Explain Group Context actions in the Explore tab, and a floating ADA Assistant chat widget with optional speech dictation; all features gated by Azure/OpenAI API-key availability with no impact on core behavior when absent. | Complete | AI Find, Explain Field/Group, and chat widget in `MainWindow.xaml.cs`; `System.Speech` integration; API-key presence checked at entry point (`AZURE_OPENAI_API_KEY`, `ADA_AI_API_KEY`, or `ai_api_key.txt` sources). |
| FR-015 | Provide Light Mode and Dark Mode theme selection that applies immediately to the running application without requiring a restart and persists the selection across sessions. | Complete | Theme resources in `Themes/`; applied in `App.xaml.cs` and toggled from Settings menu; `AppSettings.Theme` persisted. |
| FR-016 | Expose an Application Configuration window that manages default rendering DPI, AFP-to-system font mappings, default code page, semantic diff bypass list and coordinate tolerances, TLE validation lists, and deployment source and install paths. | Complete | `SettingsWindow.xaml.cs`; `CompareDiffConfigWindow.xaml.cs`; `AppSettings.cs`; `SettingsService.cs` persistence. |
| FR-017 | Provide a built-in Help Topics viewer accessible from the main window toolbar, presenting structured AFP and ADA guidance without requiring external browser access or documentation files. | Complete | Help icon entry point; `TipWindow.xaml.cs`; `definitions/help_topics.json` content. |
| FR-018 | Record launch audit entries with user identity and timestamp to a local CSV log and expose configurable per-feature diagnostic log flags for AFP open, IPS segment, IOB target, IOCA decode, JPEG fallback, image render failure, and placeholder events from Application Configuration. | Complete | `LaunchAuditService.cs`; `AppSettings` log flags; `SettingsWindow.xaml.cs` checkboxes; `LogAppDebug` call sites in `MainWindow.xaml.cs`. |
| FR-019 | Support centrally managed UNC distribution with an install-progress UI, local copy, and relaunch workflow so operations teams can deliver ADA updates without requiring individual user-initiated installs. | Complete | `InstallProgressWindow.xaml.cs`; UNC detection and copy logic in `App.xaml.cs`; `AppSettings.SourceUncPath` and `InstallDirectory`; install flow explicitly carries `ai_api_key.txt` from source share to local install root when present. |
| FR-020 | Allow the user to enable or disable the AFP File Summary pop-up from Application Configuration. The setting persists across sessions and defaults to enabled. When disabled, the pop-up is suppressed on file open while all other file-open behaviors remain unchanged. | Complete | Add `ShowFileSummaryOnOpen` to `AppSettings`; gate `FileSummaryWindow` display in `MainWindow.xaml.cs`; expose toggle in `SettingsWindow.xaml.cs`. |
| FR-021 | Enhance the "Compare / Diff" tab to include the optional ability to process the selected AFP files through a 3rd party vendor diff tool. There should be new app configuration that specifies the name of the diff software, the location of the compare project files and where the compare report should reside.  We currently use the PowerShell script C:\Users\Darin.Hochwender\_projects\AFP-Datastream-Assistant-ADA-V2.0\artifacts\AFPCompare.ps1 to facilitate a repeatable diff compare. What you will need to do before even thinking about launching this diff is 1) validate that the files the user has selected match the patern(s) of 1st three chars must be DEV or TS1, followed by a _ followed by a 3 char identifer...the remainder of the name isn't important. Using these names, you will copy the files to the new location identified in app settings with the 3 char identifier appended. Ex. if the identifer is IDS, the path might look like this: \\fsoma01dev\epub\_OpenText\_STREAMDiff\Compares\IDS\StandardRegression. You should copy both the TS1 and DEV files to this folder keeping the first portion of their name and appending _Print.afp. Ex, if the file is named TS1_BLS_TestFile001_Print.afp, it would be copied as TS1_BLS_Print.afp. If both selected AFP files are already opened from that destination folder, bypass the copy/rename step and proceed directly into the vendor compare project detection and launch logic. There should be a new button on the "Compare / Diff" tab, use the name of the vendor software specified in the app config. Only show the button once you've ensured that the files meet our needs. Please review the PowerShell script, it should give you most, if not all of what you need. | Planned |  |
| FR-022 | Replace the file-open inline code-page prompt with a canvas-toolbar code-page segment. The segment must show: (1) a read-only **Current Code Page** textbox; (2) a checkbox labeled **Use CPGID=nnnn from the current resource group** where `nnnn` is the detected decimal CPGID value; and (3) a dropdown of alternate code pages. The checkbox is enabled only when the current file has a Resource Group triplet `0x01` with a valid resolvable `CPGID`; otherwise it remains disabled/unselectable. When the inline checkbox is checked, disable the alternate-code-page dropdown. Whichever code page is active must appear in the Current Code Page box. Changing the active code page must refresh all code-page-sensitive surfaces (including structured-field Explore decode, canvas render text, TLE dashboard text, and PTX Text Content extraction) either live or by deterministic file reload. | Complete | Implemented in `MainWindow.xaml` + `MainWindow.xaml.cs` as in-toolbar controls with dynamic CPGID availability, inline-vs-alternate selection gating, and code-page-driven refresh across Explore, render canvas, TLE dashboard, resources, and PTX extraction paths. |
| FR-023 | Extend the token-gated AI assistant with an AI-powered **Explain this Error** Diagnostic Copilot that consumes Semantic Diff and Health Check outputs, translating reason codes and offset mismatch context into plain-language diagnosis and troubleshooting steps while preserving deterministic parser/validator authority. | In progress | Added one-click `Explain this Error` entry points in Compare / Diff and Health Check UI (`MainWindow.xaml`) and started integrated evidence-to-explanation flow in `MainWindow.xaml.cs`; next increment is focused regression coverage for reason-code mappings and health-issue selection heuristics. |
| FR-024 | On file open, run an autonomous background triage routine that executes deterministic health scanning, TLE anomaly extraction, and resource dependency anomaly analysis without requiring user tab navigation. | Complete | Implemented in `MainWindow.xaml.cs` using `StartAutonomousTriageAsync(...)`, `BatchScannerService.ScanFile(...)`, and existing TLE/resource snapshots; the Diagnostics tab (formerly separate Health Check and Autonomous Triage tabs, merged to remove duplicate/confusing UI) receives results proactively. |
| FR-025 | Support deterministic multi-step diagnostic hypothesis loops that evaluate likely root causes (font mapping, PTX structure/offset integrity, TLE policy violations, resource dependency drift) against structured evidence and report supported/not-supported outcomes. | Complete | Implemented in `ADA/Services/AutonomousTriageService.cs` with typed outputs in `ADA/Models/AutonomousDiagnosticsModels.cs`; covered by `ADA.Tests/AutonomousTriageServiceTests.cs`. |
| FR-026 | Map discovered anomalies to AFP/MO:DCA/FOCA or ADA constitutional requirement references so remediation guidance cites potential specification violations directly. | Complete | Implemented in `ADA/Services/SpecificationViolationMapper.cs` and surfaced through autonomous triage summaries and Diagnostic Copilot deterministic evidence payloads. |
| FR-027 | Provide a dedicated Diagnostics panel (merging deterministic health-check results with autonomous triage) that surfaces an at-a-glance severity verdict, run metadata, hypothesis outcomes, spec-mapping references, TLE anomalies, and resource dependency anomalies with an explicit re-run control. | Complete | Implemented in `ADA/MainWindow.xaml` (`DiagnosticsTab`) and `ADA/MainWindow.xaml.cs`; panel supports manual re-run (`RunAutonomousTriageBtn`), spec-reference navigation via double-click, and full deterministic issue drill-down (`TriageViewIssuesBtn`). |
| FR-028 | Persist autonomous triage executions to a queryable CSV audit stream including correlation ID, file path, health metrics, anomaly counts, hypothesis counts, spec-guidance counts, duration, and outcome/error fields. | Complete | Implemented in `ADA/Services/LaunchAuditService.cs` (`RecordTriageRun`) and exercised by `ADA.Tests/LaunchAuditServiceTests.cs`. |
| FR-029 | Orchestrate autonomous triage as an explicit multi-step agent run with run ID/correlation metadata, deterministic step statuses, and per-step timing so each execution can be replayed and audited at step granularity. | Complete | Implemented in `ADA/Services/AgentOrchestrationService.cs` and integrated into `ADA/MainWindow.xaml.cs` autonomous run path; covered by `ADA.Tests/AgentOrchestrationServiceTests.cs`. |
| FR-030 | Persist a phase-3 trace ledger for orchestrated runs and steps to queryable CSV streams and include deterministic verification of an AI-proposed hypothesis against authoritative triage evidence before reporting support status. | Complete | Implemented in `ADA/Services/LaunchAuditService.cs` (`RecordAgentRun`, `RecordAgentStep`) and `ADA/Services/AgentOrchestrationService.cs` (`VerifyAiHypothesisDeterministically`); covered by `ADA.Tests/LaunchAuditServiceTests.cs` and `ADA.Tests/AgentOrchestrationServiceTests.cs`. |
| FR-031 | Enhanced Vendor Compare Integration & Report Viewer: after a batch vendor compare completes, embed an interactive report viewer tab inside ADA showing run metrics/summary, vendor tool console output, and the generated side-by-side comparison PDF without leaving the desktop workspace. Only appears once a batch compare has been run. | Complete | Implemented via `VendorDiffService.RunBatchCompareAsync` (`ADA/Services/VendorDiffService.cs`), `VendorCompareRunResult` (`ADA/Models/VendorCompareModels.cs`), and the `VendorCompareReportTab` in `ADA/MainWindow.xaml`/`ADA/MainWindow.xaml.cs`. |

## MVP and Release Gate

The MVP is a reliable investigation loop, not a complete AFP authoring suite:

- Open one AFP file.
- Browse and decode its structure.
- Render a representative page.
- Compare a baseline with a candidate.
- Navigate from a difference to source and visual context.
- Run a health scan and export useful evidence.

Before calling a release candidate ready, verify:

- The solution builds from a clean checkout with the documented command.
- Unit tests pass, including rendering/parser regressions.
- A known AFP fixture opens, renders, compares, and navigates without unhandled exceptions.
- Unsupported payloads are labeled rather than silently omitted.
- Published output contains required definitions and documentation assets.
- No test data, tokens, generated binaries, or sensitive customer content is accidentally committed.

## Current Focus

The active `epub-featuresv2` work is centered on rendering and evidence quality:

1. Stabilize GOCA order parsing and page rendering when uncommon variable-length commands appear.
	GOCA coordinates use an upward-positive Y axis, so the renderer converts Y with an inverted sign when mapping to WPF canvas coordinates; Page 5's `GAD` streams provide the regression evidence.
	Page 6 `GAD` streams encode CMYK process colors in `0xB2` orders and use closed Begin/End Area polygons as fill-only cells; decode the CMYK components rather than inferring a color from the trailing byte, and do not add an outline unless the stream explicitly provides one.
2. Improve IOCA/FS10 and embedded-image decoding for underfilled or wrapped payloads. The verified `artifacts/DEV_IDS_Print.afp` fixture contains a BIM at `0x00532E4E` under page segment `0x00532E3D`; its image data starts with an FE92 field and continues through FE9C band-data fields. The extractor now honors FE9C's two-byte data length instead of treating the first length byte as a wrapper size. The same fixture declares an image encoding value of `0x83`, so compressed/encoded raster decoding remains the next focused increment.
3. Preserve correct AFP-to-WPF positioning for text, graphics, images, and included resources.
4. Strengthen compare highlights so every result has useful page/source context.
5. Convert exploratory binary probes into small, repeatable regression fixtures and tests.
6. Keep the user manual, technical specification, and this contract aligned with shipped behavior.
7. Harden mixed-encoding behavior: keep inline PTX decode overrides scoped to text rendering/extraction, while preserving default-code-page decoding for structured-field exploration.
8. Complete and harden Diagnostic Copilot anomaly explanations that blend semantic-diff reason codes with health-check issue evidence and deterministic fallback guidance.

## Known Risks and Limitations

- `MainWindow.xaml.cs` remains a high-coupling orchestration surface; changes there need focused validation.
- Large datastreams can affect UI responsiveness because core work is still in-process and partly UI-thread-bound.
- Rendering fidelity depends on available font mappings, descriptor resolutions, and the subset of AFP payloads currently decoded.
- Some object-container and OCA payloads are only partially decoded or require signature-based fallback logic.
- AI interpretations can be incomplete or wrong; source bytes and deterministic diagnostics remain authoritative.
- Exported resources, logs, screenshots, and AFP fixtures may contain sensitive customer data and require controlled handling.

## Collaboration Contract

When continuing work from this constitution:

1. Start from the nearest concrete code path, failing behavior, test, or fixture.
2. State one local hypothesis and one cheap check that could disprove it before editing.
3. Make the smallest change that tests the hypothesis.
4. Run focused validation immediately after the edit, then broaden only when needed.
5. Update this file when a requirement changes status, a limitation is resolved, or a new durable decision is made.
6. Keep exploratory artifacts separate from production definitions and do not commit customer data or credentials.

When requirements are ambiguous, clarify the user outcome and evidence needed before expanding the architecture. When a proposed feature does not improve the MVP investigation loop, record it as deferred rather than allowing it to become accidental scope.

## Validation

From the repository root on Windows:

```bat
dotnet build ADA.sln
dotnet test ADA.Tests\ADA.Tests.csproj --no-build
```

When `dotnet` is not on `PATH`, use:

```bat
"C:\Program Files\dotnet\dotnet.exe" build ADA.sln
```

For documentation or generated-artifact changes, also inspect `git diff --check` and verify that linked files exist. Publishing invokes the PowerShell documentation-generation targets in `ADA/ADA.csproj`; run that path only when generated manuals/spec artifacts are intentionally part of the change.

## References and Source of Truth (only available if I transition the source repo)

- [README](../README.md): user-facing feature and setup overview.
- [ADA Technical Specification](ADA_Technical_Spec.md): implementation-oriented architecture and workflows.
- [ADA User Manual](ADA_User_Manual.md): end-user procedures and UI behavior.
- [Definitions](../definitions/): schema and control-sequence knowledge used by the parser.
- [Automated tests](../ADA.Tests/): executable regression coverage.
- [AFP Consortium - MO:DCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/modca-reference-10.pdf): Mixed Object Document Content Architecture Reference
- [AFP Consortium - BCOCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/bcoca-reference-11.pdf): Bar Code Object Content Architecture Reference
- [AFP Consortium - FOCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/foca-reference-06.pdf): Font Object Content Architecture Reference
- [AFP Consortium - IOCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/ioca-reference-09.pdf): Image Object Content Architecture Reference
- [AFP Consortium - GOCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/afp-goca-reference-03.pdf): Graphics Object Content Architecture Reference
- [AFP Consortium - PTOCA Reference](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/ptoca-reference-04.pdf): Presentation Text Object Content Architecture Reference
- [AFP Consortium - Presentation Object Subsets for AFP](https://www.afpconsortium.org/uploads/1/1/8/4/118458708/presentation-object-subsets-for-afp-03.pdf)
- Build and test notes: operational build/test observations are maintained in repository memory when they are useful to future collaborators rather than product-level documentation.

This constitution is the project-level blueprint. Code and tests are the authority for actual behavior; the technical specification and user manual should be refreshed when this document records a material change.
