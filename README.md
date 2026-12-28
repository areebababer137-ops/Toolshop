# Toolshop Software Quality Engineering (SQE) – CCP

## Project overview
This repository contains the documentation and execution evidence prepared for the BS Software Engineering Complex Computing Problem (CCP) in Software Quality Engineering. The system under test is the public Practice Software Testing online Toolshop demo.

The work covers test planning, test design, requirements traceability, API/UI/parameter/end-to-end test execution, defect recording, and analysis of two test cycles.

## Team
- Anas Idrees Khan
- Behzad Khalid
- Isra Maroof
- Areeba Baber

## Test evidence included
The `evidence/results.zip` archive contains the available automated test reports, JUnit XML files, HTML reports, API logs, summary metrics, and screenshots for Cycle 1 and Cycle 2.

## Recorded execution results
| Measure | Cycle 1 | Cycle 2 |
|---|---:|---:|
| Executed automated cases | 40 | 47 |
| Passed | 24 | 44 |
| Failed | 16 | 3 |
| Blocked | 7 | 0 |
| Pass rate | 60.0% | 93.6% |
| Automation design coverage | 94% (47 of 50 cases scripted) | 94% (47 of 50 cases scripted) |

Pass rate is calculated as passed divided by executed cases. The cycle reports are evidence of the recorded runs; they do not mean every test passed.

## Repository contents
- `README.md` – project overview and navigation.
- `TESTING.md` – test approach, execution summary, and interpretation.
- `KNOWN_LIMITATIONS.md` – outstanding failures and scope limitations.
- `evidence/results.zip` – original test output archive supplied for this CCP.

## Important note about source code
The evidence archive contains test reports, logs, screenshots, and XML results. It does **not** contain the complete automation source-code project. Add the actual project source folder (including `tests/`, `utils/`, `data/`, `conftest.py`, `requirements.txt`, and `summarize.py`, if present in your working copy) to this repository before describing it as a complete source-code repository. Do not upload passwords, access tokens, private account data, or secrets.

## How to inspect the evidence
1. Download `evidence/results.zip`.
2. Extract it locally.
3. Open `reports/summary.txt` for the recorded cycle totals.
4. Open `reports/cycle1.html` and `reports/cycle2.html` for detailed test output.
5. Open `reports/screenshots/` for UI evidence and `reports/api_bugs.log` / `reports/api_fixed.log` for API logs.

## System under test
Practice Software Testing – Toolshop demo: https://practicesoftwaretesting.com/

## Academic context
Prepared as course work for Software Quality Engineering. This repository documents the group's testing activity and evidence; it is not the source repository of the Toolshop application itself.
