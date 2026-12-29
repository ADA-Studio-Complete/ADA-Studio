# ADA | AFP Datastream Assistant

**Making AFP a little less mysterious, one structured field at a time.** Oh, my repo is only called ADA-Studio because some other jerk had the name I wanted LOL

ADA (AFP Datastream Assistant) is a Windows desktop application built with **WPF and .NET 10** for analyzing, validating, comparing, and previewing IBM Advanced Function Presentation (AFP) and MO:DCA datastreams. Designed for print engineers, developers, and customer communications management (CCM) teams, ADA brings structural inspection, diagnostics, semantic comparison, resource extraction, and optional AI assistance together in one place, right down to hexadecimal offsets.

> **Free to use.** ADA is available at no cost to anyone who finds her useful. Free use does not, by itself, grant permission to redistribute, modify, sell, or acquire the source code. See [Use and stewardship](#use-and-stewardship) below.

## A personal note from ADA's creator

First things first: **ADA is free to use.**

Whether you're an AFP veteran, a developer trying to understand a stubborn datastream, or the unfortunate soul who inherited an AFP problem because everyone else stepped backward, you're welcome to give her a try. That's why she's here.

### How we got here

I've spent roughly **34 years in the print and mail industry**. AFP is an incredibly powerful architecture, with an equally impressive talent for making perfectly intelligent people question their career choices.

ADA began as a way to make my own work easier. Somewhere along the way, she grew into something far more capable than I expected. I've enjoyed every minute of building her. Well, perhaps not *every* minute. Some debugging sessions deserve to remain classified.

She's not perfect. She has rough edges, quirks, and a healthy to-do list. But she has a solid foundation, does some genuinely useful things, and I'm proud of what she's become.

### What comes next?

I expect to spend only another couple of years in the workforce. Eventually I'll trade development cycles and deadlines for chasing grandkids and trying not to break a hip.

**When that day comes, I'd love to know ADA's story isn't ending simply because my professional career is.**

I'd like to see her continue to grow in the hands of someone, or some organization, who shares my enthusiasm and sees not only what ADA is today, but what she could become.

### The elephant in the room

I never set out to monetize ADA. There was no business plan, software empire, or private island in the forecast. I built her because I needed her, thought others might benefit, and frankly love this stuff.

But ADA has become more than a personal utility. I believe there's real value in the application and in the countless hours and industry experience behind it. While I'm not looking to get rich, simply handing over the source repository and intellectual property wouldn't feel fair to either of us.

And yes, **AI has accelerated development enormously**. It's also sent me back to redo work I thought was finished. AI is a remarkable assistant, but it isn't a substitute for battle-tested industry knowledge. Those peculiar little corners of AFP still require someone who knows where the bodies are buried, figuratively speaking, of course. Whoever takes ADA forward will need to contribute real expertise and sweat equity.

When the time comes, I'd be open to a **reasonable conversation about ADA's future stewardship and a potential transfer of the software and its intellectual property**. Nothing extravagant. Just an arrangement that recognizes the work already invested and gives her room to grow.

**That possibility does not change my commitment to making ADA free for people to use today.**

### The opportunity

After more than three decades with AFP and production printing, I believe ADA could become something special in the right hands. Her capabilities are substantial, and while meaningful work remains, the foundation is there. My back can attest to how much lifting has already been done.

If you're interested in using ADA, please do. If you're interested in helping shape her future, let's talk. No elaborate proposal or commitment required.

- **ADA inquiries:** [inquire.about.ada.studio@gmail.com](mailto:inquire.about.ada.studio@gmail.com)
- **Or my trusty personal address:** [darinhoch@gmail.com](mailto:darinhoch@gmail.com)

Maybe you'll be the one to take the baton and help ADA write her next chapter. I can't think of a better ending to mine in this industry.

Thanks for stopping by. I hope ADA makes your AFP days a little easier.

---

## At a glance

ADA has four primary workspaces: **Analyze**, **Inspect**, **Records**, and **Compare**.

| Workspace | What you'll find |
| --- | --- |
| **Analyze** | Autonomous triage, MO:DCA health checks, custom rules, findings, and PDF reports |
| **Inspect** | Structure tree, field details, hexdumps, search, resources, and page previews |
| **Records** | TLE dashboard, validation, and extracted PTX text |
| **Compare** | Semantic differences, visual highlighting, and vendor comparison reports |

AI assistance is optional; the core deterministic analysis and diagnostics work without an AI key.

## Key features

### File summary

- Shows file name, size, document count, page count, and average pages per document. Here is an example of one of the rough edges. As it stands, ADA expects pages to be organized within a named group. This is the foundation for it's document counts. This isn't a show stopper, just an example of something that needs some polish. 
- Lists resource groups, including Code Page Objects and Font Character Sets.
- Automatically selects the first structured field to populate Inspect.

### Analyze: diagnostics

- **Run Autonomous Triage:** Executes MO:DCA health checks, custom validation rules, and possible-cause tests. Use **Re-run Scan** after changes.
- **Guided checklist:** Scan, review findings, investigate possible causes, and share results.
- **Severity summary:** Error, Warning, and Info counts with an overall status badge.
- **Possible causes:** Tests candidate explanations, prioritizes confirmed causes, suggests fixes, and lets you mark them reviewed.
- **Full findings:** **View Full Scan Findings** opens a filterable Health Issues grid with severity, category, message, detail, and byte offset.
- **Reporting:** Generate a PDF health report.

### Custom validation rules

Open **Gear → Custom Validation Rules...** to build rules without writing code.

- Nine condition types: field presence, field absence, value equals, value greater than, value less than, regex pattern match, count range, duplicate detection, and custom.
- Configure severity (Info, Warning, Error), target structured field, category, and success/failure messages.
- Starter templates: **No Orphan Objects**, **No Empty Pages**, and **No Duplicate Resource Names**.
- **Test on current** checks a rule against the open file before saving.
- Rules are stored in `appsettings.json` under `CustomValidationRules` and contribute to Diagnostics findings.

### MO:DCA health checks

- **Structure:** Begin/End pairing and nesting, page-context rules, minimum payload lengths, and triplet boundaries.
- **Fonts:** Matches PTX Set Coded Font Local selections to MCF/ and sort with MCF-1 (LOL) mappings; reports unmapped IDs with control-sequence bytes. Another rough edge, I hadn't considered MCF-1s but I came across a test file that by-golly used them!  
- **Resources:** Reports named references with no matching definition.
- **Geometry:** Checks PGD unit bases, units per base, and page extents; checks IDD unit bases, resolution, and image size.
- **Transparency:** Flags opaque OCD and GAD payloads as **Info / Not Validated**, rather than pretending they were checked.

### Inspect: search, structure, and hexdump

- Persistent search bar at the top of Explore; filter by page and severity, toggle redaction/offset output, and export results from the collapsible **Search Results** panel.
- Navigate **Document → Page Group → Page → Object** in the structure tree.
- View hexadecimal data alongside ASCII/EBCDIC translations.
- Inspect field offset, length, and repeating groups using `definitions/structured_fields.json`.
- Move between structured fields with **<** and **>**; the tree selection follows.

### Optional AI assistant

- **Explain Field with AI** and **Explain Group Context** summarize selected structures in plain language.
- **AI Find** accepts natural-language requests to locate triplets, PTX sequences, or structured fields.
- A floating chat panel answers questions about MO:DCA, PTOCA, and IOCA.
- **Ask ADA about this field** pins a selection for follow-up questions until **Clear field** or a new file; **View source** returns to the selected field.
- Voice dictation uses Windows Speech Recognition.
- The described request payload includes the question and field name, acronym, offset, length, and local schema definition, not raw bytes, parsed values, or file paths. **Use AI features only with non-sensitive AFP files**, and review the endpoint's data-handling policies before enabling them.
- No key? No problem. Deterministic summaries and diagnostics remain available.

### Rendering and document display

- Approximates printed pages on a WPF canvas using PTX coordinates, dimensions, inline rules, and STC variables. **A preview is not a certified production renderer.**
- Maps AFP coded fonts (FOCA) to system fonts using `FontMappings` in `appsettings.json`, falling back to `DefaultFont`.
- Supports MCF and MCF-1; reads MCF-1 font/code-page names as EBCDIC.
- Decodes BRS resource names using EBCDIC IBM037.
- Positions IOCA raster images and composites Include Page Overlay (IPO) references.
- Provides previous/next navigation and **25%–400%** zoom.
- **Show Placeholders** highlights containers, page segments, and barcodes; select one to jump to its definition in Inspect.

### Inspect: resources and embedded containers

- Tracks BOC/EOC containers, overlays, IPO references, and embedded IOCA, TIFF, JPEG, GIF, and PDF resources.
- Displays definitions, references, and resource usage maps.
- Previews images and PDFs, including multi-page PDFs.
- Exports embedded objects with appropriate file extensions.

### Records: TLE dashboard and PTX text

- Aggregates Tag Logical Elements (TLEs) across documents/pages, with filtering and search.
- **Run Validation** checks required, required-but-blank, and optional TLEs; configure lists with **Configure TLEs**.
- Exports TLEs to CSV, one row per document group.
- Extracts PTOCA TRN text fragments with document, page, PTX offset, font local ID, and character set name.
- Filter, search, jump to a page by double-clicking, copy results, or export UTF-8 CSV.

### Compare: semantic diff and vendor reports

- Compare baseline and modified AFP files.
- Detect added records, missing updates, and payload drift, while filtering selected byte noise using bypass lists and coordinate tolerances in pels.
- Automatically selects the first difference; navigate with Prev/Next.
- Highlights PTX differences by run, with hover details for baseline and comparison offsets.
- Zoom from **25%–400%**, including Ctrl+mouse wheel.
- Run batch vendor comparisons from a compare project and open the resulting report as a PDF.
- Configure bypass lists and tolerances with **Configure**.

### Settings and help

- **Gear:** Application Configuration (DPI, font mappings, diff bypass lists, tolerances), Custom Validation Rules, Setup AI, and Themes.
- **Question mark:** Built-in help.
- **Themes:** Light and Dark, using the BCBS brand palette.

---

## Getting started

### Requirements

- A supported Windows desktop environment.
- **For building from source:** .NET 10 SDK and Windows Desktop/WPF tooling.
- **For the packaged executable:** Use the runtime/dependencies included with or specified by the distributed package; the SDK is not necessarily required to run it.
- **Optional:** An AI API key for AI-assisted features. The default configuration targets Google's Gemini OpenAI-compatible API; other OpenAI-compatible endpoints can be configured through **Gear → Setup AI...**.

### Install and run the packaged application

1. Download the ADA package ZIP and extract **all** its files to a folder. For a team, a shared source location will  simplify updates.
2. Open `appsettings.json` in a text editor.
3. Set `InstallDirectory` to the desired local installation directory for each user. I use C:\ProgramData\ADA but you do you.
4. Set `SourceUncPath` to the location containing the extracted distribution files. For a team deployment, use the shared source path accessible to users.
5. Double-click `ADA.exe` in the extracted folder. ADA copies the required files to `InstallDirectory` and launches from there.
6. ADA may prompt you to configure AI. You can decline and use the non-AI features. **Known quirk:** The prompt currently reappears on later launches if you decline.
7. For a subsequent release, replace the files in the configured source location. Users whose configuration points there receive the updated files when they launch ADA.

**Tip:** Pin the installed ADA executable to your taskbar. I do. But you do you.

**Deployment note:** Keep configuration values appropriate to your environment, and test the update workflow before rolling it out to a team.

### Configure an AI key (optional)

ADA checks these locations in order:

1. Environment variable `AZURE_OPENAI_API_KEY` or `ADA_AI_API_KEY`.
2. `ai_api_key.txt` in the application directory.
3. `.afp_ai_api_key` in your user profile (for example, `C:\Users\username\`).

The key is sent as a Bearer token in the `Authorization` header. **Do not commit API keys or local secret files to GitHub.** Prefer an environment variable where practical, and review the security implications of plaintext key files.

### First things to try

1. Open a non-sensitive AFP file and review the summary.
2. In **Analyze**, select **Run Autonomous Triage** and inspect any findings.
3. In **Inspect**, follow a structured field into the hexdump or preview.
4. Explore TLEs and PTX text in **Records**, or compare two files in **Compare**.
5. If you've configured AI, ask ADA about a selected field and follow **View source** back to the evidence.

---

## Known limitations and development roadmap

**ADA has strong bones, but she isn't finished.** AFP is complicated, and this README should be as honest about the gaps as it is enthusiastic about the capabilities.

The work falls broadly into two areas:

- **Parser/rendering:** IOCA, coordinates, presentation state, character sets, and visual fidelity.
- **Validation:** Code pages, overlays, resource scope, nesting, and specification-level constraints.

The priorities below are the creator's working assessment, **not a guarantee that all other cases are fully validated**. “Not implemented,” “minimal,” and “partial” describe the specific validation coverage discussed here, not necessarily every related feature in ADA.

### 1. Presentation state machine | Not implemented | Medium

- **Gap:** Incomplete enforcement of presentation-state rules for images, overlays, page segments, and other active elements.
- **To do:** Object nesting/state checks; Active Environment Group scope; text orientation/rotation state; current-point (CP) coordinate checks.
- **Reference:** MO:DCA §§2.1–2.3.
- **Why it matters:** Rendering fidelity and context-sensitive interpretation.

### 2. Code page and character set validation | Partial | Medium

- **Gap:** EBCDIC resource-name decoding exists, but broader character-set applicability checks are incomplete.
- **To do:** FCS entry ranges; code-page substitution; CPGID defaults; rotation/encoding interactions; bidirectional text.
- **Reference:** MO:DCA §4; FOCA §2.
- **Why it matters:** Text fidelity.

### 3. Measurement units and coordinates | Not implemented | High

- **Gap:** Comprehensive coordinate-system, conversion, and bounds validation is missing.
- **To do:** X/Y resolution checks across IDD/PGD; page size limits; overflow/underflow; cross-field unit bases; offset/dimension sanity checks.
- **Reference:** MO:DCA §3.
- **Why it matters:** Out-of-range geometry can produce invalid or misleading output.

### 4. IOCA image validation | Minimal | High

- **Gap:** Image structures are recognized, but payload-level checks are limited.
- **To do:** Image-cell consistency; compression; bits per pel; image boundaries; color-space consistency.
- **Reference:** MO:DCA §6; IOCA specification.
- **Why it matters:** Image defects may escape detection.

### 5. Graphics object validation | Not implemented | Medium

- **Gap:** GDD/GDI structures are recognized without full instruction validation.
- **To do:** Instruction sequences; drawing order; geometry bounds; color palettes; shading/halftoning modes.
- **Reference:** MO:DCA §7.
- **Why it matters:** Graphics-heavy output remains under-validated.

### 6. Barcode object validation | Not implemented | Low

- **Gap:** BBC/BBI structures are counted, not comprehensively checked.
- **To do:** Symbology types; content compatibility; module dimensions; quiet zones.
- **Reference:** MO:DCA §5.
- **Why it matters:** Barcode-specific problems may be missed.

### 7. Data object validation | Not implemented | Low

- **Gap:** OBD/OBI payloads are recognized but not deeply inspected.
- **To do:** OLE/ActiveX object types; embedded references; stream integrity.
- **Reference:** MO:DCA §8.
- **Why it matters:** Less-common embedded-object errors may go unnoticed.

### 8. Overlay and form map rules | Partial | Medium

- **Gap:** Basic nesting checks exist, but composition rules need work.
- **To do:** Active overlay references; form-map ordering; repeating-group limits; duplicate MCF local identifiers.
- **Reference:** MO:DCA §2.5.
- **Why it matters:** Some invalid compositions may pass.

### 9. Presentation text details | Minimal | Medium

- **Gap:** PTX control parsing does not cover all positioning and font behavior.
- **To do:** Absolute/relative positioning; shaping/ligatures; font metrics; intercharacter spacing; relative coordinate bounds.
- **Reference:** MO:DCA §4.2.
- **Why it matters:** Visual text fidelity.

### 10. Resource scoping and availability | Partial | Medium

- **Gap:** Orphan detection exists; full scope rules are incomplete.
- **To do:** Page/document/library scope; forward references; missing-font defaults; segment scope violations.
- **Reference:** MO:DCA §2.4.
- **Why it matters:** Resource resolution and predictable rendering.

### 11. TLE-specific rules | Basic implementation | Low

- **Gap:** Required/optional TLE checks exist, but not every semantic constraint.
- **To do:** TLE interactions (for example, APD/APH ordering); value ranges; sequence rules; timestamp consistency.
- **Reference:** AFP TLE specification.
- **Why it matters:** More complete metadata validation.

### 12. Datastream encoding and escape sequences | Not implemented | Medium

- **Gap:** Text scanning does not fully validate encoding controls.
- **To do:** SO/SI pairs; PTX escape sequences; PTOCA composite identifiers; consistency across BPT/EPT boundaries.
- **Reference:** MO:DCA §4.3.
- **Why it matters:** Multilingual and complex text.

### 13. Measurement-unit consistency | Not validated | Low–Medium

- **Gap:** Cross-structured-field unit consistency is not comprehensively checked.
- **To do:** PGD/IDD conflicts; implicit defaults; mixed-resolution scaling (for example, 1200 versus 300 DPI).
- **Reference:** MO:DCA §3.1.
- **Why it matters:** Subtle scaling errors.

### 14. Medium map and finishing validation | Not implemented | Medium

- **Gap:** BMM/EMM/MPO/MPS structures are recognized, but finishing rules are not checked.
- **To do:** Finishing commands; bin selection; staple/perforation placement; instruction sequencing.
- **Reference:** MO:DCA §9.
- **Why it matters:** Physical job output and finishing behavior.

### 15. Repeating-group cardinality | Not validated | Low–Medium

- **Gap:** Maximum occurrence counts are not systematically enforced.
- **To do:** MCF triplet counts; COB nesting depth; page overlay stack depth.
- **Reference:** Individual structured-field definitions.
- **Why it matters:** Invalid repetition and nesting can slip through.

### Priority summary

| Priority | Areas | Primary concern |
| --- | --- | --- |
| **High** | IOCA validation; coordinate bounds | Invalid geometry, missed image defects, rendering problems |
| **Medium** | Presentation state; graphics; overlays; text; resource scope; finishing; encoding | Edge cases, incomplete checks, or incorrect output |
| **Low to medium** | Unit consistency; repeating-group limits | Subtle or less common issues |
| **Low** | Data objects; barcode details; extended TLE rules | Gaps in specialized validation |

> **A reality check:** A clean scan means ADA did not find an issue within the checks she currently performs. It does **not** certify full AFP/MO:DCA compliance or guarantee print fidelity. She's helpful, not omniscient.

---

## Use and stewardship

**Using ADA costs nothing.** The possibility of a future commercial stewardship arrangement concerns the software's continued development and ownership, not a fee for trying the currently distributed application.

**Important:** This README is an introduction, not a software license. Any permissions to copy, redistribute, modify, sublicense, or commercialize ADA should be stated explicitly in the repository's applicable license or distribution terms. If no such terms are provided, don't assume those permissions are granted. For ownership or stewardship inquiries, use the contact addresses above.

## Feedback and questions

Found a rough edge, an unexpected result, or a particularly creative AFP file? Constructive feedback is welcome. Please avoid sharing confidential production datastreams, customer data, or credentials in public issues or messages.

**ADA's mission is simple:** Make working with AFP files easier. She's not perfect, but she's pretty darn good at what she does.

| 🟡 MEDIUM | Graphics, TLE details, Overlay rules, Text shaping, Resource scoping, Finishing | Edge cases or incorrect output |
| 🟢 LOW | Data objects, Barcode details, Unit defaults | Rare; usually handled implicitly |

