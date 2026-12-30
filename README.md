# FDA Drug Label Comparison

A Python project that compares two versions of the FDA DailyMed label for Prolia (denosumab): version 175 (June 2023) and version 186 (July 2026).

## How it works
1. Reads both SPL (XML) label files.
2. Groups text by section, including the Highlights summary.
3. Compares the versions sentence by sentence.
4. Saves a report and a CSV change log.

## Results
The program reported 155 added and 131 removed text entries across 41 sections (Highlights sections are counted separately). Changes include:
- A new boxed warning for severe hypocalcemia
- Time allowed at room temperature extended from 14 to 30 days

These are automated text comparisons, not a clinical or regulatory assessment.

## Testing
I planted three errors in copies of the newer label, and the current version caught all three. An earlier version missed changes because it skipped the Highlights summary and some subsections, so I fixed it and retested.

## Limitations
- Moved text appears as both removed and added.
- Small wording or punctuation edits are flagged like major changes.
- Images are not compared.
- One renamed section heading is matched by hand.

## How to run
Open `label_comparison_v2.ipynb` in Google Colab, run it, and upload the two label files as `old_label.xml` and `new_label.xml`.

## Tools
Python (ElementTree, difflib, csv) and Google Colab. Built with AI assistance.
