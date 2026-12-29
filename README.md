# Community Library Data Pipeline 2025

IB9SR0 – Analytics Engineering, AI & Visualisation

## 1. Project Overview

I built this data pipeline to analyse the 2025 borrowing and return records of a fictional community library. I used Python and pandas in Google Colab to process the data and Tableau to create the dashboard.

The project focuses on two main questions:

- How did borrowing vary by month, borrowing branch and item category?
- What proportion of valid returns were late, and how did this vary by borrowing month?

## 2. Project Versions

I kept both versions of the notebook to show how the pipeline developed during the project.

| Version | Notebook | Test Log | Checks |
|---|---|---|---:|
| Version 1 | [Initial pipeline](community_library_pipeline_2025_github.ipynb) | [Initial test log](test_log.md) | 62 |
| **Version 2** | [**Final pipeline**](community_library_pipeline_2025_github_v2.ipynb) | [**Final test log**](test_log_v2.md) | **74** |

**Please use Version 2 to review and run the final pipeline.**

### Version 1 – Initial pipeline

The first version includes the three data layers, data cleaning, quality checks and the Gold table for Tableau.

I later updated its headings and explanations to improve readability. The original code and testing scope remained unchanged.

### Version 2 – Final pipeline

After reviewing the first dashboard, I investigated several results in more detail and added further checks.

The main improvements include:

- Investigating the low valid return coverage in December.
- Testing whether missing branch activity could be detected.
- Comparing five sample records with separate calculations.
- Testing return dates and cases with no valid returns.
- Investigating unmatched item records across months and branches.
- Making the return calculations easier to reuse and test.

These changes increased the number of recorded checks from 62 to 74.

## 3. Pipeline Architecture

I divided the pipeline into three layers.

| Layer | Main purpose |
|---|---|
| Bronze | Keeps copies of the original files and records their sizes, row counts and file hashes. |
| Silver | Cleans the data, removes duplicates, flags data quality issues and joins the four tables. |
| Gold | Summarises borrowing and returns by borrowing month, branch and item category for Tableau. |

This structure helped me trace unexpected results back to the original data.

For example, I used the Bronze records to check whether missing return dates in December were already missing in the source file.

## 4. How to Run

### 4.1 Required files

Create a project folder in Google Drive and place the following files inside `data/raw/`.

- `branches.csv`
- `members.csv`
- `items.csv`
- `loans.csv`
- `data_dictionary.md`

### 4.2 Running the notebook

1. Download the [Version 2 notebook](community_library_pipeline_2025_github_v2.ipynb).
2. Open the notebook in Google Colab.
3. Change `project_dir` to match your Google Drive project folder.
4. Restart the Colab session and run all cells in order.
5. Allow Google Drive access when prompted.
6. Check the final results and test log.

I used a central `CONFIG` dictionary to manage file paths, file names, date formats and cleaning rules.

### 4.3 Output files

Version 2 saves its outputs in a separate folder to keep the Version 1 outputs unchanged.

| Output | Location |
|---|---|
| Bronze | `version_2/data/bronze/` |
| Silver | `version_2/data/silver/` |
| Gold | `version_2/data/gold/` |
| Test log | `version_2/tests/test_log_v2.md` |

For Tableau, use:

`version_2/data/gold/gold_monthly_library.csv`

Running the pipeline again replaces the existing outputs and avoids adding duplicate records.

### 4.4 Tested environment

The pipeline was tested in Google Colab using:

- Python 3.13.18
- pandas 2.2.3
- NumPy 2.4.6

## 5. Testing and Quality Checks

I used both actual loan records and small test examples to check the pipeline.

The checks include:

- Source files and required columns.
- Duplicate records and primary IDs.
- Date and amount conversions.
- Loan counts and values before and after joining tables.
- Repeated runs from Bronze through the Silver join.
- Tests with invalid inputs.
- Gold totals and saved CSV files.
- Return classification and branch coverage.

The test log records what I checked, how I checked it, the results and the actions taken.

### 5.1 Final results

The following results are based on the supplied 2025 dataset.

| Measure | Result |
|---|---:|
| Original loan records | 6,060 |
| Cleaned loans | 6,000 |
| Valid returns | 5,746 |
| Open loans | 242 |
| Invalid returns | 12 |
| Late returns | 955 |
| Annual late return rate | 16.62% |
| Gold rows | 506 |
| Recorded checks | 74 |

The late return rate is calculated by dividing late returns by valid returns. Groups with no valid returns have a blank rate.

### 5.2 Reproducibility check

I downloaded the Version 2 notebook from GitHub and ran it in a new Google Drive project folder using the four original CSV files and the data dictionary.

After updating the project path, I ran the notebook from the beginning and compared the new Gold CSV with the original output.

Both files had the same SHA-256 hash.

Some checks use expected results from the 2025 dataset. These checks and the cleaning rules need to be reviewed before using different data.

### 5.3 New-month test

I added one January 2026 loan to a separate copy of the original data. The Gold table included the new month with one loan.

I ran the pipeline twice with the same input and compared the Gold files using SHA-256. Both files had the same hash.

These two additional checks are recorded separately from the 74 checks for the 2025 data.

## 6. Use of AI

I used ChatGPT to help me understand Python, write and check parts of the code, solve problems and compare different suggestions.

I checked the results against the source data and reviewed suggestions that did not match my analysis needs.

More details about AI use and verification are included in my individual report and AI prompt log.

## 7. Data Confidentiality

The original CSV files, processed datasets and Tableau workbook are not included in this repository.

I removed saved notebook outputs from the GitHub versions to protect the source data and follow the assignment requirements.
