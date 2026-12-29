# FDA-Drug-Label-Comparison
A Python project comparing two versions of an FDA DailyMed drug label using XML parsing and automated text comparison.
# FDA Drug Label Comparison Project

## Overview
This project uses Python to compare two versions of the FDA DailyMed drug label for Prolia (denosumab). The goal was to explore how programming and automation can support regulatory documentation review.

## Tools Used
- Python
- Google Colab
- XML parsing (ElementTree)
- Text comparison (difflib)
- CSV reporting

## Project Process
1. Retrieved two versions of the Prolia drug label.
2. Parsed XML files to extract drug label sections and text.
3. Used Python to compare the older and newer label versions.
4. Identified textual additions and removals.
5. Generated a detailed comparison report and CSV change log.

## Results
The program identified 150 textual differences across 32 sections.

These are automated text-comparison results and do not represent a clinical assessment or determination of regulatory significance.

## Project Files
- Python notebook: Contains the code and comparison workflow.
- Final report: Contains the summary and detailed results.
- CSV change log: Organizes detected additions and removals by label section.

## Purpose
This project was independently developed to explore regulatory science automation, document comparison, and the application of programming to pharmaceutical regulatory documentation.
