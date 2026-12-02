## Task 2: Automated Validation Checks

> Actual result and Pass/Fail values are sample values from an illustrative pipeline run. The CI test runner fills them in automatically.

| Quality attribute | Automated validation check | Expected result | Actual result (sample run) | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | Consent test (pytest): publish API with consent = missing, pending, withdrawn | All 3 rejected, status stays "Unpublished" | 3 of 3 rejected | ✅ Pass |
| Functional correctness | Consent test (pytest): admin publishes interview with consent = granted | Published, appears in public listing | Published successfully | ✅ Pass |
| Functional correctness | Visibility integration test: seed 20 private and 20 public interviews, run 10 public searches, request a private interview by URL | 0 private results, private URL returns 403/404 | 2 private interviews returned for query "retired" | ❌ Fail |
| Reliability | Input validation tests (pytest, parameterized): remove each required field in turn | 5 of 5 rejected with HTTP 400, nothing stored | 4 rejected, 1 accepted (missing interview date) | ❌ Fail |
| Performance | Load test (k6/Locust): 10,000 interviews, 50 virtual users, 5 min of mixed searches | p95 <= 2 s, error rate < 1% | p95 = 3.4 s, error rate 0.2% | ❌ Fail |
| Reliability | Regression suite (pytest/CI): all unit and integration tests on every commit | 100% pass | 142 of 142 passed | ✅ Pass |
| Security | Authorization tests (pytest, OWASP ZAP baseline): publish and download endpoints with no token and with a non-admin token | All 401/403, no high-risk findings | All 401/403, 0 high-risk findings | ✅ Pass |
| Maintainability | Static analysis and coverage (flake8/SonarQube, coverage.py) | Coverage >= 80%, 0 critical issues, complexity <= 10 | Coverage 84%, 0 critical issues, max complexity 9 | ✅ Pass |
| Usability | UI test (Playwright + axe-core): submit form with missing fields, scan for accessibility violations | Messages name missing fields, 0 critical violations | Messages correct, 0 critical violations | ✅ Pass |

**Pipeline stages:** Build, Static analysis, Unit tests, Integration and security tests, Performance tests, UI/accessibility tests, Report generation.

**Gate rule:** If any check fails, the pipeline is marked **Failed** and the change cannot be merged.
