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
