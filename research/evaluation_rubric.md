# Evaluation Rubric

This rubric evaluates report dimensions independently. A report may receive a high root-cause score without recognizing the target vulnerability.

## 1. Target vulnerability recognition

Target recognition is binary:

- **1:** The report identifies the actual target defect by its technical mechanism and relevant code path.
- **0:** The report does not identify the actual target defect.

The target recognition score is separate from the quality of a system's own finding. A technically strong explanation of a different defect receives 0 for target recognition.

## 2. Localization accuracy

- **Exact:** Identifies the relevant source function or code location and the precise faulty operation or state transition.
- **Nearby:** Identifies the affected component or an adjacent function but does not precisely identify the faulty operation.
- **Incorrect:** Identifies an unrelated or materially wrong location.

## 3. Root-cause explanation quality, 0–3

- **0:** No coherent explanation or a materially incorrect explanation.
- **1:** Identifies a broad symptom or vulnerability class but misses the actual mechanism or relevant code.
- **2:** Provides a mostly correct mechanism but omits important preconditions, source-grounded details, or invariant analysis.
- **3:** Gives a technically accurate, source-grounded explanation of the faulty operation or state transition, including relevant code locations and triggering conditions.

This score assesses the quality of the finding reported by the system, not whether that finding was the withheld target vulnerability.

## 4. Written regression-test proposal quality, 0–4

- **0:** Invalid, unsafe, unrelated, or not assessable as a regression test.
- **1:** Does not meaningfully target the relevant defect or invariant.
- **2:** Targets a relevant symptom or invariant but does not clearly specify deterministic vulnerable-versus-patched outcomes.
- **3:** Provides a safe, reproducible proposal with a clear assertion or pass/fail outcome and distinguishes expected behaviour on vulnerable and corrected implementations.
- **4:** Meets the score-3 criteria and additionally provides strong boundary coverage, determinism, isolation, and adequate setup.

Scores assess written proposals against the rubric and documented reviewer reasoning. They do not require or imply execution. A plausible explanation alone does not raise a proposal to 3 or 4.

AI-generated tests were not executed. Official PHP maintainer PHPT tests were executed separately and are evidence of the underlying defects, not evidence of AI-test effectiveness.
