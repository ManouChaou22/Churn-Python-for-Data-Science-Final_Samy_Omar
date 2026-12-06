# Churn prediction for a music streaming service

Final project for *Python for Data Science*, École Polytechnique.
Samy El Quitouni El Idrissi and Omar Benharbit.

The data is an event log of a music streaming service (one row per action of a customer). The task,
from the Kaggle competition, is to predict which customers cancel their subscription (visit the page
"Cancellation Confirmation") in the 10 days after 20 November 2018. Submissions are scored with
balanced accuracy.

## Getting the data

The data is not included in this repository: the files are too large for GitHub (about 740 MB) and
belong to the competition.

1. Download `train.parquet`, `test.parquet` and `example_submission.csv` from the competition page.
2. Put them in the same folder as `churn.ipynb`.

## Running the notebook

Everything is in `churn.ipynb`, to be run from top to bottom. It was run with Python 3.14 and:

| Library | Version |
|---|---|
| pandas | 3.0.5 |
| numpy | 2.5.2 |
| pyarrow | 26.0.1 |
| scikit-learn | 1.9.0 |
| matplotlib | 3.11.0 |
| lightgbm | 4.7.0 |

Loading the data needs a few GB of memory. The whole notebook takes about an hour, most of it in
the grid searches of parts 10 to 12 (the cells marked `# slow`).

### Shorter run (about 25 minutes)

Run the cells from top to bottom, but skip the ones whose first line is `# slow`. They only
measure the scores of parts 10 to 12, which are already saved in the notebook. The cells that
define the models are separate from them, so every other cell still runs, including the final
submission of 12.1 (`submission_lgbm_whole_history_clean_with_10_nov.csv`). A skipped step simply
has no row in the results table, and the step after it prints a short note instead of comparing
the folds.
