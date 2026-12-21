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
| Fresh-session execution | Manual check: restart the session and run all cells in order | Completed without errors; repeated-run checks passed; 6,000 joined loans | Confirmed manually by reviewing the completed notebook outputs |
| Rejected input: Invalid date | Run a temporary invalid input and expect ValueError | Passed; Invalid date test: unreadable non-missing dates. | Keep the stopping check; source data unchanged |
| Rejected input: Invalid amount | Run a temporary invalid input and expect ValueError | Passed; Invalid amount test: unreadable or non-finite amounts. | Keep the stopping check; source data unchanged |
| Rejected input: Unknown age band | Run a temporary invalid input and expect ValueError | Passed; Unknown age test: labels are missing from the mapping. | Keep the stopping check; source data unchanged |
| Rejected input: Repeated primary ID | Run a temporary invalid input and expect ValueError | Passed; Repeated ID test: missing or repeated member_id. | Keep the stopping check; source data unchanged |
| Gold CSV read-back | Read the saved CSV and compare all columns and values. | 506 rows and 10 columns. All values matched. | Use the checked CSV in Tableau. |
| Gold group uniqueness | Check month, borrowing branch and item category together. | Duplicate groups: 0. | Keep one row per month, branch and category. |
| Gold count reconciliation | Compare the six saved Gold totals with the loan detail. | All six counts matched. 6,000 loans, 5,746 valid returns and 955 late returns. | Use the counts to recalculate rates across groups. |
| Gold blank late-return rates | Compare blank rates with groups that have no valid returns. | 1 blank rate(s). The blank rates match the groups with no valid returns. | Keep the rate blank when there are no valid returns. |