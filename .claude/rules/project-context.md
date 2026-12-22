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
