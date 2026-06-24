# Legacy PR Review Workflow

## First pass: risk

Ask:

- Is this PR too large?
- Does it mix refactoring and behavior change?
- Does it touch production data behavior?
- Does it touch external systems?
- Does it change error handling?
- Does it change logging?
- Does it change SQL?
- Does it change deployment/config?

## Second pass: evidence

Require:

- What was tested?
- Where was it tested?
- What data was used?
- What result was observed?
- Are there automated tests?
- Are there screenshots/logs if manual?
- Is rollback known?

## Third pass: design

Check:

- Is behavior understandable?
- Are names clear?
- Are responsibilities separated?
- Are dependencies hidden or explicit?
- Is there new duplication?
- Is there new static/global coupling?
- Is the next change easier or harder?

## Comment template

```text
Observation:
This change adds a direct call to the email sender inside the validation branch.

Risk:
That makes the validation path perform a side effect, which is harder to characterize and harder to retry safely.

Request:
Please either add a characterization test around the current behavior or introduce a small seam so the email send can be observed/faked in test.

Evidence needed:
Show the test or the manual verification path and logs proving when the email is and is not sent.
```
