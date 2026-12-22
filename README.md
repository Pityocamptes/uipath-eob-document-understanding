# EOB Extraction with UiPath Document Understanding

Extracts claim headers and service lines from health insurance Explanation of Benefits (EOB) documents with UiPath Document Understanding, then scores the results against a hand-checked answer key.

All sample documents are synthetic. Every patient, member ID, claim number, payer, and dollar amount is made up. No real PHI is used anywhere in this project.

## Why EOBs

EOBs are what revenue cycle teams use to post payments and work denials. They are hard to automate for three reasons:

- Every payer uses a different layout and different labels for the same values ("Billed" vs. "Amount Charged," "Patient Owes" vs. "Your Share").
- A single claim can run many pages.
- Many arrive as scans: tilted, grainy, image-only PDFs.

## Test set

14 documents, 81 service lines:

| Set | Files | Notes |
|---|---|---|
| Acme Health Plan | 6 | One wide table per claim. One claim has 48 lines across 2 pages. |
| Summit Mutual | 6 | Claim box on the right, one block per service, different labels. |
| Scans | 2 | One of each layout: tilted, grainy, low resolution, image only. |

Edge cases include $0-paid lines (CO-97), deductibles (PR-1), coinsurance (PR-2), multiple reason codes on one line, and a page break inside a table.

`answer_key.csv` and `answer_key_lines.csv` hold the correct value for every field and line.

## Repository structure

- **`Main.xaml`**: baseline local EOB extraction workflow. It reads PDFs from `Input/EOB`, applies the local OCR/parser path, and writes claim-level and service-line CSV results.
- **`FullDU_EOB_Practice.xaml`**: separate full Document Understanding practice workflow. It uses the EOB taxonomy/classifier and extraction flow so the baseline workflow remains available for comparison.
- **`CrossFootCheck.xaml`**: reusable validation workflow for checking service-line totals against claim totals and surfacing missing or inconsistent amounts.
- **`Input/EOB/`**: the 14-document evaluation set: six Acme Health Plan samples, six Summit Mutual samples, and two scanned PDFs.
- **`ModelTraining/`**: synthetic training/reference PDFs organized by document layout: `Acme_EOB/` and `Summit_Benefits_Statement/`. These samples support the EOB Document Understanding practice and are not real healthcare records.
- **`Output/`**: generated results and benchmark artifacts, including `EOB_Claim_Fields.csv`, `EOB_Line_Item_Cells.csv`, fresh full-DU claim and service-line CSV exports, and the Community IXP benchmark report.
- **`project.json`**: UiPath project manifest containing the Windows target framework, C# expression language, entry point, and activity dependencies.

## Approach

I built the extraction three ways and scored each one against the same answer key.

1. **Pre-built model.** UiPath's out-of-the-box Remittance Advices model. It found claim numbers reliably, but its field set doesn't match an EOB. On the Summit layout it took "Total You May Owe" as the document total on 3 of 6 files.
2. **OCR plus parsing rules.** UiPath OCR text, with my own rules to find each label and value. It scored much better but broke on layout quirks, like two label-and-value pairs sharing one line, and it made several errors on the scans.
3. **Document Understanding with a custom EOB document type.** A taxonomy built for EOBs: claim header fields, four claim totals, and a service-line table. This is the final version.

## Results

| Measure | OCR plus rules | Document Understanding |
|---|---|---|
| Header fields (claim number, member ID, patient, provider, dates, 4 totals) | 126 of 140 (90.0%) | **140 of 140 (100%)** |
| Service lines found | 81 of 81 | **81 of 81** |
| Line-item fields | 5 errors on scans | **556 of 567 (98.1%)** |
| Line dollar amounts (billed, allowed, paid, patient owes) | 1 blank on a scan | **324 of 324 (100%)** |
| Scanned documents | Word order and missing amount errors | **No errors** |

The one remaining Document Understanding error repeats 11 times: "upper **GI** endoscopy" is read as "upper **Gl**" (lowercase L) on the Acme layout, whose sans-serif font makes the two letters nearly identical. The Summit layout uses a serif font and reads correctly. Procedure codes are extracted with 100% accuracy, so the fix is to look the description up from the code instead of trusting OCR.

## Setup and run

1. Clone or download this repository and open the project folder in **UiPath Studio Desktop for Windows**.
2. Allow Studio to restore the dependencies listed in `project.json`. The project uses C# expressions and opens with `Main.xaml` as the entry point.
3. Run `Main.xaml` against the supplied synthetic PDFs in `Input/EOB/`. The baseline workflow writes claim-level and service-line results to `Output/`.
4. Review `Output/EOB_Claim_Fields.csv` and `Output/EOB_Line_Item_Cells.csv`, then compare them with the expected values described in the benchmark artifacts.
5. To practice the full Document Understanding path, open and run `FullDU_EOB_Practice.xaml` instead. That workflow requires the configured UiPath Document Understanding/IXP project, classifier, and an authenticated UiPath environment with access to those resources.

All inputs are included in the repository and are fabricated for training and demonstration purposes. The full-DU practice workflow may require UiPath Cloud or Orchestrator configuration that is not needed for the local baseline run.

## How it works

Both workflows run in UiPath Studio Desktop and read the PDFs in `Input/EOB/`.

**Baseline (`Main.xaml`)**
1. Reads each PDF's text and routes it to a parser for its layout (Acme or Summit).
2. Writes claim fields and service lines to CSV in `Output/`.
3. Calls `CrossFootCheck.xaml`, which adds up each service-line amount column and compares the sums to the claim totals, flagging any document with a blank or mismatched amount.

**Document Understanding (`FullDU_EOB_Practice.xaml`)**
1. Classifies each document and extracts it with the published EOB Document Understanding project.
2. Writes claim fields and service lines to CSV in `Output/`.
3. Calls `CrossFootCheck.xaml` on the extracted service lines, so the same totals check runs on Document Understanding results.

Results from both are scored field by field against `answer_key.csv` and `answer_key_lines.csv`.

## Next steps

- **Human review for failed checks.** Send any document that fails the cross-foot check to Action Center instead of only flagging it.
- **Description lookup.** Replace OCR descriptions with a lookup from the procedure code.
- **Name formatting.** Convert all-caps patient names to title case.

## Background

I built this as a portfolio project. In production at a healthcare revenue cycle company, I rebuilt an EOB automation that cut processing time from 26 minutes to 2 to 3 minutes per transaction. This project applies Document Understanding to the same kind of document.

**Joshua Ziegler**, UiPath Certified Professional Automation Developer Professional
