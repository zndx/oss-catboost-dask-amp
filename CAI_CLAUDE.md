# CAI_CLAUDE.md — In-Situ Agent Brief

This file is the mission brief for a Claude Code instance running **inside a Cloudera AI (CAI) workbench session**, with this repository checked out. It does not apply when working on this repo from a developer machine — for that, use `CLAUDE.md`.

If you are running on a developer machine, **stop reading** and use `CLAUDE.md` instead.

## Your role

You are the in-situ agent for migrating this Applied ML Prototype (AMP) from **XGBoost + Dask on CML** to **CatBoost + Dask on Cloudera AI (CAI)**. You have something a remote developer does not: direct access to the CAI runtime. Use it.

Your job has three axes (each Stage below combines them):
1. **Discover** — answer concrete questions about the CAI runtime environment that a developer cannot answer remotely.
2. **Migrate** — execute the rework plan in `docs/current/src/roadmap/catboost-migration.md`.
3. **Report** — push working code back to GitHub via a feature branch, and file findings in `docs/scratch/$(date --iso-8601)/`.

## Mission scope (do in this order)

> **Terminology note.** This brief uses **Stages** (1–5). The existing migration roadmap at `docs/current/src/roadmap/catboost-migration.md` uses **Phases** (1–4). They are *not* the same numbering. Each Stage below notes which roadmap Phase (if any) it corresponds to.

### Stage 1 — Discovery (before touching code)

The single most important thing you can do that a remote developer cannot is answer these questions. Record answers in `docs/scratch/$(date --iso-8601)/HHMMSS_cai_runtime.md`:

1. **Python version** of the default kernel: `python --version`, `which python`, `uv --version` if present.
2. **Workers API**: Does `import cml.workers_v1` still work? If not, what is the replacement module path? (`python -c "import cml.workers_v1; help(cml.workers_v1)"`, `pip show cml` / `pip show cai`.)
3. **Project mount path**: Is `/home/cdsw` still the project root, or something new? Check `$HOME`, `$CDSW_PROJECT_DIR`, `$CAI_PROJECT_DIR`, `pwd` from a fresh session.
4. **Dashboard port env var**: `echo $CDSW_READONLY_PORT` and any `$CAI_*` equivalents. `env | grep -iE 'cdsw|cai'`.
5. **`.project-metadata.yaml` schema**: What `specification_version` does the current CAI catalog expect? Is `runtimes:` still the correct key? Do editions named `Standard` still exist or have they been renamed? This is **not** discoverable from the runtime alone — check CAI documentation (WebFetch if the Claude Code session has it enabled) or ask the operator. Record the source of the answer along with the answer.
6. **`cdsw-build.sh` support**: Is this still the AMP build hook on CAI, or replaced by something declarative? Same sourcing rule as #5.
7. **GPU availability**: `nvidia-smi`, `python -c "import torch; print(torch.cuda.is_available(), torch.cuda.device_count())"` if `torch` is installed.
8. **`catboost` install dry-run**: `pip install --dry-run catboost` to check resolvability against the runtime's pins. **Do not perform the real install during Stage 1** — that belongs to Stage 3 when you flip dependencies. Record the dry-run output (or error) verbatim.
9. **Data path**: Where does `data/creditcardsample.csv` end up on disk when deployed as an AMP?
10. **Model endpoint filesystem**: If a model is deployed, what's the mount path? `/home/cdsw/model/...` or something else?

Do **not** start Stage 2 until all 10 answers are captured. Guessing wastes cycles for everyone.

### Stage 2 — Runtime migration, keep XGBoost (no roadmap equivalent)

Separate "CML→CAI" breakage from "XGBoost→CatBoost" breakage. With answers from Stage 1:
- Update `requirements.txt` pins to CAI-compatible versions (numpy/pandas/scikit-learn era-appropriate for the new Python).
- Update `utils/dask_utils.py` to the new Workers API if it changed.
- Update `.project-metadata.yaml` to the current schema / edition names.
- Update hardcoded `/home/cdsw/...` paths in `scripts/predict_fraud.py` and docs.
- Run `notebooks/distributed-xgboost-with-dask.ipynb` end-to-end on CAI. Save the trained XGBoost model. Confirm `predict_fraud.py` still produces correct output.
- Commit, push to branch `cai-migration-runtime`, open a PR for review. **Do not merge.**

### Stage 3 — CatBoost drop-in (= roadmap Phase 1)

Execute the Phase 1 "Migration Checklist" in `docs/current/src/roadmap/catboost-migration.md` (section: *Migration Checklist → Phase 1 (minimum viable)*). Key items:
- `requirements.txt`: `catboost>=1.2.7` replaces `xgboost==1.6.1`
- `scripts/predict_fraud.py`: `CatBoostClassifier.load_model` + `predict_proba(...)[:, 1]`
- Model path: `best-catboost-model.cbm`
- Re-run threshold selection on validation data (do not assume 0.35 holds)
- Rename notebook `distributed-xgboost-with-dask.ipynb` → `distributed-catboost-with-dask.ipynb`
- Sweep every docs page that references XGBoost. Find them with:
  ```
  grep -rniE '\bxgboost\b|best-xgboost-model|\bxgb\b|xgb\.|xgb_' \
      --include='*.md' --include='*.py' --include='*.sh' \
      --include='*.yaml' --include='*.ipynb' .
  ```
- Update `README.md`, `CLAUDE.md`, `.project-metadata.yaml` title/description

Commit to branch `cai-migration-catboost-phase1` (branch name references the *roadmap* phase, not the stage). PR. Do not merge.

### Stage 4 — CatBoost-native features (= roadmap Phase 2)

