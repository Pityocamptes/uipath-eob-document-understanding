# Community IXP EOB Benchmark

**Benchmark status:** Fixed document composition established  
**Project:** `documentunderstanding-653c5b71-ixp` (`DocumentUnderstanding`)  
**Tenant:** `joshua_9t62ue / DefaultTenant`  
**Snapshot:** 2026-12-22 UTC

## Purpose

This report defines the fixed five-document validation set for the UiPath IXP EOB practice project under the Community tenant. It is intended to provide a stable reference for future prompt, taxonomy, model, and full-Document-Understanding comparisons.

The IXP project remains capped operationally at five documents in this Community environment. UiPath's public documentation describes Community tenants as subject to predefined design-time limits, but does not publish the specific five-document value. The five-document ceiling is therefore recorded here as an observed tenant constraint, not as a general IXP limit.

## Fixed IXP validation set

| Document | Format/layout | Status |
|---|---|---|
| `EOB_01_Acme.pdf` | Acme EOB | Retained |
| `EOB_02_Acme_scan.pdf` | Scanned Acme EOB | Retained |
| `EOB_04_Acme.pdf` | Acme EOB | Retained |
| `EOB_08_Summit_scan.pdf` | Scanned Summit benefits statement | Added during rotation |
| `EOB_11_Summit.pdf` | Summit benefits statement | Added during rotation |

**Final document count:** 5  
**Composition:** 3 Acme documents and 2 Summit documents

### Rotation history

The following documents were intentionally replaced to introduce Summit coverage while keeping the Community project at five documents:

- Removed: `EOB_02_Acme.pdf`
- Removed: `EOB_03_Acme.pdf`
- Added: `EOB_08_Summit_scan.pdf`
- Added: `EOB_11_Summit.pdf`

Removing an IXP document also removes that document's project annotations and can trigger retraining. The removed documents remain available in the local input folder and in the all-14 full-DU regression set; they are not part of this fixed IXP set.

## IXP model state

| Model | State | Trained time | Validated documents | Project score |
|---|---|---:|---:|---:|
| Version 9 | Pinned historical/live baseline | 2026-12-21 16:22 UTC | 5 | 0.998000 |
| Version 10 | Latest model after document rotation; not pinned | 2026-12-22 01:57 UTC | 4 | 0.997368 |

### Historical model version 9 baseline

These metrics describe the original five-document set, before the Acme-to-Summit rotation:

- **Project score:** `0.998000`
- **Score quality:** `excellent`
- **Explanation of Benefits:** F1 `1.000000`
- **Claim Totals:** F1 `1.000000`
- **Reason Code Details:** F1 `1.000000`
- **Service Line Items:** F1 `0.994475`, precision `0.989011`, recall `1.000000`, error rate `0.010989`
- **Service Line Items / Description:** F1 `0.960000`, precision `0.923077`, recall `1.000000`, error rate `0.076923`, annotations `13`
- All other reported fields had F1 `1.000000`.

### Post-rotation model version 10 snapshot

Version 10 is the latest trained model after the document rotation. It is **not pinned**; version 9 remains pinned. Version 10 currently reports four validated documents, so these values are an interim post-rotation snapshot rather than a completed five-document benchmark.

- **Project score:** `0.997368`
- **Score quality:** `excellent`
- **Validated documents:** `4`
- **Explanation of Benefits:** F1 `1.000000`
- **Claim Totals:** F1 `1.000000`
- **Reason Code Details:** F1 `1.000000`
- **Service Line Items:** F1 `0.992806`, precision `0.985714`, recall `1.000000`, error rate `0.014286`
- **Service Line Items / Description:** F1 `0.947368`, precision `0.900000`, recall `1.000000`, error rate `0.100000`, annotations `10`
- All other reported fields had F1 `1.000000`.

**Interpretation:** The post-rotation model remains excellent on the currently validated sample, but its score should not be compared as a final five-document result until the fifth document is validated. Model version 9 and version 10 also have different document compositions and validation counts, so they are not an apples-to-apples model comparison.

## Full-DU regression reference

The separate full-DU workflow remains the broad regression oracle:

- **Workflow:** `FullDU_EOB_Practice.xaml`
- **Input documents:** all 14 local EOB PDFs
- **Classification:** 14/14 classified as `eob`
- **Extraction completion:** 14/14 completed
- **Logical service lines:** 81
- **Runtime errors:** none
- **Run result:** `Session ended`, `errors=[]`, `debugState=Completed`
- **Approximate runtime:** 15 minutes 49 seconds

The full-DU output was previously compared with the preserved local-parser baseline:

- 14/14 documents covered by both outputs
- 81/81 logical service lines covered by both outputs
- 0 procedure-code/order differences
- 0 billed, allowed, paid, or patient-owes mismatches
- 0 reason-code mismatches
- Claim numbers, member IDs, dates, and totals semantically agreed after normalization
- 15 description-only wording differences attributable to OCR, punctuation, or word order

## Benchmark rules

