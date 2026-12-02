# Task 2: Automated Validation Checks

Each check runs automatically in the CI pipeline on every push or pull request.

> **Note:** The "Actual result" column shows a **sample pipeline run** (Commit `a1b2c3d`) to demonstrate how results are recorded. In a real pipeline these values come from the real test output.

| ID | Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|----|-------------------|----------------------------|-----------------|---------------|-----------|
| C1 | Functional correctness | Unit/API test `test_publish_without_consent_rejected`: create an interview with `consent=false`, call publish. | Publish rejected with error "Consent required". Status stays "Draft". | Publish rejected with error "Consent required". Status stays "Draft". | **Pass** |
| C2 | Functional correctness | Unit test `test_incomplete_interview_rejected`: submit interviews with each required field missing, one at a time (5 cases). | All 5 submissions rejected; error names the missing field. | Only 4 of 5 rejected. Interview with no interview date was accepted. | **Fail** |
| C3 | Security | Integration test `test_private_not_in_public_search`: add 5 private and 5 public interviews, search as anonymous user, then open a private link directly. | Search returns 0 private interviews. Direct access returns HTTP 403. | Search returned 1 private interview. Direct access returned HTTP 403. | **Fail** |
| C4 | Security | API test `test_only_admin_can_publish`: send publish request as anonymous user, normal user and admin. | Anonymous: 401. Normal user: 403. Admin: 200. | Anonymous: 401. Normal user: 403. Admin: 200. | **Pass** |
| C5 | Performance | Performance test `test_search_10000_interviews`: load 10,000 test interviews, run 100 searches, measure the 95th percentile time. | 95th percentile is 2.0 seconds or less. | 95th percentile = 3.4 seconds. | **Fail** |
| C6 | Reliability | Full regression suite (`pytest tests/`) plus invalid-input test `test_invalid_input_no_crash` (empty strings, very long text, wrong file type). | All tests pass. 0 unhandled exceptions. | 58 of 60 tests passed (2 failures come from C2 and C3). 0 unhandled exceptions. | **Fail** |
| C7 | Maintainability | Run `flake8` (lint), `pytest --cov` (coverage), `radon cc` (complexity). | 0 lint errors. Coverage 80% or more. Complexity 10 or less per function. | 0 lint errors. Coverage 86%. Maximum complexity 7. | **Pass** |
| C8 | Usability | UI/API test `test_error_messages_clear`: submit an invalid form and read the error text. Check required fields are marked. | Each error names the field and the problem. Required fields are marked. | Each error names the field and the problem. Required fields are marked. | **Pass** |

## Sample Run Summary

| Result | Count |
|--------|-------|
| Checks passed | 4 (C1, C4, C7, C8) |
| Checks failed | 4 (C2, C3, C5, C6) |
| Pipeline status | **Failed**: the change must be fixed before it can be merged |

## Example Test Code (pytest)

```python
# tests/test_validation.py
import time
import pytest
from archive import Archive, ValidationError

@pytest.fixture
def archive():
    return Archive()

def test_publish_without_consent_rejected(archive):
    iv = archive.add_interview(title="Oral history 1", interviewee="A. Khan",
                               date="2026-01-10", recording="a.mp3", consent=False)
    with pytest.raises(ValidationError, match="Consent required"):
        archive.publish(iv.id, user="admin")
    assert archive.get(iv.id).status == "Draft"

@pytest.mark.parametrize("missing", ["title", "interviewee", "date", "recording", "consent"])
def test_incomplete_interview_rejected(archive, missing):
    data = dict(title="T", interviewee="A", date="2026-01-10",
                recording="a.mp3", consent=True)
    data.pop(missing)
    with pytest.raises(ValidationError, match=missing):
        archive.add_interview(**data)

def test_private_not_in_public_search(archive):
    for i in range(5):
        archive.add_interview(title=f"Private {i}", interviewee="P", date="2026-01-01",
                              recording="p.mp3", consent=True, visibility="private")
        archive.add_interview(title=f"Public {i}", interviewee="Q", date="2026-01-01",
                              recording="q.mp3", consent=True, visibility="public")
    results = archive.search("", user=None)  # anonymous user
    assert all(r.visibility == "public" for r in results)

def test_search_10000_interviews(archive):
    archive.bulk_load(10_000)
    times = []
    for _ in range(100):
        start = time.perf_counter()
        archive.search("history", user=None)
        times.append(time.perf_counter() - start)
    times.sort()
    assert times[94] <= 2.0   # 95th percentile
```
