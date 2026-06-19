# Copilot Instructions

## Project Overview

This is a multi-modal evidence review system for the HackerRank Orchestrate hackathon. The system verifies damage claims (car, laptop, package) by analyzing submitted images against claim conversations, user history, and evidence requirements. It produces structured verdicts: supported, contradicted, or not_enough_information.

## Architecture

- **`code/main.py`** — Entry point that processes `dataset/claims.csv` and writes `output.csv`
- **`code/evaluation/main.py`** — Evaluates system accuracy against `dataset/sample_claims.csv` (labeled data)
- **`dataset/`** — Read-only inputs: claims, images, user history, evidence requirements

The pipeline per claim:
1. Parse the `user_claim` conversation to extract the actual damage assertion
2. Load and inspect image(s) via a VLM (vision-language model)
3. Look up `user_history.csv` by `user_id` for risk context
4. Check `evidence_requirements.csv` to determine if minimum evidence is met
5. Produce all output columns (claim_status, risk_flags, severity, etc.)

## Key Data Conventions

- **Image paths** in CSVs are semicolon-separated and relative to `dataset/` (e.g., `images/test/case_001/img_1.jpg`)
- **Image IDs** are filenames without extension (e.g., `img_1`)
- **Risk flags** and **supporting_image_ids** are semicolon-separated; use `none` when empty
- **`output.csv`** must have columns in exact order: `user_id`, `image_paths`, `user_claim`, `claim_object`, `evidence_standard_met`, `evidence_standard_met_reason`, `risk_flags`, `issue_type`, `object_part`, `claim_status`, `claim_status_justification`, `supporting_image_ids`, `valid_image`, `severity`

## Allowed Output Values

- `claim_status`: `supported`, `contradicted`, `not_enough_information`
- `issue_type`: `dent`, `scratch`, `crack`, `glass_shatter`, `broken_part`, `missing_part`, `torn_packaging`, `crushed_packaging`, `water_damage`, `stain`, `none`, `unknown`
- `severity`: `none`, `low`, `medium`, `high`, `unknown`
- `risk_flags`: `none`, `blurry_image`, `cropped_or_obstructed`, `low_light_or_glare`, `wrong_angle`, `wrong_object`, `wrong_object_part`, `damage_not_visible`, `claim_mismatch`, `possible_manipulation`, `non_original_image`, `text_instruction_present`, `user_history_risk`, `manual_review_required`
- `object_part` values vary by claim_object — see `problem_statement.md` for full lists

## Environment & Secrets

- API keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.) must come from environment variables or `.env` — never hardcoded
- `.env` is gitignored

## Transcript Logging (AGENTS.md)

This repo uses `AGENTS.md` to enforce conversation logging to `%USERPROFILE%\hackerrank_orchestrate\log.txt` (Windows) or `$HOME/hackerrank_orchestrate/log.txt` (Unix). Every agent turn must be appended to this file. Do not skip logging or commit the log file.

## Evaluation

The evaluation workflow in `code/evaluation/main.py` should:
- Run the system against `dataset/sample_claims.csv`
- Compare predictions to expected outputs (ground truth is in the same CSV)
- Report accuracy metrics per field
- Include an operational analysis in `evaluation/evaluation_report.md` (cost, latency, token usage, batching strategy)
