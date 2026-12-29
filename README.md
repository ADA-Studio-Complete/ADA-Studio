# ADA - AFP Datastream Assistant

**ADA (AFP Datastream Assistant)** is a Windows desktop application built with WPF and .NET 10.0 for analyzing, validating, comparing, and previewing IBM Advanced Function Presentation (AFP) and MO:DCA datastreams. It gives print engineers and CCM teams structural inspection, health diagnostics, semantic comparison, resource extraction, and an optional AI assistant, all working from the raw datastream down to hexadecimal offsets.
---
# A Personal Note from ADA's Creator

First things first: ADA is free to use.

If you've stumbled across this repository and think ADA might make your life a little easier, by all means, give her a try! Whether you're a seasoned AFP veteran, a developer trying to make sense of a particularly stubborn datastream, or someone who just drew the short straw and inherited an AFP-related problem, you're more than welcome to use ADA at absolutely no cost.

That's why she's here.

A Little Background, and a Look Ahead

I've spent roughly 34 years in the print and mail industry, and if there's one thing I've learned, it's that AFP is an incredibly powerful architecture with an equally incredible ability to make perfectly intelligent people question their career choices.

ADA was born out of a simple desire to make working with AFP files easier. What started as a tool to address my own needs has grown into something far more capable than I originally imagined.

And honestly? I've enjoyed every minute of building her.

She's not perfect. She has rough edges, occasional quirks, and a list of gthings that still need attention. But underneath all that is an application with a remarkably solid foundation and capabilities that I genuinely believe can make a difference for people working with AFP.

I'm proud of what she's become.

So, What Does the Future Hold?

Here's where things get a little more personal.

I only plan to remain in the workforce for another couple of years. And while I have no intention of abandoning ADA tomorrow, I recognize that eventually I'll be trading deadlines, development cycles, and debugging sessions for chasing grandkids and hoping I don't break a hip.

When that day comes, I'd love to know that ADA's story isn't ending simply because my professional career is.

Ideally, I'd like to see her continue to grow in the hands of an individual or organization that recognizes her potential and shares the same enthusiasm I've poured into creating her.

Someone who sees not just what ADA is today, but what she could become.

Let's Talk About the Elephant in the Room

I never set out to monetize ADA.

There was no grand business plan, no dreams of building a software empire, and certainly no expectation that she'd become my ticket to a private island somewhere.

I built her because I needed her, because I knew others could benefit from her, and because, quite frankly, I love this stuff.

But somewhere along the way, ADA became something more than a personal utility.

Looking at what she's capable of today, I believe there's genuine value in what I've created. And while I'm not looking to get rich, I also don't believe that simply handing over countless hours of development, intellectual property, and the entire source code repository would be fair to either of us. And to be clear, AI is amazing and it has most certainly accelerated my development. It's also caused me to incur periods of major rework. We all need to remember, we're the secret sauce. We've been battled tested. We know about those little quirks hanging out in AFP land. So yes, AI could dramatically help the person that adopts ADA but you'll need to put in plenty of sweat equity.  

So, when the time comes, I'd be open to discussing a reasonable arrangement that gives ADA the future she deserves while recognizing the work that brought her this far.

Nothing extravagant. Nothing unreasonable. Just an honest conversation between people who recognize an opportunity.

And to be absolutely clear, none of this changes my commitment to making ADA freely available for people to use today.

The Opportunity

After more than three decades working with AFP and production printing, I feel pretty confident saying this:

In the right hands, ADA could become something truly special.

Her architecture is solid. Her capabilities are already substantial. And while there's certainly work left to do, I believe the right person or organization could smooth out those remaining rough edges and turn ADA into a genuinely production-ready, commercially viable application.

There is still some heavy lifting to be done, but my back can attest to how much has already been done.

What she needs now, and especially in the years ahead, is someone who sees the same potential I do.

Interested? Let's Have a Conversation.

If you're interested in using ADA, please do! That's what she's here for.

But if you've read this far and find yourself thinking about what ADA could become, or perhaps even envision yourself or your organization helping shape her future, I'd genuinely love to hear from you.

No elaborate proposals necessary. No commitments. Just a conversation.

You can reach me at:

inquire.about.ada.studio@gmail.com (or my humble, trusty address of darinhoch@gmail.com)

Who knows? Maybe you'll be the one to take the baton and help ADA write her next chapter.

And if that happens, I couldn't think of a better ending to my own chapter in this industry.

