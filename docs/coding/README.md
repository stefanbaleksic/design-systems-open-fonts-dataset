# Coding documentation: Design System Open Fonts Dataset

This folder documents how a sample of this dataset was coded independently by four coders (two human, two AI), reviewed by one independent human reviewer, and how disagreements were resolved. It belongs to the master thesis "Dizajn sistem kao softverski artefakt" (S. B. Aleksić, 2027).

The protocol documents and forms are in Serbian, the language in which they were used. They are published as they were used; nothing was translated or rewritten.

## What was coded

- Items: F1, F2
- Units: AI coders: 112 npm packages with 904 font-family declarations; human coders: a sample of 30 packages with 222 declarations
- Protocol: codebook v0.2, locked 12 Dec 2026; the codebook was not changed after locking
- Coders: Koder A and Koder B (human), ChatGPT (model gpt-6.2-sol via OpenAI Codex CLI 0.177.1, medium reasoning) and Qwen 3.6 (35b) (local, Ollama, temperature 0, seed 42, context 32,768 tokens)
- Reviewer: one independent human reviewer (Recenzent)
- Disagreement resolution: in writing, 14 Dec 2026

People are identified by role only (Koder A, Koder B, Recenzent). The assignment keys that link form rows to coders are not published.

## Files

| Path | Content |
|---|---|
| `forms/Obrazac_Koder_A.xlsx` | Empty coding form, Koder A |
| `forms/Obrazac_Koder_B.xlsx` | Empty coding form, Koder B |
| `forms/Obrazac_Recenzent.xlsx` | Empty reviewer form (first package) |
| `forms/Obrazac_Recenzent_supplement.xlsx` | Empty reviewer form (supplementary package) |
| `forms/Zapisnik_neslaganja_Fontovi.xlsx` | Disagreement record as handed to the participants: values of A, B and the reviewer are filled in, the decision columns are empty |
| `protocol/codebook_v0.2.txt` | Codebook (final, locked version) |
| `protocol/instructions_ai_coders.txt` | Instructions given to the AI coders (prompt text) |
| `protocol/instructions_disagreement_resolution.txt` | Instructions for the disagreement-resolution session |
| `protocol/instructions_human_coders.txt` | Instructions for the two human coders |
| `protocol/instructions_reviewer.txt` | Instructions for the reviewer (first package) |
| `protocol/instructions_reviewer_supplement.txt` | Instructions for the reviewer (supplementary package with disputed items) |
| `protocol/history/codebook_v0.1.txt` | Earlier version, kept as the change record |
| `protocol/history/instructions_ai_coders_v0.1.txt` | Earlier version, kept as the change record |
| `results/agreement_by_item.csv` | Raw agreement and Cohen kappa per item for the six coder pairs |
| `results/ai_coders_first_measurement_T1.md` | Notes on the first measurement of the two AI coders (T1) |
| `results/codes_four_coders.csv` | Codes of the four coders for every unit and item (before disagreement resolution) |
| `results/disagreement_resolution_record.csv` | Sheet "Zapisnik" of the completed record as CSV |
| `results/disagreement_resolution_record.xlsx` | Completed disagreement record: final value, evidence, reasoning, and whether the outcome depends on the reading of the codebook |
| `results/reviewer_comparison.csv` | Reviewer decisions beside the codes of the four coders |

## How agreement was computed

- `raw_agreement` counts units on which both coders gave the same value, out of all units (`n_units`).
- Cohen kappa is computed per item for each of the six pairs. Pairs in which either coder gave "nejasno" (unclear) are left out of kappa (`n_in_kappa`) and remain in the raw count.
- Kappa was computed before the disagreements were resolved. The working threshold of 0.70 was set by the author before measurement; it is not a general standard.
- With very uneven distributions kappa can be low although raw agreement is high; read both columns.

## Summary (two human coders, before resolution)

On the sample of 222 declarations: F1: 220 of 222 identical, kappa 0.983; F2: 217 of 222 identical, kappa 0.968.

Disputed items resolved: 7; in 3 of them the outcome depended on the reading of the codebook. The final values are therefore not a gold standard.

## What is not included

- The text snapshots (corpus) given to the coders: they are copies of third-party pages and repositories. The unit identifiers in the forms name the sources.
- The filled-in forms of individual coders and of the reviewer as separate files. Their codes are in `results/codes_four_coders.csv` and `results/reviewer_comparison.csv` under role labels.
- The assignment keys, the names of coders and reviewers, and self-reported working times.
- The raw JSON answers of the AI coders.
- Notes on the first AI measurement (T1) are in `results/ai_coders_first_measurement_T1.md`. The AI codes for all 904 declarations are summarised there; only the 222 declarations of the human sample are in `results/codes_four_coders.csv`.
- The AI codes for all 904 declarations (first measurement): only the 222 declarations of the human sample are in `results/codes_four_coders.csv`, so the AI–AI kappa in that file (sample) differs from the value reported for all 904 declarations.

## Integrity

SHA-256 of the locked codebook file as used in coding: `d25222b6ea5890f0db92e1c22693c50c2a0dd053c7145b12f4029e959f9faaa2`. The published copy is byte-identical to that file.

Licence: as stated in this repository for data and documentation.
