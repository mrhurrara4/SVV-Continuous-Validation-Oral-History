## Task 1: Software Quality Validation Criteria

| # | Quality attribute | Validation criterion | Expected result |
|---|---|---|---|
| 1 | Functional correctness | Publication consent: attempt to publish an interview whose consent status is not "Granted" (missing, pending, or withdrawn) | 100% of such attempts are rejected with an error, and the interview stays "Unpublished" |
| 2 | Functional correctness | Visibility filtering: run public searches (title, name, keyword, empty query) when private interviews exist | 0 private or unpublished interviews in public results, and direct URL access returns 403/404 |
| 3 | Reliability (data integrity) | Required-field validation: submit interviews missing title, interviewee name, interview date, recording file, or consent status | Every incomplete submission is rejected (HTTP 400) with a field-level message, and no partial record is saved |
| 4 | Performance | Search response time on 10,000 interviews with 50 concurrent users | p95 response time <= 2 s, error rate < 1% |
| 5 | Reliability (regression) | Full regression suite runs on every code change | 100% of existing tests pass, with no new failures |
| 6 | Security | Access control: unauthenticated and non-admin users try to publish, change permissions, or download private recordings | All attempts return 401/403 and the action is logged |
| 7 | Maintainability | Unit test coverage, static analysis, and code complexity | Coverage >= 80%, 0 critical/high issues, cyclomatic complexity <= 10 per function |
| 8 | Usability | Admin publication form: error messages and accessibility scan | Messages name the missing or invalid field, and 0 critical WCAG 2.1 AA violations |
