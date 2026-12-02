# SVV-Continuous-Validation-Oral-History

**Lab 10: Continuous Validation Evidence in CI Pipelines**
**Scenario:** Digital Oral History Archive
**Role:** Software Quality Validation Engineer

## Project Overview

The Digital Oral History Archive stores interview recordings, manages publication permissions, and makes approved interviews available to the public.

The organization has these quality problems:

| # | Problem |
|---|---------|
| 1 | Interviews can be published without the interviewee's permission |
| 2 | Private interviews can appear in public search results |
| 3 | The system accepts incomplete interview information |
| 4 | Searching many interviews is too slow |
| 5 | Code changes sometimes introduce unexpected failures |

## Goal

Every time a developer submits a change, a **CI pipeline** runs automated quality checks and saves **evidence** of the results. This shows, with proof, whether the software still meets its quality requirements.

## Repository Contents

| File | Description |
|------|-------------|
| `README.md` | Project overview (this file) |
| `Task1_Validation_Criteria.md` | Measurable quality criteria |
| `Task2_Automated_Validation_Checks.md` | Automated checks with expected and actual results |
| `Task3_Continuous_Validation_Evidence.md` | Evidence saved at every pipeline run |

## How the Pipeline Works

1. Developer pushes code or opens a pull request.
2. CI starts automatically.
3. CI runs: lint, unit tests, security tests, performance test, coverage check.
4. CI saves the test results, quality outcomes, failed conditions, commit ID, status and a validation report.
5. If any check fails, the pipeline fails and the change must be fixed before merging.

## Note on Results

The "Actual result" values in Task 2 come from a sample pipeline run used to demonstrate the process. In a real project, they are replaced by the real output of each pipeline execution.