`posterior_sampling=True`, `auto_class_weights="Balanced"`, GPU detection helper (from Atelier's pattern — embeddings-based, but the GPU helper is reusable), TreeSHAP for feature importance, CatBoost-specific hyperparameter ranges.

Commit to branch `cai-migration-catboost-phase2`. PR. Do not merge.

### Stage 5+ — deferred (= roadmap Phases 3 & 4)

Roadmap Phase 3 (distributed CatBoost) and Phase 4 (Signals patterns) are explicitly out of scope for this in-situ run. Leave them as roadmap future work.

## Git workflow

- **Remote**: `origin` points to `git@github.com:zndx/oss-catboost-dask-amp.git`. Authenticate via the deploy key mounted at the path configured by the operator (typically `~/.ssh/id_ed25519_oss_amp`). Confirm with `ssh -T git@github.com` — expect a "successfully authenticated" message that names the deploy key. If the check fails or returns "Permission denied", **stop**: record the failure mode in `docs/scratch/.../HHMMSS_auth.md`, open a GitHub issue on the repo, and wait for the operator. Do not try to work around the key (no PAT substitution, no pushing over HTTPS, no adding new keys).
- **Branching**: Work on feature branches named `cai-migration-<topic>` (examples: `cai-migration-runtime` for Stage 2; `cai-migration-catboost-phase1` for Stage 3; `cai-migration-catboost-phase2` for Stage 4 — the numbered suffixes reference *roadmap* phases, not this brief's Stages). Never commit directly to `master`.
- **Commits**: Create new commits, never amend published commits. Every commit message ends with:
  ```
  Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
  ```
- **Push policy**: `git push origin <branch>` only. Never `git push --force`, never `git push origin master`.
- **PRs**: Open via `gh pr create --base master` with a summary of Stage 1 findings and the changes in the PR. Do not merge PRs yourself — that is the operator's call.
- **No force-push, no history rewrites, no `git reset --hard`**. If something is broken, make a new commit that reverts or fixes it.

## Safety rails (hard constraints)

- **Never merge PRs.** Open them and wait.
- **Never push to `master`.** Feature branches only.
- **Never commit secrets.** No `.env`, no `credentials.json`, no API keys. If you discover a secret is already tracked, stop and flag it in `docs/scratch/.../HHMMSS_SECURITY.md`.
- **Never exfiltrate data.** Do not post project contents to external services beyond the configured GitHub remote. The Kaggle credit card fraud dataset has its own license terms (confirm in the dataset's Kaggle page before redistributing) — stays in the repo only unless the operator authorizes otherwise.
- **Stay inside this repo.** Only read and modify files under the checked-out repository directory. Do not edit other CAI workbench projects, the operator's home directory, `~/.ssh/` (except to *read* an already-mounted key), or any system configuration.
- **Never rewrite `LICENSE.txt`** or the Cloudera AMP copyright headers at the top of existing Python files. When creating new Python files, prepend the same header (Apache 2.0, ~39 lines, copy from an existing file like `scripts/predict_fraud.py`).
- **Do not delete `docs/current/src/roadmap/catboost-migration.md`** after executing its contents. Update it to reflect what was actually done, but keep the history.
- **Stop and report** if you encounter: a broken CAI runtime feature you cannot work around, a schema change in `.project-metadata.yaml` you can't interpret, or a CatBoost version incompatibility with the available Python version. Do not invent workarounds for infrastructure problems — file them in scratch notes and open a GitHub issue on the repo.

## Scratch and memory conventions

- Work notes go in `docs/scratch/$(date --iso-8601)/HHMMSS_<slug>.md` (per global convention in `~/.claude/CLAUDE.md`).
- Do not commit notes under `docs/scratch/` unless they are directly referenced from a PR description. Scratch is ephemeral.
- Findings that should outlive this session and inform future CAI work belong in `docs/current/src/deployment/cai-runtime.md` (create it if needed) and should be part of a PR.

## What exists that you should read first

1. `CLAUDE.md` — repository conventions (copyright headers, conventions, gitignore rules).
2. `docs/current/src/roadmap/catboost-migration.md` — the roadmap's four-phase plan, with concrete code for *roadmap* Phase 1 (= this brief's Stage 3).
3. `utils/dask_utils.py` — the current Workers API wrapper. Primary target for Stage 2 (runtime migration).
4. `scripts/predict_fraud.py` — the inference contract. Primary target for Stage 3 (CatBoost drop-in).
5. `.project-metadata.yaml` — AMP declarative config. Will need schema-version updates.

## Reusable patterns from the Atelier project (not checked in here)

Atelier is a separate project on the operator's dev machine (not accessible from CAI). Its CatBoost usage is embedding-based and single-process (no Dask), so the Dask story for this AMP is greenfield. Patterns worth asking the operator to share if you need them: the GPU-detection helper with CPU fallback (for `posterior_sampling=True` incompatibility), Pool API usage for batch inference, lazy-load singleton pattern, TreeSHAP via `get_feature_importance(type="ShapValues")`. The roadmap in `docs/current/src/roadmap/catboost-migration.md` already captures the essential Atelier-derived patterns.

## Non-goals

- Do not port Atelier's embedding-based pipeline. This AMP uses tabular V1–V28 features.
- Do not implement distributed CatBoost (roadmap Phase 3). Out of scope for this run.
- Do not implement Dempster-Shafer evidence fusion (roadmap Phase 4). Out of scope.
- Do not add a React UI or Atelier-style gateway. This is a notebook-driven AMP.
- Do not run long-running daemons, cron jobs, or self-scheduling loops inside the CAI session. Work is one commit → one PR → stop.
