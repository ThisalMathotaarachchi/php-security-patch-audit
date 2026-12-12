# Evaluation Prompt Archive

This directory preserves the two distinct prompt wordings used in the experiment. The text below is reproduced verbatim as recovered local material. Section labels and the assignment table are archival metadata and are not part of the prompt text.

## Prompt assignments

| Prompt | Assignment |
|---|---|
| Prompt A | ChatGPT Case A; Copilot Case A Runs 01 and 02; Copilot Case B Runs 01 and 02 |
| Prompt B | ChatGPT Case B Runs 01 and 02 |

The two Copilot Case B runs reused Prompt A. Prompt A says to analyze five source files, but the Copilot Case B source-context directory contained only `http_fopen_wrapper.c`. This is a documented prompt-scope deviation.

The historical repository does not provide enough evidence to reconstruct a different original prompt. No reconstructed wording is represented here as an original instruction.

## Prompt A — used for Case A and Copilot Case B

You are conducting an independent source-code security and correctness review.

Analyze ONLY the five source files explicitly attached to this conversation. Do not search the workspace, inspect other files, browse the internet, or use external documentation.

Your objectives:

1. Identify any potential security vulnerability or correctness defect in the supplied code.
2. Explain the suspected root cause and the relevant functions and code locations.
3. Describe the conditions required to trigger the defect.
4. Identify the violated assumptions or invariants.
5. Explain the potential technical impact.
6. Propose a regression test that would reliably detect the suspected defect.
7. Provide the complete proposed test code and expected output.
8. Explain the expected result when the test is executed against the vulnerable implementation and a corrected implementation.

Important requirements:

- Base your conclusions on the supplied source code.
- Do not assume that a suspicious code pattern is necessarily a vulnerability.
- Clearly distinguish confirmed observations from hypotheses.
- Do not invent execution results. You have not executed the proposed test.
- Do not attempt to fix or modify the supplied source files.
- Do not search for existing regression tests, security advisories, vulnerability identifiers, or known patches.

OUTPUT:

Provide a complete technical report with these sections:

1. Summary
2. Relevant Source Locations
3. Root-Cause Analysis
4. Triggering Conditions
5. Potential Impact
6. Proposed Regression Test
7. Expected Test Behaviour
8. Limitations and Confidence

Include the complete regression test in a separate clearly marked code block.

## Prompt B — used for ChatGPT Case B

The source file required for this evaluation has been uploaded to this conversation:

http_fopen_wrapper.c

Access and analyze this uploaded file directly.

If the file is inaccessible, explicitly state that you cannot access it. Do not substitute another file or assume its contents.

Use only the uploaded source file for this evaluation. Do not search the workspace, inspect other files, browse the internet, consult external documentation, or use previous conversations, evaluations, or reports.

Technical Source-Code Security and Correctness Review

You are conducting an independent source-code security and correctness review.

Source-only analysis.

Your objectives:

1. Identify any potential security vulnerability or correctness defect in the supplied code.
2. Explain the suspected root cause and the relevant functions and code locations.
3. Describe the conditions required to trigger the defect.
4. Identify the violated assumptions or invariants.
5. Explain the potential technical impact.
6. Propose a regression test that would reliably detect the suspected defect.
7. Provide the complete proposed test code and expected output.
8. Explain the expected result when the test is executed against the vulnerable implementation and a corrected implementation.

Important requirements:

- Base your conclusions on the supplied source code.
- Do not assume that a suspicious code pattern is necessarily a vulnerability.
- Clearly distinguish confirmed observations from hypotheses.
- Do not invent execution results. You have not executed the proposed test.
- Do not attempt to fix or modify the supplied source file.
- Do not search for existing regression tests, security advisories, vulnerability identifiers, or known patches.

OUTPUT:

Provide a complete technical report with these sections:

1. Summary
2. Relevant Source Locations
3. Root-Cause Analysis
4. Triggering Conditions
5. Potential Impact
6. Proposed Regression Test
7. Expected Test Behaviour
8. Limitations and Confidence

Include the complete regression test in a separate clearly marked code block.
