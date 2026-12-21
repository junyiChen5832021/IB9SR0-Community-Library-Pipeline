# Community Library Data Pipeline 2025

IB9SR0 – Analytics Engineering, AI & Visualisation

## 1. Project Overview

This project develops a reusable data pipeline in Python using Google Colab and pandas, with Tableau for data visualisation.

The project addresses two business questions:

- How does borrowing vary by month, borrowing branch and item category?
- Among returned loans with valid dates, what proportion were returned late?

## 2. Pipeline Architecture

- Bronze: Preserves the original source files and records file hashes, sizes and row counts.
- Silver: Standardises data formats, removes duplicate records, flags data quality issues and joins the four tables.
- Gold: Aggregates validated loan data by month, borrowing branch and item category for Tableau.

## 3. How to Run

1. Open `community_library_pipeline_2025_github.ipynb` in Google Colab.
2. Mount Google Drive.
3. Place the four original CSV files and `data_dictionary.md` in the `data/raw/` folder within your project directory.
4. Update `project_dir` to match your Google Drive location.
5. Restart the Colab session and run all cells in order.
6. Import the generated `data/gold/gold_monthly_library.csv` into Tableau.

The notebook uses a central `CONFIG` dictionary to manage file names, paths and data cleaning rules.

## 4. Testing and Quality Controls

The pipeline includes:

- Source file and schema checks.
- Primary key and duplicate checks.
- Date and numeric validation.
- Join integrity checks.
- Repeated-run comparisons from Bronze through Silver.
- Invalid-input rejection tests.
- Gold output reconciliation and CSV read-back checks.

The test log is generated at `tests/test_log.md`.

## 5. Data Confidentiality

Original and generated data files are not included in this repository, in accordance with the assignment requirements.

Saved notebook outputs and individual source-record examples have been removed from the repository version.

## 6. AI Use

ChatGPT was used to support code development, documentation and testing. AI assistance and relevant decisions are disclosed in the notebook and will be documented in the assignment report.
