# Decision Log

## 2026-10-25 — Project restart
- Decision: pivot from a generic coding-agent prompt-injection benchmark to a concrete case study around AI-assisted vulnerability research and PHP2Shell.
- Working direction: evaluate root-cause analysis and regression-test quality on a curated set of real PHP security fixes.
- Rationale: tangible real-world security incident, source-level methods, measurable outputs, and a safe scope that does not require weaponized exploitation.
- Unresolved: whether a sufficiently large, well-grounded dataset can be assembled; overlap with existing LLM vulnerability-discovery and test-generation benchmarks; which agent/model configurations are accessible at low/no cost.
- Status: proposal only. No experiments run; no results or novelty claims.

## 2026-12-05 — Exploratory two-case pilot amendment
- Decision: Narrow the original 8–15-case target to an exploratory pilot with two experimentally validated PHP security-fix cases: BCMath and HTTP stream wrapper.
- Planned design: Two distinct AI coding-agent systems, two independent runs per agent per case, eight planned evaluations.
- Excluded: OpenSSL from this pilot; PHP2Shell remains a motivating case only.
- Rationale: Prioritize a feasible, reproducible evaluation of source-grounded root-cause explanations and generated regression-test effectiveness rather than claiming completion of an infeasible larger dataset.
- Methodological safeguards: Freeze the case manifest, scoring rubric, and standardized prompt before agent runs; preserve raw outputs; withhold patches, advisories, CVE identifiers, and maintainer tests during initial agent analysis.
- Limitation: Results are exploratory and cannot establish broad statistical generalizability or causality.

## 2026-12-11 — Completed-pilot decisions
- Decision: Preserve all eight original reports and include all of them in the archive and descriptive matrix.
- Decision: Use six reports for primary analysis: both BCMath runs and both HTTP runs for ChatGPT, plus both BCMath runs for Copilot.
- Decision: Exclude both Copilot HTTP reports from primary scoring due to access to previous reports. Document this as contamination risk, not proven causal influence.
- Decision: Treat AI-proposed regression tests as written proposals; do not claim execution results.
- Decision: Do not report a composite AI-performance score or statistical significance.

## 2026-12-11 — Scoring and documentation corrections
- Corrected per-report regression-test proposal scores to Copilot BCMath 4 and 3; ChatGPT BCMath 3 and 3; ChatGPT HTTP 3 and 2. These sum to 18/24 (mean 3.0/4).
- Reaffirmed exclusion and absence of primary scores for both contaminated Copilot HTTP reports; access to earlier reports documents risk, not proven causal influence.
- Clarified that AI-proposed tests were scored as written proposals and not executed; official PHPT validation against vulnerable and patched builds is a separate experiment.
- Recorded that the historical prompt was not recovered, corrected the BCMath ASan description to `unknown-crash` on a write, and corrected the HTTP artifact inventory count.
- These documentation corrections do not alter any raw report or experimental evidence.

## 2026-12-12 — Finalization decisions
- Decision: Preserve the two distinct recovered prompt wordings as the prompt archive. Prompt A applies to ChatGPT BCMath, Copilot BCMath, and Copilot HTTP; Prompt B applies to ChatGPT HTTP.
- Decision: Record Prompt A's five-source instruction as an actual deviation for Copilot HTTP, whose supplied source-context directory contained only `http_fopen_wrapper.c`.
- Decision: Identify Copilot HTTP Run 01 as accessing `Copilot_Case_A_Run_01.md` and Run 02 as initially encountering a path error before accessing `Copilot_Case_B_Run_01.md`.
- Decision: Keep both Copilot HTTP reports unchanged in the raw archive and exclude them from primary scoring. Do not attribute their findings to report access.
- Decision: Treat model identity and version information that is absent or incomplete in the archived records as unavailable metadata, not as evidence of a particular model or configuration.
- Decision: Preserve the existing repository evidence and raw reports unchanged; organization and documentation may be corrected, but experimental records may not be rewritten.
