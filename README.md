# ADA - AFP Datastream Assistant

**ADA (AFP Datastream Assistant)** is a Windows desktop application built with WPF and .NET 8.0 for analyzing, validating, comparing, and previewing IBM Advanced Function Presentation (AFP) and MO:DCA datastreams. It gives print engineers and CCM teams structural inspection, health diagnostics, semantic comparison, resource extraction, and an optional AI assistant, all working from the raw datastream down to hexadecimal offsets.

ADA is organized into four workspaces across the top of the window: **Analyze**, **Inspect**, **Records**, and **Compare**.

## 🚀 Key Features

### 📄 File Summary
- Opening a file shows file name, size, document count, page count, and average pages per document.
- Lists resource groups (for example Code Page Objects and Font Character Sets).
- The first structured field is selected automatically, so the Inspect workspace is populated on open.

### 🩺 Analyze: Diagnostics
- **Scan the file:** Click **Run Autonomous Triage** to run the MO:DCA health checks, the custom validation rules, and the possible-cause tests. Click **Re-run Scan** after making changes.
- **Guided checklist:** The Diagnostics panel walks through four steps: scan the file, review what was found, check the possible causes, and share the results.
- **Severity summary:** The "Review what was found" box shows Error, Warning, and Info counts and an overall status badge.
- **Possible causes:** ADA tests candidate causes against the findings. Confirmed causes are listed first, each with a suggested fix. Causes can be marked as reviewed.
- **Full findings:** **View Full Scan Findings** opens the Health Issues grid with filtering. Each row shows Severity, Category, Message, Detail, and byte offset.
- **Report:** Generate a PDF health report from the Diagnostics panel.

### 🧩 Custom Validation Rules
- Open from the gear icon → **Custom Validation Rules...**
- Build rules without code. Nine condition types are available: field presence, field absence, value equals, value greater/less than, pattern match (regex), count range, duplicate detection, and custom.
- Each rule has a severity (Info, Warning, or Error), a target structured field, success and failure messages, and a category.
- Three starter templates are included: No Orphan Objects, No Empty Pages, and No Duplicate Resource Names.
- **Test on current** runs a rule against the open file before you save it.
- Rules are saved in `appsettings.json` under `CustomValidationRules`. Their findings are included in the Diagnostics counts and checklist.

### 🔬 MO:DCA Health Checks
- **Structural validation:** Begin/End pairing and nesting, page-context rules, minimum payload lengths, and triplet boundary checks.
- **Font cross-references:** PTX fonts selected by Set Coded Font Local are matched against MCF and MCF-1 mappings. Unmapped font IDs are reported with the exact control-sequence bytes.
- **Resource references:** Named resources that are referenced but never defined are reported.
- **Page and image geometry:** PGD checks cover unit base codes, zero units per unit base, and zero page extent. IDD checks cover unit base codes, zero resolution, and zero image size.
- **Raw-binary transparency:** Opaque payloads such as OCD and GAD are reported as Info / "Not Validated", so you can see exactly what was not checked.

### 🔍 Search (Inspect workspace)
- A persistent search bar sits at the top of the Explore panel and is available at all times.
- Filter results by page and severity, and toggle redaction and offset output.
- Results appear in a collapsible **Search Results** panel. Export them from the same bar.
- The search bar is available from the Explore tab and needs no separate tab.

### 🗂️ Inspect: Explore & Hexdump
- Browse the hierarchy of the datastream (Document → Page Group → Page → Object) in the structure tree.
- View hexdumps with ASCII/EBCDIC translations for any record or payload.
- Field details (offset, length, repeating groups) come from `definitions/structured_fields.json`.
- Step through structured fields with the **<** and **>** buttons. The tree selection follows automatically.

### 💬 AI Assistant
- **Explain fields and groups:** Click **Explain Field with AI** or **Explain Group Context** for a plain-language summary of a structure such as an Active Environment Group or a Map Coded Font.
- **AI Find:** Locate triplets, PTX sequences, or fields with a natural-language query.
- **Chat widget:** A floating chat panel (bottom-right) answers questions about MO:DCA structures, PTOCA controls, and IOCA parameters.
- **Ask ADA about this field:** Pin the selected field to the chat. Follow-up questions stay scoped to that field until you click **Clear field** or load another file. Each answer has a **View source** link that reselects the field in the tree.
- Requests include only your question and the field's name, acronym, offset, length, and local schema definition. Raw bytes, parsed values, and file paths are not sent. Still, use AI features only with non-sensitive AFP files.
- **Voice dictation:** The microphone button beside the chat input dictates prompts using Windows Speech Recognition.
- AI features are optional. Without a key, ADA still provides its deterministic summaries and diagnostics.

