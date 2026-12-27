# Improve 01_combine_and_profile_related_publication_data.ipynb

## Context
The notebook merges the related publications and dataset PIDs files, removes repositories with non-standard fields, flags locators and duplicates, and writes `01_cleaned_related_publications.csv` for notebook 02. It works, but I found some risks to correctness, some gaps in profiling and some clean-up items. Checked against the processed CSVs: 142,830 standard rows, 128,035 cleaned rows, 62 installations.

Existing code checked: `common_functions.safe_merge` (already used). No other function in `dataverse_functions/common_functions.py` applies. I checked the section headings of `pandas_cheatsheet.ipynb`; nothing there replaces the current code.

## Suggested improvements (ranked)

### 2. Profiling gaps (the notebook is named "profile" but profiles little)
- **Per-installation concentration table.** In the cleaned data, DANS Archaeology is 32.2% of rows, Harvard Dataverse 30.7%, and the top two together 63%. Median installation has about 150 rows, the max is 41,191. A table of rows, datasets and share per installation (and the share of rows with `publicationRelationType` filled) would show notebook 02 that totals are driven by two repositories.
- **Relation type is empty in 79.9% of cleaned rows, and 9 of 62 installations have zero values.** The notebook keeps these rows because the installation shows the field, but it can't tell "user left it blank" from "entry was deposited before the field existed". Add a per-installation fill rate and consider a flag column for deposits older than the field. This is the most important analytical gap for the research question.
- **A summary funnel.** Print one table at the end: raw rows, then after each removal (non-standard fields, no locator, duplicates, no relation type field). The `keepRules` loop already prints this, but the earlier removals are not in it.
- **Value counts for the qualifier fields.** Show `publicationIDType` and `publicationRelationType` value counts after cleaning (`issn` has 36k rows, `doi` 32k, which looks worth a look) and check for case variants like `arXiv` vs `arxiv`.
- **Trailing whitespace.** 800 citations, 76 ID numbers and 143 URLs have leading or trailing whitespace. It doesn't create extra duplicates today (I checked: normalized and exact duplicate counts are both 1,786), but strip it in a cleaning step, or at least report it.

### 4. Prose and structure
- Check the hardcoded "36 entries" and "nine repositories" in the RODBUCK markdown against the data with a small assert or an f-string.
- The notebook mixes output formats (`display`, `print`, bare last-line expressions). Use one.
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
