# Community Library Data Pipeline 2025

IB9SR0 – Analytics Engineering, AI & Visualisation

## 1. Project Overview

I built this data pipeline to analyse borrowing and return activities in a fictional community library in 2025. I used Python and pandas in Google Colab to process the data and Tableau to create the dashboard.

The project focuses on two main questions:

- How did borrowing vary by month, borrowing branch and item category?
- What proportion of valid returns were late, and how did this vary by borrowing month?

## 2. Project Versions

I kept both versions of the notebook to show how I developed and improved the pipeline.

### Version 1 – Initial pipeline

- `community_library_pipeline_2025_github.ipynb`
- `test_log.md`

The first version includes the three data layers, data cleaning, quality checks and the Gold table for Tableau. It contains 62 recorded checks.

### Version 2 – Final version

- `community_library_pipeline_2025_github_v2.ipynb`
- `test_log_v2.md`

After reviewing the first version, I added more checks and investigated some of the results in detail.

The main improvements include:

- Investigating the low valid return coverage in December.
- Checking whether missing branch activity could be detected.
- Comparing five sample records with separate calculations.
- Testing different return dates and cases with no valid returns.
- Investigating unmatched item records.
- Making the return calculations easier to reuse and test.

The updated test log contains 74 checks.

**Please use Version 2 to run the final pipeline.**

## 3. Pipeline Architecture

I divided the pipeline into three layers.

- Bronze: Keeps copies of the original files and records their sizes, row counts and file hashes.
- Silver: Cleans the data, removes duplicates, flags data quality issues and joins the four tables.
- Gold: Summarises borrowing and return information by month, borrowing branch and item category for Tableau.

I used this structure because it helped me trace unexpected results back to the original data.

## 4. How to Run

1. Open `community_library_pipeline_2025_github_v2.ipynb` in Google Colab.
2. Create a project folder in Google Drive.
3. Create a `data/raw/` folder inside the project folder.
4. Place the following original files in this folder:

   - `branches.csv`
   - `members.csv`
   - `items.csv`
   - `loans.csv`
   - `data_dictionary.md`

5. Change `project_dir` to match your Google Drive project folder.
6. Restart the Colab session and run all cells in order.
7. Allow Google Drive access when prompted.
8. Check the final results and test log.

I used a central `CONFIG` dictionary to manage file paths, file names, date formats and cleaning rules.

Version 2 saves its outputs in a separate folder to keep the previous version unchanged.

The main output locations are:

- Bronze: `version_2/data/bronze/`
- Silver: `version_2/data/silver/`
- Gold: `version_2/data/gold/`
- Test log: `version_2/tests/test_log_v2.md`

For Tableau, use the following file:

`version_2/data/gold/gold_monthly_library.csv`

## 5. Testing and Quality Checks

I used both actual records and small test examples to check the pipeline.

The checks include:

- Source file and column checks.
- Duplicate and primary key checks.
- Date and amount conversions.
- Checks before and after joining tables.
- Repeated runs from Bronze through the Silver join.
- Tests with invalid inputs.
- Gold totals and saved CSV checks.
- Return classification and branch coverage checks.

The test log records what I checked, how I checked it, the results and the actions I took.

Running the pipeline again replaces the existing outputs instead of adding the same records again.

Some final checks use the expected results from the 2025 dataset. These checks need to be reviewed before using a different dataset.

## 6. Use of AI

I used ChatGPT to help me understand the code, solve problems and compare different suggestions.

I also reviewed suggestions that did not match my data or analysis needs.

More details are included in my individual report and AI prompt log.

## 7. Data Confidentiality

The original CSV files, processed datasets and Tableau workbook are not included in this repository.

I removed saved notebook outputs and individual source-record examples from the GitHub version to follow the assignment requirements.
