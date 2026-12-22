# UiPath Project: DocumentUnderstanding

Type: Process · Target: Windows · Expressions: CSharp · Studio: 27.0.208

## Working here

- Load the `uipath-rpa` skill for anything touching a workflow file. For other `uip` areas use the
  matching skill, or `uip <cmd> --help` — not this file.
- `.xaml`, `.cs` and `project.json` are strict-schema files Studio must be able to reopen. Edit them
  through the skill's conventions, leave the Studio-generated view-state blocks alone, and run
  `uip rpa validate` after every change.
- Done means `uip rpa validate` comes back clean and `uip rpa build` succeeds. A change is not
  finished until both do.
- `uip rpa run` executes on this machine and may drive the desktop UI. Confirm with the user first.
- Only `uip rpa publish` when explicitly asked — it pushes a version to a shared Orchestrator tenant.

## Layout

- `Main.xaml` — entry point
- `project.json` — manifest: dependencies, entry point, expression language, target framework.
  Ground truth; prefer it over the header above, which is a snapshot from creation time.
- `.objects/`, `.screenshots/` — Object Repository source. Commit these.
- `.settings/` — project settings. Commit these.
- `.local/` — generated. Don't edit or commit.

## When something is missing

- **`uip` not found** — ask the user to install it; it needs admin rights and installs runtimes, so
  don't run it yourself. A new shell is needed afterwards before `uip` is on PATH.
  `curl -fsSL https://download.uipath.com/uipath-cli/install.sh | bash` (macOS/Linux) or
  `irm https://download.uipath.com/uipath-cli/install.ps1 | iex` (Windows).
  Install trouble behind a corporate proxy is usually `@uipath` npm scope configuration:
  <https://docs.uipath.com/coding-agents/standalone/latest/user-guide/install-and-set-up>
- **No UiPath skills in your skill list** — run `uip skills install`, then restart the agent session.
  Skills installed mid-session are not loaded into the one already running.
- **Auth error** on anything touching Orchestrator, Studio Web, Integration Service or publishing —
  ask the user to run `uip login`. It opens a browser, so you can't complete it yourself.
  Non-interactive alternative: `uip login --client-id <id> --client-secret <secret>`.
- **No user to ask** (headless or CI) — stop and report the blocker. Don't install, publish, or guess.

<!-- PROJECT-CONTEXT:START -->
<!-- discovery-metadata: cs=0 xaml=1 deps=3 -->
# Project Context: DocumentUnderstanding

- **Project root:** `C:\Users\Joshua\OneDrive\Documents\UiPath\DocumentUnderstanding`
- **Project type:** Process
- **Target framework:** Windows
- **Expression language:** CSharp
- **Studio version:** 27.0.208.0
- **Main workflow:** `Main.xaml`
- **Dependencies:** `UiPath.System.Activities` 26.12.0; `UiPath.DocumentUnderstanding.Activities` 3.7.1; `UiPath.PDF.Activities` 4.7.1
- **Workflow scope:** Iterates over `Input\EOB\*.pdf`, reads native PDF text locally with `ReadPDFText`, routes Acme and Summit layouts through a local C# parser, and writes claim-level fields to `Output\EOB_Claim_Fields.csv` and service-line cells to `Output\EOB_Line_Item_Cells.csv`.
- **Runtime note:** This is a Community-compatible local parser for the supplied Acme and Summit sample layouts. Scanned PDFs without a native text layer are recorded as `OCR required`; no custom cloud IXP project is required by the local workflow.
- **Validation status:** `Main.xaml` per-file validation clean; project build clean; final smoke test against all 14 sample PDFs completed with no runtime errors. Output audit confirmed six text-based Summit headers, Acme/Summit service-line rows, and two scanned-document OCR markers.
<!-- PROJECT-CONTEXT:END -->
