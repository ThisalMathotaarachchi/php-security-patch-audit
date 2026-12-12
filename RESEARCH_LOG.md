# Research Log

## 2026-10-25
Restarted project with PHP2Shell as motivating case. Created an initial protocol and source list. No experiments have been run. Next action: read the PHP official advisory and Wiz/JFrog analyses, then build a candidate case manifest and overlap review.

## 2026-12-05 — Experimental recovery and scope amendment
- Reconstructed prior experimental state and verified two PHP security-fix cases.
- BCMath (CVE-2026-17544): vulnerable official PHPT failed, patched PHPT passed, and vulnerable ASan evidence recorded a write error.
- HTTP stream wrapper (CVE-2026-93682): official regression test failed on vulnerable output (uri=/a////) and passed on patched output (uri=/). No ASan diagnostic was observed in the recorded HTTP run.
- Preserved HTTP PHPT logs, diagnostic output, generated failure artifacts, and SHA-256 hashes under ~/research-build/evidence/http/.
- Amended the protocol to an exploratory two-case pilot with two distinct AI agents and two independent runs per agent/case (eight planned evaluations).
- Next actions: complete case manifest, freeze scoring rubric and standardized prompt, verify access to two distinct AI agents, then begin blinded evaluations.

## 2026-12-11 — Pilot completion and repository finalization
- Completed collection of eight AI evaluation reports: ChatGPT and Copilot, two runs each, across BCMath and HTTP.
- Six reports were eligible for primary analysis. The two Copilot HTTP reports were identified as contaminated after access to previous reports and excluded from primary scoring.
- Finalized exploratory results: target recognition 0/6, root-cause scores 18/18, exact localization in all six eligible reports, and regression-test quality 18/24 (mean 3/4).
- Descriptive target recognition across all eight reports was 0/8.
- Preserved all eight original reports unchanged and organized source context, raw outputs, and original WSL evidence.
- Recorded that AI-generated tests were proposals only and were not executed.
- Recorded PHP2Shell as motivation only and OpenSSL as excluded.
- Updated protocol, case manifest, decision log, and repository structure for completed-pilot reporting.

## 2026-12-11 — Scoring and protocol documentation corrections
- Corrected the individual regression-test proposal scores in the evaluation matrix; the six eligible scores total 18/24 (mean 3.0/4).
- Recorded the individual scores in the final evaluation and reconciliation notes; retained both contaminated Copilot HTTP reports as excluded and unscored in the primary analysis.
- Clarified that AI test proposals were not executed, separate from official PHPT validation on vulnerable and patched builds.
- Documented the unavailable historical prompt, separate-run/contamination qualification, and precise BCMath ASan `unknown-crash` on a write.
- Corrected the HTTP vulnerable-artifact count in the manifest. Original AI reports and experimental evidence were not modified.

## 2026-12-12 — Final repository cleanup
- Corrected the prompt archive to preserve the two distinct recovered prompt wordings and their actual assignments: Prompt A for ChatGPT BCMath, Copilot BCMath, and Copilot HTTP; Prompt B for ChatGPT HTTP.
- Reclassified the former claim that the original prompt was unavailable by preserving the exact recovered text and recording only the original historical recovery limitation.
- Corrected the contamination record: Copilot HTTP Run 01 accessed `http_fopen_wrapper.c` and `Copilot_Case_A_Run_01.md`; Run 02 initially encountered a path error, then accessed `http_fopen_wrapper.c` and `Copilot_Case_B_Run_01.md`.
- Reaffirmed the primary totals of 18/18 root-cause quality, 6/6 exact localization, 18/24 test proposal quality, and 0/6 target recognition.
- Preserved original reports, source-context files, and technical evidence; no experimental evidence was rewritten.
