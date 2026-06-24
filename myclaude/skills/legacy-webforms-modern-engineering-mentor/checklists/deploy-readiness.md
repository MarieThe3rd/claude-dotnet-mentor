# Deploy Readiness Checklist

Before deploying a legacy app change:

- Does it build from a clean checkout?
- Are tests passing?
- Was the changed behavior tested in dev?
- Was test data identified?
- Are logs sufficient?
- Is there a rollback plan?
- Are config changes documented?
- Are database changes backward-compatible?
- Are vendor/API dependencies known?
- Is the change small enough to diagnose?
- Who will monitor after deployment?
- What exact signal tells us it failed?
- What exact signal tells us it succeeded?

> If dev/QA cannot run the app (e.g. a vendor API blocks it), "tested in dev" is
> not available. Substitute: pure logic tests green, fake-vendor interaction
> tests green against production-captured fixtures, and new production logging
> that confirms real behavior matches what was characterized. See
> `workflows/vendor-blocked-under-test-workflow.md`.
