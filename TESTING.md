# Testing and Execution Notes

## Test levels and techniques
The test design covers API checks, parameter/data-driven checks, browser UI checks, and end-to-end flows. The test plan describes a bottom-up integration approach: validate API/data operations before dependent UI flows. Black-box testing is used for externally observable behaviour; selected grey-box checks use API and data knowledge.

## Cycle 1 – with-bugs build
- Automated cases executed: 40
- Passed: 24
- Failed: 16
- Blocked: 7
- Pass rate: 24 / 40 = 60.0%
- Recorded duration: 100.8 seconds

## Cycle 2 – Sprint 5 hosted build
- Automated cases executed: 47
- Passed: 44
- Failed: 3
- Blocked: 0
- Pass rate: 44 / 47 = 93.6%
- Recorded duration: 30.0 seconds

## Interpretation
Cycle 2 shows a higher recorded pass rate than Cycle 1. The second cycle used a different hosted Sprint 5 build as the retest/regression target; it was not a controlled redeployment of code modified by the student team. Therefore, describe the comparison as testing two builds, not as proof that the group fixed all Cycle 1 defects.

Three failures remain in Cycle 2. Review the HTML report and JUnit XML for the precise failure details before making claims about product defects. A failed automated assertion is not automatically a confirmed product defect; it may also result from test assumptions, environment, timing, or test data.

## Evidence locations
- `evidence/results.zip/reports/summary.txt` – cycle totals and rates.
- `evidence/results.zip/reports/cycle1.html` – Cycle 1 detailed report.
- `evidence/results.zip/reports/cycle2.html` – Cycle 2 detailed report.
- `evidence/results.zip/reports/cycle1.xml` and `cycle2.xml` – machine-readable JUnit results.
- `evidence/results.zip/reports/api_bugs.log` and `api_fixed.log` – API logs.
- `evidence/results.zip/reports/screenshots/` – captured UI screenshots.

## Reproduction
The archive provided for this repository contains execution evidence, not the complete runnable automation source. To reproduce the runs, first add the actual automation project and its dependency file. Then follow the setup instructions in that project's README or requirements documentation. Do not claim that the run is reproducible from this evidence-only archive alone.
