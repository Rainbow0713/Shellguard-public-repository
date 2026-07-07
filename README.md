# Shellguard-public-repository
# ShellGuard JISA Reproducibility Repository

This repository is a public-release package for the ShellGuard/JISA submission and the related thesis and AgentDojo evaluation materials.

ShellGuard is a decode-aware pre-execution gate for indirect prompt injection in LLM-agent pipelines. The package collects the code, processed result tables, figure-generation assets, AgentDojo integration code, and audit reports that are available locally as of 2026-07-08.

## Release status

**Status: repository-ready local package, not yet an archived public release.**

The package is suitable for upload to GitHub, OSF, Zenodo, Figshare, or Mendeley Data after the author confirms the remaining metadata listed in `RELEASE_CHECKLIST.md`.

No DOI, publication URL, license grant, or model/API parameter was fabricated. The public archive DOI should be filled only after the archive has actually been created.

## Contents

- `src/`: ShellGuard runtime and BIPIA screening code from the thesis project.
- `scripts/`: evaluation, aggregation, figure-generation, and environment-check scripts.
- `agentdojo_shellguard/`: AgentDojo integration layer, provenance tracking, policy audit, and worker client code.
- `agentdojo_scripts/`: AgentDojo run and analysis scripts.
- `data/results/`: processed CSV/JSON/Markdown result tables copied from the thesis project.
- `data/agentdojo_analysis/`: processed AgentDojo summary tables and audit reports.
- `figures/`: publication and thesis figures available for release.
- `docs/`: reproducibility notes, result schema, JISA audit reports, and release metadata.

## Excluded from this package

The builder intentionally excludes files that are large, private, or not appropriate for direct public release:

- `.env`, API keys, local credentials, and shell history.
- Python virtual environments, `__pycache__`, `.DS_Store`, and build caches.
- Raw embedding cache JSON files and SQLite caches.
- Trained binary model/cache artifacts such as `.joblib` and `.sqlite3`.
- Large BIPIA parquet files. Recreate or obtain them from the upstream BIPIA source according to its license.
- Raw AgentDojo run logs that may contain full prompts or API traces.
- Third-party repository clones; install upstream projects through their official sources.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Run a no-API smoke check:

```bash
python scripts/check_thesis_environment.py --output-dir results/thesis_env_check_public
python scripts/run_action_policy_simulation.py --output-dir results/action_policy_public
python scripts/run_extended_attack_variants.py --output-dir results/extended_attack_public
python scripts/run_mini_agent_policy_eval.py --output-dir results/mini_agent_public
```

Some BIPIA and embedding experiments require external datasets or API keys. See `docs/reproducibility_notes.md` and `docs/data_card.md`.

## Citation

Use `CITATION.cff` after the authors fill the final repository URL and archived DOI. Until then, cite the manuscript and this repository package as an unpublished reproducibility artifact.
