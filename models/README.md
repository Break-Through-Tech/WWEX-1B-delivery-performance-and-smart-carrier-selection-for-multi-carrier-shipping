# `models/`

Model training and evaluation notebooks live here — one notebook per model
(or closely related group of models, e.g. a point-vs-quantile comparison).

## Convention

- **Read from `../notebooks/engineered_features.csv`.** Generate it first by
  running `notebooks/clean_data.ipynb` locally (see `notebooks/README.md` —
  that file is gitignored, not committed). Don't re-derive your own cleaned
  dataset in a model notebook; every model should be trained on the same
  pipeline output so results are comparable.
- **Target column is `transit_days`** unless the notebook says otherwise.
- **Report a baseline.** At minimum, MAE against `promised_days` (i.e. "how
  good is just trusting the promised delivery date"), so a model's MAE means
  something on its own.
- **Use a held-out split that isn't reused for tuning.** If you tune
  hyperparameters, do it against a validation split and report final numbers
  on a separate test split you haven't touched.
- **Name the file after the model**, e.g. `catboost_transit.ipynb`,
  `lgb_transit.ipynb`.

## `*_is_late.ipynb` — late-delivery classification (Track B)

`catboost_is_late.ipynb`, `lgb_is_late.ipynb` and `logreg_is_late.ipynb` each predict
`is_late` (`1` if `transit_days > promised_days`, else `0` — the complement of
`delivered_on_time`), on the same 70/15/15 split (`SEED = 1234`) and feature set as the
transit-time notebooks, minus `transit_days`/`delivered_on_time` themselves (leakage).
Each one ran its own ~1000-draw random hyperparameter search, selected by PR-AUC on
validation (late shipments are ~27% of rows, so PR-AUC is more informative than
ROC-AUC here).

`is_late_model_comparison.ipynb` refits all three with their winning hyperparameters on
the exact same split and scores them head-to-head. **CatBoost won** (PR-AUC 0.769 vs.
LightGBM's 0.766 and logistic regression's 0.736) and is the one to build on for
carrier lateness-risk ranking; the other two are kept for the record but shouldn't be
extended further.