Thanks for stopping by, and I hope ADA makes your life with AFP just a little bit easier.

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
1. **.NET 10.0 SDK** with the Windows Desktop workload (WPF).
2. **An AI API key (optional):** ADA's default AI endpoint is Google Gemini's OpenAI-compatible API. Any OpenAI-compatible endpoint can be configured with **Setup AI...** in the gear menu.

### Configuring the AI Key
ADA looks for the key in this order:
1. Environment variable `AZURE_OPENAI_API_KEY` or `ADA_AI_API_KEY`.
2. A plaintext file named `ai_api_key.txt` in the application directory.
3. A plaintext file named `.afp_ai_api_key` in your user profile directory (for example `C:\Users\username\`).

The key is sent as a Bearer token in the `Authorization` header.

### Running
```
1. Download the package zip file
2. Extract the software to a common location. This is primarily required (good idea) when multiple people are using the software.
3. Find the file named appsettings.json and open it in your favorite editor.
  - Update "InstallDirectory" to a common location for you and your team
  - Update "SourceUncPath" with the location from nr 2
4. Double click ADA.exe in the location from nr 2
  - This will "install" the required files to the value you placed in "InstallDirectory". I like keeping ADA in my taskbar, but you do you.
5. After it's copied, it will launch from your install directory. 
6. It's going to ask if you want to configure your AI connection. Currently, if you say no, it will ask the next time you fire up ADA. I'll fix that.
7. Should you have a new version of ADA, simply place all of the files in the directory from nr 2 and when you (or others) launch their version, it will push the update. (assuming their config is looking in that location)
```
---
## **ADA is rock solid when it comes to her architecture. Her bones if you will.** 
For anyone that's been around AFP for more than 10 minutes, you know how immensely complex this presentation architecture is. I've been enhancing ADA to align with my immediate needs as a developer. This has brought to life an amazing application, flawed, yes, but still amazing. As I think about the gaps, they fall into two categories:

1. **Parser-level** (affects rendering): IOCA, coordinates, state machine, character sets
2. **Validator-level** (affects quality checks): Code page rules, overlay constraints, nesting limits

#### 1. **Presentation State Machine** (Not implemented)
- **Gap**: AFP defines strict state rules for active elements (images, overlays, page segments)
- **Missing**: 
  - Presentation object state validation (can you nest image objects? overlays in overlays?)
  - Active environment group scope rules
  - Text orientation and rotation state tracking
  - Current point (CP) coordinate validation
- **Spec**: MO:DCA §2.1-2.3
- **Impact**: MEDIUM — affects rendering accuracy but not data integrity

#### 2. **Code Page & Character Set Validation** (Partially implemented)
- **Gap**: Only detects EBCDIC for resource names; doesn't validate character set applicability
- **Missing**:
  - FCS (Font Character Set) entry range validation
  - Code page substitution rules
  - CPGID default context rules
  - Text rotation with encoding implications
  - Bidirectional text handling
- **Spec**: MO:DCA §4, FOCA §2
- **Impact**: MEDIUM — affects text rendering fidelity

#### 3. **Measurement Units & Coordinates** (Not implemented)
- **Gap**: No validation of coordinate systems, unit conversions, or bounds
- **Missing**:
  - X/Y resolution validation (IDD, PGD)
  - Page size limits (maximum addressable coordinates)
  - Coordinate overflow/underflow detection
  - Unit Base consistency across SFs
  - Offset/dimension sanity checks
- **Spec**: MO:DCA §3
- **Impact**: HIGH — out-of-bounds coordinates are spec violations

#### 4. **IOCA (Image) Validation** (Minimal)
- **Gap**: ADA counts BIM but doesn't validate image structure
- **Missing**:
  - Image cell size consistency (IDD → image data)
  - Compression type validation (TIFF, Group 4, etc.)
  - Bit-per-pel sanity checks
  - Image boundary validation
  - Color space consistency
- **Spec**: MO:DCA §6, IOCA specification
- **Impact**: HIGH — many IOCA violations go undetected

#### 5. **Graphics Object Validation** (Not implemented)
- **Gap**: GDD/GDI structures recognized but not validated
- **Missing**:
  - Graphics instruction sequence validation
  - Drawing order interpretation
  - Geometric bounds checking
  - Color palette consistency
  - Shading/halftoning mode validation
- **Spec**: MO:DCA §7
- **Impact**: MEDIUM — graphics-heavy documents unvalidated

#### 6. **Barcode Object Validation** (Not implemented)
- **Gap**: BBC/BBI structures only counted
- **Missing**:
  - Barcode type validation (Code128, EAN, etc.)
  - Data content vs. barcode type rules
  - Module width/height ratios
  - Quiet zone requirements
- **Spec**: MO:DCA §5
- **Impact**: LOW — less common, but violations missed

#### 7. **Data Object Validation** (Not implemented)
- **Gap**: OBD/OBI recognized but payload untouched
- **Missing**:
  - OLE/ActiveX object type validation
  - Embedded object reference resolution
  - Object stream integrity
- **Spec**: MO:DCA §8
- **Impact**: LOW — rare in modern AFP

#### 8. **Overlay & Form Map Rules** (Partial)
- **Gap**: Nesting is checked; complex composition rules are not
- **Missing**:
  - Overlay reference limits (can't overlay an overlay that's already active)
  - Form map inclusion ordering constraints
  - Repeating group occurrence limits
  - Local identifier conflict detection (two MCF entries with same local ID)
- **Spec**: MO:DCA §2.5
- **Impact**: MEDIUM — allows some invalid compositions

#### 9. **Presentation Text Details** (Minimal)
- **Gap**: PTX control sequence parsing is limited
- **Missing**:
  - Absolute vs. relative positioning context
  - Text shaping/ligature assumptions
  - Font metric consistency
  - Intercharacter spacing validation
  - Relative coordinate bounds (can't go negative without explicit offset)
- **Spec**: MO:DCA §4.2
- **Impact**: MEDIUM — rendering fidelity issues

#### 10. **Resource Scoping & Availability** (Partial)
- **Gap**: Orphan detection works; scope rules incomplete
- **Missing**:
  - Resource scope hierarchy (page-level vs. document-level vs. library)
  - Forward reference detection (using a resource before defining it)
  - Default resource rules (what happens if font ID not found?)
  - Segment scope violations
- **Spec**: MO:DCA §2.4
- **Impact**: MEDIUM — may render unexpectedly but don't error

#### 11. **TLE-Specific Rules** (Implemented but basic)
- **Gap**: Checks required/optional groups but not all constraints
- **Missing**:
  - TLE interaction rules (can APD follow APH?)
  - Value range validation for TLE data
  - TLE sequence ordering rules
  - Timestamp/sequence consistency
- **Spec**: AFP TLE specification
- **Impact**: LOW — good coverage already

#### 12. **Data Stream Encoding & Escape Sequences** (Not implemented)
- **Gap**: Text is scanned but not fully decoded
- **Missing**:
  - SO/SI (Shift-Out/Shift-In) control pair validation
  - Escape sequence validation in PTX
  - CIDs (Composite Identifiers) in PTOCA
  - Text run consistency across BPT/EPT boundaries
- **Spec**: MO:DCA §4.3
- **Impact**: MEDIUM — affects multilingual documents

#### 13. **Measurement Unit Consistency** (Not validated)
- **Gap**: No cross-SF unit validation
- **Missing**:
  - Unit base conflicts (what if PGD and IDD disagree on resolution?)
  - Implicit unit defaults not checked
  - Scale consistency (mixing 1200 DPI and 300 DPI objects)
- **Spec**: MO:DCA §3.1
- **Impact**: LOW-MEDIUM — usually implicit from document creation tool

#### 14. **Medium Map & Finishing Validation** (Not implemented)
- **Gap**: BMM/EMM/MPO/MPS recognized but rules not checked
- **Missing**:
  - Medium finishing command validation
  - Bin selection consistency
  - Staple/perforate hole placement rules
  - Finishing instruction sequencing
- **Spec**: MO:DCA §9
- **Impact**: MEDIUM — affects job output but not core parsing

#### 15. **Repeating Group Cardinality** (Not validated)
- **Gap**: No check on how many times a repeating group can appear
- **Missing**:
  - Max occurrence limits for MCF triplets
  - Composite object (COB) nesting depth
  - Page overlay stack depth
- **Spec**: Individual SF definitions
- **Impact**: LOW-MEDIUM — most tools are permissive here

---

## **Summary by Impact**

| Severity | Category | Impact |
|----------|----------|--------|
| 🔴 HIGH | IOCA validation, Coordinate bounds, State machine | Rendering wrong or crashes |
| 🟡 MEDIUM | Graphics, TLE details, Overlay rules, Text shaping, Resource scoping, Finishing | Edge cases or incorrect output |
| 🟢 LOW | Data objects, Barcode details, Unit defaults | Rare; usually handled implicitly |

