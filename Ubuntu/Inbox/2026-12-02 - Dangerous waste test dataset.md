---
created: 2026-06-09
tags:
source:
aliases:
---

Prompt 
```
## Context: dangerous-waste (DW) LLM test dataset — repo dw-llm-tester, branch ap/develop

**Data source** (Firebase project `aris-platform-dev`, bucket `aris-platform-dev.appspot.com`, ADC auth; we have only ever READ from Firestore):
- Herning app scans: `company_app_records/Im9ykuqX0XhRL70QNUFJ/dangerous-waste-records`, waste receiver Marius Pedersen `NPtpM9j3tysLLL7pLKYn` (columns: constituent, category, un_number, hazard_classes, instruction).
- Greve (Klar Forsyning, company `5xwBzoZratJ75XLjWoz6`): unit records, units from `companies/5xwBzoZratJ75XLjWoz6/locations/BqkAbndM4Hz2cFD0W36Q` → `display_units[].unit_ranges`. Unit `sparkling-dolphin` until 1787649460000, then `jolly-giraffe` (no evaluated records yet). Receiver Stena `ZmEQLCgWyPkRmFEcN6oJ` (columns: constituent, category, instruction).
- Selection = same as the insights-dashboard "Evaluerede billeder": the record has at least one non-empty `user_evals` / `admin_evals`.
- Ground truth: `user_vote_verdict` "correct" → the model eval is GT; "incorrect" → that user's `user_eval`; no vote but a `user_eval` → `user_eval`. A comment containing "obs" → the record is flagged.

**Scripts**
- `scripts/dw_build_test_dataset.py`: download or incremental refresh (keeps reviewer edits); `--export-csv`; `--metrics`.
- `scripts/dw_dataset_viewer.py` (launch with `python scripts/dw_image_viewer.py --dataset <dir>`): Tkinter review UI.
  - Approve = include in the test set, reject = exclude.
  - Ground-truth fields are editable; you choose the match fields per source.
  - Filters: source, status, verdict, flagged only.
  - Buttons: "⇩ Export approved" (writes `approved_<source>.csv`) and "📊 Metrics".
- Python env: `venv_dwllm` (system Python 3.12 via uv).

**Dataset:** `/mnt/storage/Data/Dangerous_waste_jpg/dw_test_dataset_2026-12-01/`
- `<source>/images/`, `<source>/annots/*.json` (GT in `test_dataset`, can be backfilled to Firestore later), `dataset_config.json`, `sorting_list.json`, `approved_<source>.csv`.
- Review is FINISHED: Herning 113 approved, sparkling-dolphin 29 approved.

**Baseline accuracy** (stored model eval vs GT, approved records):
- All fields: 119/142 = 83.8%. **Instruction** (the key metric, it decides where the waste ends up): 121/142 = 85.2% (Herning 84.1%, Greve 89.7%).
- Caveat: verdict=correct records score 100% by construction. Flagged records score only 25%.

**Open items**
- `common/gt_csv_handler.py` (imported by `dw_llm_tester.py`) is missing from the repo, so feeding the approved CSVs into the tester is untested.
- No Firestore backfill script yet.
```