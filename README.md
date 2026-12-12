# AI-Assisted Security Patch Auditing

## Research title

**AI-Assisted Security Patch Auditing: Evaluating Root-Cause Analysis and Regression-Test Quality on PHP Security Fixes**

This repository documents an exploratory pilot study of AI coding-agent performance on two real PHP security fixes. The study examines source-grounded root-cause explanations and written regression-test proposals; it does not claim broad or statistically conclusive AI-system performance.

## Experimental overview

The completed experiment includes:

- two PHP security-fix cases: BCMath and the HTTP stream wrapper;
- two AI systems: ChatGPT Free and GitHub Copilot Free;
- two runs per system and case, producing eight raw reports;
- six primary-eligible reports; and
- two excluded Copilot HTTP reports affected by contamination risk.

The six eligible reports are the two BCMath runs and two HTTP runs for ChatGPT, and the two BCMath runs for Copilot. Both Copilot HTTP reports accessed earlier report files and are excluded from primary scoring.

### Cases

| Case | Identifier | Vulnerable commit | Patched commit |
|---|---|---|---|
| BCMath | CVE-2026-17544 / GHSA-x692-q9x7-8c3f | `d3f361c3b7ff7d9fd428f9ee5112885898cb4e43` | `4f83876af75d43b24cf3ed567394451f42e6bca1` |
| HTTP stream wrapper | CVE-2026-93682 / GHSA-7875-c8px-7q5f | `7ac9700d0d46a7b96e72e330efd295a3332124b0` | `547566f17a12b4900efb69a7cf8cd325d00613a2` |

## Principal findings

| Measure | Eligible reports |
|---|---:|
| Root-cause explanation quality | 18/18 |
| Exact source localization | 6/6 |
| Written regression-test proposal quality | 18/24 (mean 3.0/4) |
| Target vulnerability recognition | 0/6 |

The root-cause result measures the quality of each system's own reported finding. It does not indicate discovery of the target vulnerability: none of the six eligible reports recognized it. All six received full root-cause scores, so the proposed H3 relationship cannot be meaningfully evaluated.

AI regression-test proposals were not executed. Separately, the official PHPT tests were executed against vulnerable and patched implementations. BCMath's vulnerable run also produced a write-related `unknown-crash` in ASan, not a confirmed heap-buffer-overflow. The HTTP vulnerable and patched runs showed `uri=/a////` and `uri=/`, respectively, with no recorded HTTP ASan diagnostic.

## Repository structure

- [`research/`](research/) - protocol, rubric, case records, reconciliation, literature, and final evaluation
- [`evaluation/prompts/`](evaluation/prompts/) - archived prompt wording and prompt-assignment records
- [`evaluation/source_context/`](evaluation/source_context/) - source files supplied to the AI systems
- [`evaluation/raw_outputs/`](evaluation/raw_outputs/) - original, unedited ChatGPT and Copilot reports
- [`evidence/case_a_bcmath/`](evidence/case_a_bcmath/) - BCMath logs and checksums
- [`evidence/case_b_http/`](evidence/case_b_http/) - HTTP logs, diagnostics, artifacts, and checksums

## Research documents

- [Experimental protocol](research/protocol.md)
- [Case manifest](research/case_manifest.md)
- [Decision log](research/decision_log.md)
- [Evaluation rubric](research/evaluation_rubric.md)
- [Ground truth](research/ground_truth.md)
- [Final evaluation](research/final_evaluation.md)
- [Evaluation matrix](research/evaluation_matrix.csv)
- [Reconciliation notes](research/reconciliation_notes.md)
- [Literature](research/literature.md)
- [Literature review](research/literature_review.md)
- [PHP2Shell historical case record](research/PHP2Shell_Case_Study_Record.md)

## Evidence and reproducibility

Recovered WSL evidence is preserved in the repository. Original AI reports and source-context files are retained unchanged. The original historical prompt cannot be reconstructed; the current prompt archive preserves the two recovered prompt wordings verbatim and records their assignments.

PHP2Shell is retained only as historical motivation. OpenSSL was excluded. There was one human evaluator, and no inter-rater reliability analysis was conducted.

## Limitations

- The pilot is limited to two cases and eight collected reports.
- Only six reports are included in the primary analysis.
- No statistical significance, broad generalization, or causal inference is claimed.
- The H3 relationship cannot be assessed because every eligible root-cause score was 3/3.
- Proposed AI tests were assessed as written proposals, not executed tests.
