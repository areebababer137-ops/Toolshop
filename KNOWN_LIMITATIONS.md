# Known Limitations and Follow-up Work

This file records limitations openly so the repository does not overstate completion.

1. **Automation source is not in the supplied evidence archive.** Add the actual test project files from the working laptop before claiming the repository contains the full implementation.
2. **Cycle 2 has three automated failures.** They require review in the HTML/XML reports and, where appropriate, manual confirmation before being classified as product defects.
3. **The two cycles used different hosted builds.** Cycle 2 is a comparison/retest against a later hosted build, not proof that the team changed and redeployed the application code.
4. **No group-performed white-box/unit coverage is claimed.** The supplied report states that developer unit tests were optional and were not run by the group.
5. **Non-functional scope is limited.** Security penetration testing, substantial load/stress testing, real payment processing, and broad cross-browser coverage were not established by the supplied evidence.
6. **Manual mobile findings are separate from automated cycle totals.** Keep the three exploratory UI observations in the report distinct from automated test failures unless they have been independently confirmed and mapped.

## Recommended next actions
- Add the complete automation source folder and dependency file.
- Re-run the suite from a clean environment and save the command, date, versions, and fresh reports.
- Investigate the three Cycle 2 failures and record whether each is a product defect, test defect, or environment issue.
- Update the requirements traceability matrix with actual execution outcomes, not only designed coverage.
- Keep credentials and API tokens out of Git history.
