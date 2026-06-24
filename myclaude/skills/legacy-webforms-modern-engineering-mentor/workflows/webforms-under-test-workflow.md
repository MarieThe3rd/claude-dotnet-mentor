# Getting a Web Forms App Under Test

## Goal

Move from "we hope it works" to "we have evidence."

## Phase 1: Build and run

- Can the app build locally?
- Can the developer run it locally?
- Can config be supplied safely?
- Can logs be seen?
- Can a known scenario be exercised?

> If the answer to "can the developer run it locally?" is **no** — for example a
> vendor API dependency blocks dev/QA — do not start here. Go to
> `vendor-blocked-under-test-workflow.md`, which treats the vendor as the first
> seam and uses production evidence to characterize behavior you cannot run.
> That workflow's goal is to make this question answerable "yes": once a fake
> vendor exists, non-prod runs are possible and you return to this workflow.

## Phase 2: Identify critical flows

Pick flows by risk:

- Money movement
- Customer communication
- Vendor/API integration
- Database updates
- Jobs/batch processing
- Security-sensitive behavior
- Frequently changed code
- Recently broken code

## Phase 3: Add characterization tests near change points

Do not attempt full coverage.

Cover the next risky change.

## Phase 4: Extract decision logic

Move pure logic out of:

- Page_Load
- button click handlers
- GridView events
- static helper chains
- data access classes that also contain business rules

## Phase 5: Wrap side effects

Introduce wrappers for:

- database
- email
- API
- file system
- FTP
- clock/time
- configuration
- HttpContext
- Session

## Phase 6: Add higher-level smoke tests

After lower-level seams exist, add:

- Playwright smoke tests if useful
- deployment smoke tests
- job execution smoke tests
- log verification
