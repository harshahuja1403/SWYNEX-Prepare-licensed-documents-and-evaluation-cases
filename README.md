# Task 1: Prepare licensed documents and evaluation cases

## Objective

Load, inspect, validate, and create inventory/evaluation files from synthetic document data. The project processes 24 document records with fields: document_id, section, text, question, and expected_answer. Outputs include a document inventory, evaluation cases, validation results, and a validation log.

## Input Files

- `input/practice-data.csv` — 24 records with document_id, section, text, question, expected_answer
- `input/data-dictionary.csv` — Field definitions
- `input/mock-input.json` — JSON representation of the same data
- `input/validation-template.csv` — Template for validation results
- `references/task-brief.pdf`, `references/learning-guide.pdf`, `references/submission-checklist.pdf` — Task documentation

## Output Files

- `output/document_inventory.csv` — Columns: document_id, section, text (24 rows)
- `output/evaluation_cases.csv` — Columns: document_id, question, expected_answer (24 rows)
- `output/validation_results.csv` — Test results with columns: test_id, test_case, expected, observed, pass_fail, evidence
- `output/validation_log.txt` — Human-readable validation evidence

## Tools Used

- Python 3
- Pandas
- Standard library: os, csv

## Installation

Ensure Python 3 is installed with pandas:

```bash
python --version
pip install pandas
```

## How to Run the Notebook

1. Navigate to the task1 directory:
   ```bash
   cd task1
   ```

2. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

3. Open `task1.ipynb` and run all cells from beginning to end.

The notebook will:
- Load the input dataset
- Inspect shape, columns, data types, missing/blank values, and duplicate IDs
- Create the document inventory and evaluation cases
- Run validation tests (T01-T03)
- Save results and verify exported files

## Workflow

1. Import libraries and load data
2. Inspect dataset (shape, head, columns, dtypes, missing/blank values, duplicate IDs)
3. Verify required columns exist
4. Check missing and blank values per column
5. Check for duplicate document IDs
6. Create document_inventory.csv (document_id, section, text)
7. Create evaluation_cases.csv (document_id, question, expected_answer)
8. Run validation tests (T01: normal input, T02: empty/missing input, T03: duplicate ID constraint)
9. Save validation_results.csv and validation_log.txt
10. Verify all output files open correctly

## Validation Rules

- **T01 — Normal valid input**: All required columns present and dataset not empty → PASS
- **T02 — Empty or missing input**: Dataset empty → FAIL; dataset has data → PASS
- **T03 — Constraint violation**: Duplicate document IDs found → FAIL; no duplicates → PASS

## Actual Validation Results

See `output/validation_results.csv` and `output/validation_log.txt` for the complete test output.

## Assumptions and Limitations

- The supplied data is synthetic, generated for internship practice purposes.
- The dataset contains only 5 unique category values (Access, Billing, Privacy) repeated across 24 records with different document IDs.
- Repeated questions and expected answers are present due to the categorical nature of the data; each document ID is distinct, but the content (section, text, question, expected_answer) repeats cyclically.
- This limited diversity is a deliberate feature of the practice dataset and should be documented as a limitation when presenting results.
- Validation checks do not silently replace missing values; blank or missing required values are reported as failures.