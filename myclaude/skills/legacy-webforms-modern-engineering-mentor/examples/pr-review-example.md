# Example PR Review

## Situation

Developer changed validation, database save logic, email sending, and logging in one PR.

## Review comment

Observation:
This PR changes validation, persistence, email behavior, and logging in one change set.

Risk:
If production behavior changes, we will not know which part caused the failure. It also makes the PR difficult to review safely.

Request:
Please split this into smaller PRs or at least separate commits:
1. characterization tests
2. behavior-preserving refactoring
3. behavior change
4. logging improvement

Why it matters:
This gives us faster feedback and makes rollback safer.

Evidence needed:
Please show the dev test scenario, test data used, expected result, actual result, and logs for the changed flow.

If the app can't be run in dev/QA, show the equivalent instead: pure logic tests,
fake-vendor interaction tests against production-captured fixtures, and the
production logging that will confirm behavior after deploy.