1. Treat the five filenames in this report as the fixed IXP validation composition.
2. Always name the IXP model version when reporting metrics.
3. Treat version 9 metrics as the historical pinned baseline for the original five-document set.
4. Treat version 10 metrics as an interim post-rotation snapshot until `ValidatedDocuments` reaches 5.
5. Do not infer document truth from F1 alone; field-level predictions must be reviewed against the source PDFs before confirmation.
6. Keep the all-14 full-DU run as the coverage and regression reference; do not reduce it to the five-document Community set.
7. When comparing local and DU outputs, normalize dates, currency formatting, OCR punctuation, and description wording before classifying a difference as material.

## Recommended next benchmark checkpoint

After the final IXP document has a validated annotation, capture a new version-specific metrics snapshot for the model whose `ValidatedDocuments` equals 5. Record that version separately rather than overwriting the historical version 9 or interim version 10 results.

## Source artifacts

- IXP project: `documentunderstanding-653c5b71-ixp`
- Full-DU workflow: `FullDU_EOB_Practice.xaml`
- Local claim output: `Output/EOB_Claim_Fields.csv`
- Local service-line output: `Output/EOB_Line_Item_Cells.csv`
- Full-DU run log: `C:/Users/Joshua/.autopilot/sessions/a07e6bd8-7fb6-4e05-9453-8702586e7878/session-data/ExecutePowershellCommand_fd16908e2823.md`

## Fresh all-14 full-DU regression snapshot

**Run date:** 2026-12-21 local time  
**Run log:** `C:/Users/Joshua/.autopilot/sessions/a07e6bd8-7fb6-4e05-9453-8702586e7878/session-data/ExecutePowershellCommand_cccbaccc8940.md`

The all-14 full-DU workflow was rerun after the IXP validation-set rotation.

- **Workflow:** `FullDU_EOB_Practice.xaml`
- **Validation:** clean; no diagnostics found
- **Run verdict:** `Success` / `Code=Run`
- **Desktop output:** `Session ended`
- **Errors:** none
- **Debug state:** `Completed`
- **Duration:** `00:05:50`
- **Documents classified as `eob`:** 14/14
- **Documents with extraction completed:** 14/14
- **Logical service lines:** 81

### Per-document fresh run coverage

| Document | Classification | Extraction | Service lines |
|---|---:|---:|---:|
| `EOB_01_Acme.pdf` | eob | Completed | 2 |
| `EOB_02_Acme.pdf` | eob | Completed | 3 |
| `EOB_02_Acme_scan.pdf` | eob | Completed | 3 |
| `EOB_03_Acme.pdf` | eob | Completed | 1 |
| `EOB_04_Acme.pdf` | eob | Completed | 4 |
| `EOB_05_Acme.pdf` | eob | Completed | 48 |
| `EOB_06_Acme.pdf` | eob | Completed | 2 |
| `EOB_07_Summit.pdf` | eob | Completed | 2 |
| `EOB_08_Summit.pdf` | eob | Completed | 3 |
| `EOB_08_Summit_scan.pdf` | eob | Completed | 3 |
| `EOB_09_Summit.pdf` | eob | Completed | 1 |
| `EOB_10_Summit.pdf` | eob | Completed | 4 |
| `EOB_11_Summit.pdf` | eob | Completed | 2 |
| `EOB_12_Summit.pdf` | eob | Completed | 3 |
| **Total** | **14/14** | **14/14** | **81** |

### Fresh full-DU versus local-parser comparison

The fresh full-DU output was reconciled against the preserved local-parser service-line CSV:

- **Document coverage:** 14/14 documents in both outputs
- **Logical row coverage:** 81/81 rows in both outputs
- **Procedure-code matches:** 81/81
- **Billed/charged amount matches:** 81/81
- **Allowed/plan-allowance amount matches:** 81/81
- **Paid/plan-paid amount matches:** 81/81
- **Patient-responsibility/your-share amount matches:** 81/81
- **Reason/adjustment-code matches:** 81/81
- **Material mismatches:** 0
- **Description-only wording differences:** 15

The 15 description differences were limited to OCR, punctuation, or word-order variation. They did not change procedure codes, financial amounts, reason codes, row order, or line coverage. Examples included `upper Gl endoscopy` versus `upper GI endoscopy`, `Anesthesia, upper abdomen` versus `Anesthesia, abdomen upper`, and `Femoral nerve block` versus `Femoral block nerve`.

**Fresh regression conclusion:** The all-14 full-DU workflow remains stable and reproduces the local-parser baseline's complete 81-line logical dataset with zero material value differences. The Community IXP five-document benchmark remains a separate design-time validation set.

## Limitations

- The Community five-document ceiling is based on observed project behavior and repeated 403 responses; the public documentation does not state the exact number five.
- Version 10 has only four validated documents at this snapshot.
- IXP metrics measure agreement with confirmed annotations; they do not independently prove source-document truth.
- The local parser remains preserved as a regression oracle, not as the target production architecture.
