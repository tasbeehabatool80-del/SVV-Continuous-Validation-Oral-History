# Task 1: Software Quality Validation Criteria

Each criterion is **measurable**: it has a clear number or yes/no result, so a machine can check it.

| ID | Quality attribute | Validation criterion | Expected result |
|----|-------------------|----------------------|-----------------|
| C1 | Functional correctness | Publishing an interview is allowed only when the interviewee's consent is recorded (`consent = true`). | Publish request with no consent is rejected with an error. 0 interviews are published without consent. |
| C2 | Functional correctness | An interview must have all required fields: title, interviewee name, interview date, recording file, consent status. | Any submission with a missing required field is rejected, and the message names the missing field. 100% of incomplete submissions are rejected. |
| C3 | Security | Private interviews must never appear in public search results or be opened by a public user or direct link. | Public search returns 0 private interviews. Direct access to a private interview by an anonymous user returns HTTP 403. |
| C4 | Security | Only logged-in administrators can publish or unpublish an interview. | Non-admin publish request returns HTTP 401/403. Admin request succeeds. |
| C5 | Performance | Searching a keyword across 10,000 interviews must be fast. | 95% of searches finish in 2 seconds or less. |
| C6 | Reliability | Existing features must keep working after every code change (regression testing). Invalid input must not crash the system. | 100% of regression tests pass. 0 unhandled exceptions or crashes during invalid-input tests. |
| C7 | Maintainability | Code must be tested, clean and not too complex. | Test coverage is 80% or more. Linter reports 0 errors. Cyclomatic complexity of each function is 10 or less. |
| C8 | Usability | Forms must give clear feedback so administrators can fix mistakes. | Every validation error message names the field and the problem. Required fields are marked in the form. |

## Link to the Organization's Problems

| Problem | Covered by |
|---------|-----------|
| Published without permission | C1, C4 |
| Private interviews in public search | C3 |
| Incomplete interview information accepted | C2, C8 |
| Search takes too long | C5 |
| Code changes cause unexpected failures | C6, C7 |
