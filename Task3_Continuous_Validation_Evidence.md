# Task 3: Continuous Validation Evidence

Evidence must be **generated and saved automatically on every pipeline run**, so there is proof of the software quality at each version.

| Evidence required | Information to be recorded |
|-------------------|----------------------------|
| Validation test results | Number of tests passed and failed (also total tests and skipped tests) |
| Quality check outcomes | Quality criteria (C1 to C8) satisfied or not satisfied |
| Failed validation conditions | Details of unsuccessful validation checks: test name, criterion ID, expected result, actual result, error message |
| Software version | Git commit identifier (full commit hash, branch name, author) |
| Pipeline execution status | Successful or failed (with run number, start time, end time) |
| Validation report | Overall validation summary (pass rate, criteria status, failed items, final decision) |

## Additional Evidence (Recommended)

| Evidence | Information to be recorded |
|----------|----------------------------|
| Code coverage report | Coverage percentage and which files are not covered |
| Performance measurement | 95th percentile search time and number of interviews used in the test |
| Lint and complexity report | Number of lint errors and highest complexity value |

## Example Evidence Record (Sample Run)

| Item | Value |
|------|-------|
| Git commit | `a1b2c3d4e5f6...` (branch `feature/search-update`) |
| Pipeline run | #42, 2026-12-02 |
| Total tests | 60 |
| Passed / Failed | 58 passed, 2 failed |
| Criteria satisfied | C1, C4, C7, C8 |
| Criteria not satisfied | C2, C3, C5, C6 |
| Pipeline status | **Failed** |

**Failed validation conditions**

| Criterion | Test | Expected | Actual |
|-----------|------|----------|--------|
| C2 | `test_incomplete_interview_rejected[date]` | Rejected, error names "date" | Accepted |
| C3 | `test_private_not_in_public_search` | 0 private interviews in search | 1 private interview returned |
| C5 | `test_search_10000_interviews` | 95th percentile of 2.0 s or less | 3.4 s |
| C6 | Regression suite | 100% pass | 96.7% pass (2 failures from C2 and C3) |

**Validation report summary:** The change is **not approved for merge**. Four of eight quality criteria were not met. The developer must fix the date validation, the private-interview search filter and the search speed, then re-run the pipeline.

## Example CI Configuration (GitHub Actions)

```yaml
# .github/workflows/validation.yml
name: Continuous Validation
on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt pytest pytest-cov flake8 radon

      - name: Lint and complexity
        run: |
          flake8 . > lint-report.txt
          radon cc . -nc > complexity-report.txt

      - name: Run validation tests
        run: pytest tests/ --cov=. --cov-fail-under=80 --junitxml=test-results.xml

      - name: Save commit ID and status
        if: always()
        run: |
          echo "Commit: $GITHUB_SHA" > validation-report.txt
          echo "Branch: $GITHUB_REF_NAME" >> validation-report.txt
          echo "Run: $GITHUB_RUN_NUMBER" >> validation-report.txt
          echo "Job status: ${{ job.status }}" >> validation-report.txt

      - name: Upload evidence
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: validation-evidence-${{ github.sha }}
          path: |
            test-results.xml
            lint-report.txt
            complexity-report.txt
            validation-report.txt
```

The `if: always()` lines make sure the evidence is saved even when a check fails, which is when it matters most.
