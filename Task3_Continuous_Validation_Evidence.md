## Task 3: Continuous Validation Evidence

| Evidence required | Information to be recorded | Sample value |
|---|---|---|
| Validation test results | Number of tests passed, failed, and skipped, with duration per test and a link to raw logs (JUnit XML) | 148 executed: 145 passed, 3 failed, 0 skipped |
| Quality check outcomes | Each quality criterion (1 to 8) marked satisfied or not satisfied, with the measured value vs. threshold | 5 of 8 satisfied; criteria 2, 3, and 4 not satisfied |
| Failed validation conditions | Failed check name, input used, expected vs. actual result, error message or stack trace, responsible module | Visibility test: query "retired" returned 2 private records. Validation test: missing date accepted. Load test: p95 3.4 s vs. 2 s limit |
| Software version | Git commit identifier (full SHA), branch, author, commit timestamp, build number | Commit `a3f9c21...`, branch `feature/search-update`, build #57 |
| Pipeline execution status | Overall status (Successful/Failed), status per stage, start and end time, merge decision | Failed (Integration and Performance stages failed), merge blocked |
| Validation report | Overall summary: date, commit, pass rate, criteria satisfied, coverage %, performance metrics, security findings, failures with recommended action | Pass rate 98%, coverage 84%, 3 failures to fix, report archived as a pipeline artifact |

**Preservation rules:**
- Store all evidence as pipeline artifacts (JUnit XML, coverage report, load-test output, HTML/PDF summary) tied to the commit ID.
- Retain it for a defined period, e.g. 12 months, for auditing.
- Keep failed-run evidence as well as successful runs.
