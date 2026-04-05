# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cloudera Applied Machine Learning Prototype (AMP) demonstrating distributed XGBoost training using Dask on Cloudera Machine Learning (CML). The use case is credit card fraud detection with a memory-constrained distributed computing approach. This is a notebook-driven educational/prototype project — not a standalone application.

## Setup and Dependencies

```bash
pip install -r requirements.txt
```

This installs pinned dependencies (dask 2022.5.1, xgboost 1.6.1, scikit-learn 1.0.2, etc.) and the local `utils` package via `setup.py` (`-e .` in requirements.txt).

Requires Python 3.9+ and a CML runtime with JupyterLab. The `cml.workers_v1` API is only available inside CML sessions.

## Architecture

**Notebooks** (`notebooks/`) are the primary deliverables:
- `dask-intro.ipynb` — Introduction to Dask concepts
- `distributed-xgboost-with-dask.ipynb` — Full ML pipeline: data loading, feature engineering, train/dev/val split, baseline model, distributed XGBoost hyperparameter tuning, threshold selection, model saving

**Utility library** (`utils/dask_utils.py`) wraps the CML Workers API (`cml.workers_v1`) to orchestrate Dask clusters. Key entry point is `run_dask_cluster()` which launches a scheduler worker, obtains its TCP address, then launches N Dask worker nodes pointing at that scheduler. The dashboard port comes from the `CDSW_READONLY_PORT` environment variable.

**Inference** (`scripts/predict_fraud.py`) loads a serialized XGBoost Booster from `/home/cdsw/model/best-xgboost-model`, applies a threshold of 0.35, and returns binary fraud classification via `predict_fraud(args)` where `args` must contain a `features` key with a 29-element numpy array. This runs standalone without Dask.

**CML AMP config** (`.project-metadata.yaml`) declares runtime and a dependency installation job (`scripts/install_dependencies.py`). Build script for model endpoints is `cdsw-build.sh` (runs `pip3 install -r requirements.txt`).

**CML-specific scripts**: `scripts/install_dependencies.py` uses CML's `!pip3` shell escape syntax — it is not valid standard Python. It is meant to run inside a CML session/job.

## Conventions

- All Python files include a Cloudera AMP copyright/license header (Apache 2.0, ~39 lines). Maintain this in new files.
- No test framework exists — validation is done by running the notebooks on CML.
- The `data/creditcardsample.csv` is a ~50MB sample of Kaggle credit card fraud data; the real dataset would be much larger.
- Trained models are saved to `model/`.
- The `.gitignore` excludes all dotfiles (`.*`) except `.gitignore` itself. Be aware that `.project-metadata.yaml` is tracked despite this pattern (it was added before the rule). New dotfiles will be silently ignored by git unless explicitly excepted.

## Developer's Guide

Full architecture reference, data/model specifications, deployment contracts, and validation rules are documented in `docs/current/` (mdbook). Published at https://rhill-cldr.github.io/CML_AMP_Dask_on_CML/. Build locally with `cd docs/current && mdbook build`.
