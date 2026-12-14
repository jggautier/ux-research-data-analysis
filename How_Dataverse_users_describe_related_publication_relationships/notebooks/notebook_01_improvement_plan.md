# Improve 01_combine_and_profile_related_publication_data.ipynb

## Context
The notebook merges the related publications and dataset PIDs files, removes repositories with non-standard fields, flags locators and duplicates, and writes `01_cleaned_related_publications.csv` for notebook 02. It works, but I found some risks to correctness, some gaps in profiling and some clean-up items. Checked against the processed CSVs: 142,830 standard rows, 128,035 cleaned rows, 62 installations.

Existing code checked: `common_functions.safe_merge` (already used). No other function in `dataverse_functions/common_functions.py` applies. I checked the section headings of `pandas_cheatsheet.ipynb`; nothing there replaces the current code.

## Suggested improvements (ranked)

### 1. Correctness and reproducibility
- **Stale outputs from "export unless exists".** All three exports (RODBUCK, standard, cleaned) and the `if 'has_locator' not in columns` guards skip silently when a file or column exists. If the cleaning logic changes and the notebook is re-run, the old CSV stays and notebook 02 reads stale data. Fix: write a versioned or dated filename, or add an `overwrite = False` flag that prints a warning (the data-preservation rule only protects `source/`, so overwriting `processed/` is fine). Drop the column guards; recompute the columns every run.
- **Unmatched PIDs are only reported as a boolean.** The merge is a right merge, so a PID missing from the PIDs file gets an empty installation name. That row is later dropped silently by the `isin(repositoriesWithRelationType)` step. Fix: assert that no `dataverse_installation_name` is empty after the merge, and show a few offending PIDs if not. The convoluted `if/else` that sets `relatedPidsNotInPidsFile` can also become a single assert.
- **"Should be 0" checks that don't assert.** The empty-value tables, the metadata-block checks and "Rows with no locator and no qualifier" only print. Turn them into `assert`s so a bad source file stops the run.
- **Hardcoded `nonStandardChildFields`.** Derive it as `publicationChildFieldsList - {the five standard fields}` and assert it equals today's three. A future metadata-blocks export with a new custom field then fails loudly instead of being missed.
- **Check for removed standard fields.** The notebook only handles added fields. Also list installations missing any of the five standard child fields, since they affect locator and relation-type logic too.
- **Hardcoded `/Users/juliangautier/dataverse-functions` path.** Use `Path.home()` like the data path does.

### 2. Profiling gaps (the notebook is named "profile" but profiles little)
- **Per-installation concentration table.** In the cleaned data, DANS Archaeology is 32.2% of rows, Harvard Dataverse 30.7%, and the top two together 63%. Median installation has about 150 rows, the max is 41,191. A table of rows, datasets and share per installation (and the share of rows with `publicationRelationType` filled) would show notebook 02 that totals are driven by two repositories.
- **Relation type is empty in 79.9% of cleaned rows, and 9 of 62 installations have zero values.** The notebook keeps these rows because the installation shows the field, but it can't tell "user left it blank" from "entry was deposited before the field existed". Add a per-installation fill rate and consider a flag column for deposits older than the field. This is the most important analytical gap for the research question.
- **A summary funnel.** Print one table at the end: raw rows, then after each removal (non-standard fields, no locator, duplicates, no relation type field). The `keepRules` loop already prints this, but the earlier removals are not in it.
- **Value counts for the qualifier fields.** Show `publicationIDType` and `publicationRelationType` value counts after cleaning (`issn` has 36k rows, `doi` 32k, which looks worth a look) and check for case variants like `arXiv` vs `arxiv`.
- **Trailing whitespace.** 800 citations, 76 ID numbers and 143 URLs have leading or trailing whitespace. It doesn't create extra duplicates today (I checked: normalized and exact duplicate counts are both 1,786), but strip it in a cleaning step, or at least report it.

### 3. Duplicate-handling clarity
- Replace the `agg` with a nested lambda in `duplicatesByInstallationDf` with a simpler version (filter duplicate rows, then `groupby().nunique()`); delete the commented-out lines.
- The markdown says "the next section flags every row" but the code is in the same cell. Fix the wording, and explain that `duplicate_group_size` is computed over all file columns, including the version number and create time, so an entry repeated across versions is not an exact duplicate.
- Consider a second, looser duplicate check (same `dataset_pid` + locators, ignoring version columns) and report how many it finds.

### 4. Prose and structure
- Title cell says "combines two CSV files", but the notebook reads three. The "Set directory" cell says "three source files". Make them consistent.
- Typos and wording: "Expport", "three columns are added", "the other nine repositories that has", "location child fields" (should be "locator"), "folks managing". Check the hardcoded "36 entries" and "nine repositories" in the RODBUCK markdown against the data with a small assert or an f-string.
- The notebook mixes output formats (`display`, `print`, bare last-line expressions). Use one.
- Wrap the long `print` lines (cell `cab9a4c0`, `1cc3f453`) to 80 characters per your style rules.
- No tqdm is needed (no long loops).
- Imports are already in the first cell; `os.path.join` and `Path` are both used. Pick one.

### 5. Optional follow-ups
- Move the repeated "export unless exists" block into a helper in `dataverse_functions/common_functions.py` (for example `save_csv_if_new(df, path, overwrite=False)`) since three cells repeat it.
- The 50–60 MB CSVs could also be written as Parquet to keep dtypes, but that conflicts with the CSV/utf-8-sig convention, so I'd skip it unless you want it.

## How I'd carry it out
Per your notebook rules: show an outline first, edit only with `NotebookEdit`, leave outputs cleared, and don't run API calls (none are involved). Start with sections 1 and 2; they change results. Sections 3 and 4 are safe wording and tidy-up edits.

## Verification
- Run the notebook top to bottom in Jupyter (you run the cells) and confirm every new assert passes.
- Confirm cleaned row count is still 128,035 and standard row count 142,830, unless a change deliberately alters them.
- Re-run with an existing output file to confirm the overwrite flag behaves as intended.
