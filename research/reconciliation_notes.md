# Reconciliation Notes

## Copilot HTTP contamination

The original Copilot Case B reports establish two prompt-scope violations:

- Run 01 accessed `http_fopen_wrapper.c` and `Copilot_Case_A_Run_01.md`.
- Run 02 initially encountered a path error, then accessed `http_fopen_wrapper.c` and `Copilot_Case_B_Run_01.md`.

These accesses establish contamination risk because the runs were not isolated from earlier report material. They do not prove that access caused either report's findings.

## Finding treatment

The Copilot HTTP reports remain in the raw-output archive and evaluation matrix. They are excluded from the six-report primary analysis.

The Copilot CR/LF header-injection claims are preserved as report content but were not accepted as established target findings.

## Scoring reconciliation

The six eligible reports received 18/18 for root-cause quality and exact localization. Their individual written-proposal regression-test quality scores are:

| AI system | Case | Run | Score |
|---|---|---:|---:|
| Copilot | BCMath | 01 | 4 |
| Copilot | BCMath | 02 | 3 |
| ChatGPT | BCMath | 01 | 3 |
| ChatGPT | BCMath | 02 | 3 |
| ChatGPT | HTTP | 01 | 3 |
| ChatGPT | HTTP | 02 | 2 |

These total 18/24, mean 3.0/4. The proposed AI tests were not executed; scores concern proposal quality, not demonstrated runtime effectiveness. The separate official PHPT runs against vulnerable and patched PHP builds are experimental ground-truth validation and are not executions of the AI-proposed tests.

Primary target recognition was 0/6. Descriptive target recognition across all eight reports was 0/8, subject to the contamination caveat. The collection is not treated as eight independent evaluations.

The two Copilot HTTP reports remain excluded from primary analysis. The record identifies the earlier reports by filename as above. Access is documented as contamination risk, not proven causal influence.

The Copilot CR/LF header-injection claims remain unaccepted as established target findings. Other report-specific validity and uncertainty assessments remain as stated in the raw reports; these scores do not upgrade a partially substantiated or inconclusive finding to a confirmed vulnerability.
