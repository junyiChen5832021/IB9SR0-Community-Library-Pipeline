| Check | Method | Result | Action |
| --- | --- | --- | --- |
| Bronze branches | Compare columns, row counts, values and file hashes | 8 rows; full match | Keep source unchanged and use checked Bronze copy |
| Bronze members | Compare columns, row counts, values and file hashes | 832 rows; full match | Keep source unchanged and use checked Bronze copy |
| Bronze items | Compare columns, row counts, values and file hashes | 1200 rows; full match | Keep source unchanged and use checked Bronze copy |
| Bronze loans | Compare columns, row counts, values and file hashes | 6060 rows; full match | Keep source unchanged and use checked Bronze copy |
| Save bronze_manifest.csv | Read back and compare shape, types and all values | 4 rows; 8 columns; full match | Keep the checked output |
| members.join_date | Read dates using configured formats | Missing: 0; failures: 0 | Keep missing dates; stop on conversion failures |
| members.age_band | Check labels against the configured mapping | Unmapped non-missing values: 0 | Apply the explicit mapping |
| Member duplicates | Standardise fields; remove identical rows; check member IDs | Rows 832 to 800; raw identical extra rows: 24; remaining ID problems: 0 | Keep one row per member; stop if conflicting rows remain |
| items.category | Check labels against the configured mapping | Unmapped non-missing values: 0 | Apply the explicit mapping |
| items.replacement_cost | Remove pound signs and spaces; check numeric conversion | Missing: 24; failures: 0 | Preserve missing and recorded amounts |
| Replacement costs | Count missing, zero and negative values | Missing: 24; zero: 0; negative: 0 | Keep recorded and missing amounts |
| members home branches | Compare home_branch_id with branches.branch_id | Missing: 0; unmatched: 0 | Keep checked links |
| items home branches | Compare home_branch_id with branches.branch_id | Missing: 0; unmatched: 0 | Keep checked links |
| Loan duplicates | Remove exact copies; check unique non-missing IDs | Rows 6060 to 6000; ID problems: 0 | Keep one row per loan |
| Loan branch labels | Compare matches before and after standardisation | Unmatched before: 180; after: 0 | Standardise labels; flag unresolved links |
| loans.loan_date | Read dates using configured formats | Missing: 0; failures: 0 | Keep missing dates; stop on conversion failures |
| loans.due_date | Read dates using configured formats | Missing: 0; failures: 0 | Keep missing dates; stop on conversion failures |
| loans.return_date | Read dates using configured formats | Missing: 242; failures: 0 | Keep missing dates; stop on conversion failures |
| loans.fine_charged | Remove pound signs and spaces; check numeric conversion | Missing: 744; failures: 0 | Preserve missing and recorded amounts |
| Loan flags | Check flag types and missing values | 11 bool flags; no missing values | Keep flagged loans |
| Save branches.csv | Read back and compare shape, types and all values | 8 rows; 4 columns; full match | Keep the checked output |
| Save members.csv | Read back and compare shape, types and all values | 800 rows; 6 columns; full match | Keep the checked output |
| Save items.csv | Read back and compare shape, types and all values | 1200 rows; 6 columns; full match | Keep the checked output |
| Save loans.csv | Read back and compare shape, types and all values | 6000 rows; 19 columns; full match | Keep the checked output |
| Join members | Left join; many-to-one validation; compare IDs and flags | 6000 loans; unmatched: 60; original loan IDs preserved | Keep unmatched loans |
| Join items | Left join; many-to-one validation; compare IDs and flags | 6000 loans; unmatched: 30; original loan IDs preserved | Keep unmatched loans |
| Join branches | Left join; many-to-one validation; compare IDs and flags | 6000 loans; unmatched: 0; original loan IDs preserved | Keep unmatched loans |
| Original fields after joins | Compare all original fields by loan ID and reconcile fines | Full match; fine total: 2112.00; missing fines: 744 | Keep joined details and Unknown item categories |
| Flag overlap | OR masks for affected loans; AND masks for pairwise overlaps | Any flag: 841; quality review: 841; member and item overlap: 0 | Report unique affected loans; avoid adding flag counts |
| Save silver_loan_detail.csv | Read back and compare shape, types and all values | 6000 rows; 32 columns; full match | Keep the checked output |
| Save join_checks.csv | Read back and compare shape, types and all values | 3 rows; 4 columns; full match | Keep the checked output |
| Save flag_summary.csv | Read back and compare shape, types and all values | 11 rows; 2 columns; full match | Keep the checked output |
| Save flag_overlap.csv | Read back and compare shape, types and all values | 55 rows; 3 columns; full match | Keep the checked output |
| Save quality_summary.csv | Read back and compare shape, types and all values | 4 rows; 3 columns; full match | Keep the checked output |
| Two complete runs | Compare tables, saved file hashes and source hashes | Both runs match exactly; raw files unchanged | Use overwrite outputs; no rows appended |
| Helper test: Three date formats | Compare selected inputs with known expected answers | Passed; expected: 3 April 2025; missing date preserved | Keep the tested function; review wider cases separately |
| Helper test: Money conversion | Compare selected inputs with known expected answers | Passed; expected: 7.21, -1.40, 0; missing amount preserved | Keep the tested function; review wider cases separately |
| Helper test: Boolean flags | Compare selected inputs with known expected answers | Passed; expected: True, False, False; bool type | Keep the tested function; review wider cases separately |
| flag_missing_loan_date | Count unique loan IDs with this flag | 0 unique loans | Keep records; interpret the flag using its stated rule |
| flag_missing_due_date | Count unique loan IDs with this flag | 0 unique loans | Keep records; interpret the flag using its stated rule |
| flag_return_before_loan | Count unique loan IDs with this flag | 12 unique loans | Keep records; interpret the flag using its stated rule |
| flag_due_before_loan | Count unique loan IDs with this flag | 0 unique loans | Keep records; interpret the flag using its stated rule |
| flag_negative_fine | Count unique loan IDs with this flag | 6 unique loans | Keep records; interpret the flag using its stated rule |
| flag_high_fine | Count unique loan IDs with this flag | 3 unique loans | Keep records; interpret the flag using its stated rule |
| flag_missing_fine | Count unique loan IDs with this flag | 744 unique loans | Keep records; interpret the flag using its stated rule |
| flag_open_loan | Count unique loan IDs with this flag | 242 unique loans | Keep records; interpret the flag using its stated rule |
| flag_unmatched_member | Count unique loan IDs with this flag | 60 unique loans | Keep records; interpret the flag using its stated rule |
| flag_unmatched_item | Count unique loan IDs with this flag | 30 unique loans | Keep records; interpret the flag using its stated rule |
| flag_unmatched_branch | Count unique loan IDs with this flag | 0 unique loans | Keep records; interpret the flag using its stated rule |
| Any flag, including open loans | Count unique loan IDs covered by the specified mask | 841 loans; 14.0167% of loans | Use unique counts and explain the review scope |
| Any quality flag, excluding open status | Count unique loan IDs covered by the specified mask | 841 loans; 14.0167% of loans | Use unique counts and explain the review scope |
| Unmatched member or item | Count unique loan IDs covered by the specified mask | 90 loans; 1.5000% of loans | Use unique counts and explain the review scope |
| Unmatched member and item | Count unique loan IDs covered by the specified mask | 0 loans; 0.0000% of loans | Use unique counts and explain the review scope |
| Fresh-session execution | Restart Colab and run all cells from the beginning | Previous manual check passed with 6,000 joined loans and 506 Gold rows. | Repeat this manual check after changing the notebook. |
| Rejected input: Invalid date | Run a temporary invalid input and expect ValueError | Passed; Invalid date test: unreadable non-missing dates. | Keep the stopping check; source data unchanged |
| Rejected input: Invalid amount | Run a temporary invalid input and expect ValueError | Passed; Invalid amount test: unreadable or non-finite amounts. | Keep the stopping check; source data unchanged |
| Rejected input: Unknown age band | Run a temporary invalid input and expect ValueError | Passed; Unknown age test: labels are missing from the mapping. | Keep the stopping check; source data unchanged |
| Rejected input: Repeated primary ID | Run a temporary invalid input and expect ValueError | Passed; Repeated ID test: missing or repeated member_id. | Keep the stopping check; source data unchanged |
| Gold CSV read-back | Read the saved CSV and compare all columns and values. | 506 rows and 10 columns. All values matched. | Use the checked CSV in Tableau. |
| Gold group uniqueness | Check month, borrowing branch and item category together. | Duplicate groups: 0. | Keep one row per month, branch and category. |
| Gold count reconciliation | Compare the six saved Gold totals with the loan detail. | All six counts matched. 6,000 loans, 5,746 valid returns and 955 late returns. | Use the counts to recalculate rates across groups. |
| Gold blank late-return rates | Compare blank rates with groups that have no valid returns. | 1 blank rate(s). The blank rates match the groups with no valid returns. | Keep the rate blank when there are no valid returns. |
| December valid return coverage | Recalculate coverage and reconcile return statuses | 397 loans; 230 valid returns; 167 open loans; 0 invalid returns; coverage: 57.93% | Interpret the late return rate alongside coverage. |
| December Silver reconciliation | Recalculate return status from Silver date fields | 5 of 5 measures matched. | Retain the existing return classification rules and investigate source records. |
| December Bronze traceability | Compare individual loan IDs and return dates | 397 loans; 167 missing returns; 0 date differences. | Retain missing return dates and investigate due dates. |
| December outstanding loan classification | Compare due dates with 31 December 2025 | Before: 33; On: 1; After: 133; Missing: 0. | Distinguish open loans from potentially overdue loans. Disclose the reporting date assumption. |
| Monthly branch coverage | Compare registered branches with monthly borrowing activity. | 96 of 96 branch-month combinations present; 0 months with missing activity. | Investigate missing branch activity before interpreting monthly comparisons. |
| Simulated missing branch detection | Temporarily remove B01 from 2025-12 and compare ID validity with branch coverage. | 95 rows removed; 0 invalid IDs; coverage: 87.5%; missing branch: B01; volume reduction: 23.93%. | Retain branch coverage as an additional control alongside branch ID validation. |
| Independent sample verification | Compare five separately calculated return classifications and date differences with the pipeline. | 5 of 5 classifications and date differences matched. One late return out of five valid returns. | Retain the classification rules and test boundary cases missing from the sample. |
| Return classification boundaries | Test six synthetic records using classify_returns(). | All six cases passed, including missing dates and inconsistent borrowing dates. | Keep the reusable function and repeat these tests when changing return rules. |
| Late return rate boundaries | Test zero valid returns, all on-time returns and all late returns. | All three scenarios returned the expected results: NaN, 0% and 100%. | Keep zero-denominator rates undefined to avoid misleading performance comparisons. |
| Zero-denominator investigation | Identify Gold groups without valid returns and reconcile their loan statuses. | One group had one open loan, no valid returns and an undefined late return rate. | Retain the borrowing count and explain the undefined rate in the dashboard. |
| Source record traceability | Compare the selected loan with the original Bronze loan, item and member tables. | Member matched but item did not. The return date and fine were missing in Bronze. The loan was due 21 days after the reference date. | Retain the loan and unmatched item flag. Do not assume a missing fine means zero. |
| Annual unmatched item review | Compare unmatched item counts and rates across months and branches. | 30 of 6000 loans were unmatched (0.50%), involving 27 distinct item IDs across all 12 months and eight branches. | Recommend reviewing the affected IDs and consider a 1% monthly alert threshold. |

## Additional checks – New-month test

These two checks were carried out separately using a copy of the original data. They are not included in the 74 checks for the 2025 dataset.

| Check | Method | Result | Action |
|---|---|---|---|
| New borrowing month | Add one test loan for January 2026 and check the Gold table. | One Gold row and one loan appeared in January 2026. | Keep the new month in the summary. |
| Repeated run with new data | Run the pipeline twice using the same test files and compare the Gold CSV files using SHA-256. | Both files had the same hash. | Keep the current processing rules and test a full month of new data in future. |
