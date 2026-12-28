# PesaCheck Prototype — KPLC Reconciliation Engine

A Python prototype for extracting and cross-checking selected financial figures from Kenya Power's published Auditor-General reports and shareholder-facing disclosures.

The project accompanies this published explanation of the reconciliation method:
[How the reconciliation was conducted](https://rawlingsmuhinja.substack.com/p/kenya-powers-auditor-flagged-a-kshs)

## What it does

1. **Extracts** selected figures and disclosures from four published Auditor-General reports. The extraction is sentence-level and uses regular expressions; it is not a general-purpose table parser.
2. **Compares** extracted figures with a manually prepared reference dataset.
3. **Checks disclosure coverage** by looking for corresponding quantified findings in the company's published shareholder-facing narrative.

## Validation result

In the prototype's documented test set, 18 of 19 in-scope reference figures matched exactly or within an explained rounding difference (approximately 95%).

This is a test result against the project's prepared reference dataset. It should not be interpreted as an assurance opinion, an independent audit, or proof that every source figure or interpretation is correct. The tool supports review; a person must still inspect the source context and resolve ambiguous matches.

## Main files

- `kplc_extract.py` — extracts selected figures from the four reporting years.
- `kplc_validate.py` — compares extracted values with the reference dataset.
- `kplc_narrative_check.py` — checks whether selected findings appear in the narrative disclosures.
- `build_kplc_sources.sh` — rebuilds intermediate OCR/text files from the source PDFs.

## Sources and reproducibility

The analysis uses publicly available Kenya Power annual reports and Auditor-General reports. Consult the linked source documents and the scripts before relying on any extracted value.

To rebuild the intermediate files, the project requires Poppler utilities, Tesseract OCR, Python 3, pdfplumber and Pillow.

## Scope and limitations

This is a prototype for extraction, comparison and disclosure-gap screening. It does not replace source-document review or professional judgement. OCR errors, changes in wording, rounding, context and coincidental text matches can affect results. One false-positive narrative match was identified during testing, illustrating why contextual review remains necessary.

The repository demonstrates a reproducible analytical workflow; it does not claim to provide audit, assurance or professional certification.