### 🖼️ Rendering & Document Display
- **Layout preview:** Parses PTX coordinates, dimensions, inline rules, and STC variables to approximate the printed page on a WPF canvas.
- **Font mapping:** AFP coded fonts (FOCA) are mapped to system fonts with the `FontMappings` list in `appsettings.json`. Unmapped fonts fall back to `DefaultFont`.
- **MCF and MCF-1:** Both Map Coded Font structured fields are supported. Font and code page names in MCF-1 are read as EBCDIC.
- **EBCDIC resource detection:** Resource names in BRS structures are decoded as EBCDIC (IBM037).
- **IOCA and overlays:** IOCA raster images are rendered at their positions, and Include Page Overlay (IPO) references are composited onto the page.
- **Navigation and zoom:** Previous/Next page controls with a page counter, and zoom from 25% to 400%.
- **Placeholders:** Show Placeholders highlights object containers, page segments, and barcodes. Click a placeholder to jump to its definition in Inspect.

### 💎 Inspect: Resources & Embedded Containers
- Tracks object containers (BOC/EOC), overlays, and IPO references. Maps embedded IOCA, TIFF, JPEG, GIF, and encapsulated PDF resources.
- Shows Definitions and References for each resource and a resource usage map.
- Native preview for images and PDFs, with multi-page navigation for PDFs.
- Export any embedded object to disk with the correct file extension.

### 🏷️ Records: TLE Dashboard & PTX Text
- **TLE dashboard:** Aggregates Tag Logical Elements across documents and pages, with filtering and search.
- **TLE validation:** Click **Run Validation** to check required, required-but-blank, and optional TLEs. The lists are configurable with **Configure TLEs**.
- **TLE export:** Export all TLE data to CSV with one row per document group.
- **PTX text extractor:** Extracts every PTOCA TRN text fragment with document, page, PTX offset, font local ID, and character set name.
- Filter by document or page, highlight search matches, double-click a row to jump to its page, and copy or export the results to UTF-8 CSV.

### 🔀 Compare: Semantic Diff & Vendor Report
- Compare a baseline AFP file against a modified file.
- **Semantic diff:** Identifies added records, missing updates, and payload-level drift. Byte noise is filtered with bypass lists and coordinate tolerances in pels.
- **Navigation:** The first difference is selected automatically. Prev/Next moves between differences on each page.
- **Highlighting:** PTX differences are highlighted run by run on the canvas, with hover detail showing baseline and comparison offsets.
- **Zoom:** 25% to 400%, with Ctrl+mouse wheel support.
- **Vendor compare:** Runs a batch compare from a compare project and produces a report that can be opened as a PDF.
- Bypass lists and tolerances are configured with **Configure** in the Compare workspace.

### ⚙️ Settings & Help
- **Gear icon:** Application Configuration (DPI, font mappings, diff bypass list, tolerances), Custom Validation Rules, Setup AI, and Themes.
- **Question mark icon:** Opens the built-in help panel.
- **Themes:** Light and Dark modes, both in the BCBS brand palette.

## ⚙️ Getting Started

### Prerequisites
1. **.NET 8.0 SDK** with the Windows Desktop workload (WPF).
2. **An AI API key (optional):** ADA's default AI endpoint is Google Gemini's OpenAI-compatible API. Any OpenAI-compatible endpoint can be configured with **Setup AI...** in the gear menu.

### Configuring the AI Key
ADA looks for the key in this order:
1. Environment variable `AZURE_OPENAI_API_KEY` or `ADA_AI_API_KEY`.
2. A plaintext file named `ai_api_key.txt` in the application directory.
3. A plaintext file named `.afp_ai_api_key` in your user profile directory (for example `C:\Users\username\`).

The key is sent as a Bearer token in the `Authorization` header.

### Building & Running
```bat
dotnet build ADA.sln
dotnet run --project ADA
```

### Running Tests
```bat
dotnet test ADA.Tests
```
The `ADA.Tests` project uses xUnit and covers the health checks, font mapping, custom validation, search, TLE handling, settings, and semantic diff.

## 📁 Project Layout
- `ADA/` — WPF application: `MainWindow.xaml` (main UI), `Services/` (parsing, health checks, validation, triage, AI, diff), `Models/`.
- `ADA.Tests/` — xUnit test suite.
- `definitions/structured_fields.json` — Structured field layouts used for field details and validation. Copied to the output folder at build time.
- `docs/` — Technical specification and the user manual (`ADA_User_Manual.md`).

## ⚠️ Known Limitations
- **Embedded fonts:** Rendering uses font mapping. Embedded fonts in the datastream are not yet used for rendering. Type 1 (PFB) outline fonts are not supported for embedded rendering.
- **Validation depth:** Page and image descriptors are checked, but image placement against page extents, PTOCA positions, presentation state, and code page applicability are not yet validated.
- **Voice dictation:** Depends on the Windows Speech Recognition setup on your machine.
