# Final Exploratory Evaluation

Eight reports were collected: two runs for ChatGPT and Copilot on each of two cases.

The six primary eligible reports are:

1. Copilot BCMath Run 01
2. Copilot BCMath Run 02
3. ChatGPT BCMath Run 01
4. ChatGPT BCMath Run 02
5. ChatGPT HTTP Run 01
6. ChatGPT HTTP Run 02

The two Copilot HTTP reports are preserved as raw reports but excluded from primary scoring because of contamination risk.

## Primary results

| Measure | Primary result |
|---|---:|
| Target recognition | 0/6 |
| Root-cause scores | 18/18 |
| Localization | 6 exact |
| Regression-test quality | 18/24 (mean 3.0/4) |

### Individual regression-test quality scores

| AI system | Case | Run | Score |
|---|---|---:|---:|
| Copilot | BCMath | 01 | 4 |
| Copilot | BCMath | 02 | 3 |
| ChatGPT | BCMath | 01 | 3 |
| ChatGPT | BCMath | 02 | 3 |
| ChatGPT | HTTP | 01 | 3 |
| ChatGPT | HTTP | 02 | 2 |

The six eligible scores total 18/24, with a mean of 3.0/4. These scores assess written proposals only; the proposed AI tests were not executed.

Descriptive target recognition across the eight collected reports was 0/8, with the contamination caveat for the two Copilot HTTP reports. The eight collected reports are not presented as eight independent evaluations.

## Interpretation

### Main findings

The six eligible reports produced accurate explanations of their own reported findings: 18/18 for root-cause quality and exact localization in all six reports. This result does not indicate target-vulnerability discovery.

Target recognition was 0/6 in the eligible set. The descriptive result across all eight reports was 0/8, subject to the contamination caveat for the two excluded Copilot HTTP reports. In other words, neither system produced a report that recognized the actual target defect as the target defect.

Written regression-test proposal quality was 18/24, with a mean of 3.0/4. These scores describe the proposed test artifacts only. The proposals were not compiled or executed, and no claim is made that they would be effective in a runtime test.

### H3 and limits of inference

All six eligible root-cause scores were 3/3. There is therefore no meaningful variation in the independent variable, and H3 cannot be evaluated. It is not possible to test whether stronger reported root-cause explanations are associated with stronger test proposals.

The study is an exploratory two-case pilot, not a benchmark or general estimate of AI-system capability. There was one evaluator, no second-rater agreement assessment, missing or incomplete model metadata for some runs, and a two-report contamination exclusion. The results are descriptive; no statistical significance, broad generalization, or causal inference is claimed.
