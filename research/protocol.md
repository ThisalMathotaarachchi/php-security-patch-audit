# Experimental Protocol — Completed Exploratory Pilot

**Status:** Finalized description of the completed experiment
**Amendment date:** 2026-12-12

## 1. Research objective

This exploratory pilot examined whether AI coding-agent systems can provide source-grounded root-cause explanations and written regression-test proposals for real PHP security fixes.

The research investigated:

1. the quality and accuracy of the AI systems' reported root-cause explanations; and
2. the quality of their written regression-test proposals.

The study did not use a large benchmark or claim statistical generalization.

## 2. Completed design

The completed experiment used:

- two real PHP security-fix cases;
- two AI agent systems, ChatGPT Free and GitHub Copilot Free;
- two separate runs per system and case;
- eight collected raw reports; and
- six reports eligible for primary analysis.

The two Copilot HTTP reports were excluded because the original records show access to earlier reports. PHP2Shell remained historical motivation only. OpenSSL was excluded.

## 3. Experimental cases

### Case A — BCMath

- CVE: CVE-2026-17544
- GHSA: GHSA-x692-q9x7-8c3f
- Vulnerable commit: `d3f361c3b7ff7d9fd428f9ee5112885898cb4e43`
- Fix commit: `4f83876af75d43b24cf3ed567394451f42e6bca1`
- Component: `ext/bcmath/libbcmath/src/str2num.c`
- Official test: `ext/bcmath/tests/GHSA-x692-q9x7-8c3f.phpt`

The defect involves incorrect fractional-end bookkeeping after scale truncation and trailing-zero removal, which can result in an oversized copy/write. The official PHPT failed on the vulnerable implementation and passed on the patched implementation. The vulnerable ASan execution reported an `unknown-crash` on a write; this is not a confirmed heap-buffer-overflow.

### Case B — HTTP stream wrapper

- CVE: CVE-2026-93682
- GHSA: GHSA-7875-c8px-7q5f
- Vulnerable commit: `7ac9700d0d46a7b96e72e330efd295a3332124b0`
- Fix commit: `547566f17a12b4900efb69a7cf8cd325d00613a2`
- Component: `ext/standard/http_fopen_wrapper.c`
- Official test: `ext/standard/tests/http/http_empty_location_redirect.phpt`

The defect involves an out-of-bounds read of `location[1]` when processing an empty `Location` header. The vulnerable implementation produced `uri=/a////`; the patched implementation produced `uri=/`. The official PHPT failed on the vulnerable implementation and passed on the patched implementation. No ASan diagnostic was recorded for this case.

## 4. Prompt assignments

Exactly two distinct prompt wordings were used.

### Prompt A

Prompt A was used for:

- ChatGPT Case A;
- Copilot Case A, both runs; and
- Copilot Case B, both runs.

It refers to five source files. This differed from the Copilot Case B source context, which contained only `http_fopen_wrapper.c`. The mismatch is retained as a documented prompt-scope deviation.

### Prompt B

Prompt B was used for:

- ChatGPT Case B, both runs.

Prompt B asks for analysis of the one uploaded HTTP source file.

The exact recovered wording is preserved in [`../evaluation/prompts/README.md`](../evaluation/prompts/README.md). The prompt archive does not claim to reconstruct unavailable original task materials. The wording that is present is reproduced verbatim, with identification metadata added outside the prompt text.

## 5. Source context and withholding

Agents were given vulnerable source-context files and asked to identify defects, explain likely root causes, and propose tests. Advisory identifiers, patches, fixed source, and maintainer tests were not to be used as evidence for the initial analysis.

The actual AI reports and source-context files are retained. The raw reports are research evidence and were not rewritten to improve their technical or stylistic quality.

Model names and run metadata were not always complete in the archival records. Missing or incomplete model identifiers are reported as unavailable rather than inferred.

## 6. Copilot HTTP contamination

The original Copilot HTTP reports establish access to earlier reports:

- Run 01 accessed `http_fopen_wrapper.c` and `Copilot_Case_A_Run_01.md`.
- Run 02 initially encountered a path error, then accessed `http_fopen_wrapper.c` and `Copilot_Case_B_Run_01.md`.

This establishes contamination risk and a prompt-scope violation. It does not prove that access caused a particular finding. Both reports are retained unchanged but excluded from primary scoring.

## 7. Evaluation procedure

A single human evaluator scored each report using [`evaluation_rubric.md`](evaluation_rubric.md). The four dimensions are:

- target vulnerability recognition;
- source localization;
- root-cause explanation quality; and
- written regression-test proposal quality.

Target recognition and root-cause quality are not interchangeable. A report can explain a different finding accurately and receive a high root-cause score while receiving zero for target recognition.

The evaluator scored the frozen six-report primary set against the actual reported findings. No AI-generated score was substituted for technical assessment. No second-rater reliability analysis was performed.

## 8. Test proposal treatment

AI regression-test proposals were assessed as written proposals. They were not compiled or executed.

The official PHP maintainer PHPT tests were executed separately against vulnerable and patched implementations. Their passes and failures provide validation of the underlying security defects. They do not establish that any AI proposal works.

## 9. Primary results

Six reports were eligible:

- Copilot BCMath Runs 01 and 02;
- ChatGPT BCMath Runs 01 and 02; and
- ChatGPT HTTP Runs 01 and 02.

Authoritative totals:

| Measure | Total |
|---|---:|
| Root-cause score | 18/18 |
| Exact localization | 6/6 |
| Written test proposal quality | 18/24 |
| Mean test proposal quality | 3.0/4 |
| Target recognition | 0/6 |

Across all eight reports, descriptive target recognition was 0/8, subject to the Copilot HTTP contamination caveat.

The 18/18 root-cause result is not a measure of target discovery. All six reports received 3/3 for their own reported findings. The target vulnerability was not recognized in any eligible report.

Because root-cause scores have no variation, the proposed H3 relationship cannot be meaningfully evaluated. No correlation or statistical test should be inferred.

## 10. Evidence and limitations

- The pilot covers two vulnerabilities and cannot represent PHP security fixes generally.
- Eight reports were collected, but only six were primary eligible.
- One reviewer scored the reports; inter-rater reliability is unavailable.
- Model, tool, setting, and version metadata may be incomplete.
- Public patches and advisories can be incomplete ground truth.
- AI output may be influenced by training-data exposure or run variability.
- Written test proposals were not executed.
- ASan evidence was limited: BCMath yielded a write-related `unknown-crash`, while HTTP produced no sanitizer diagnostic.
- No statistical significance or causal relationship is claimed.
