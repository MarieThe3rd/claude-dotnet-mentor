# Example: Side-Effect-Heavy Method

Scenario:

A 2400-line method:
- validates input
- calls an API
- saves to the database
- logs
- sends emails
- redirects the user

## Mentor response

### What we know

This is not one problem. It is orchestration plus decisions plus side effects.

### What is risky

The method cannot be safely executed in a test because line 20 calls an API.

If that same API also blocks the app from running in dev/QA, this is exactly why
the vendor wrapper below is the *first* seam, not a later one — nothing runs
locally until a fake can replace it. See
`workflows/vendor-blocked-under-test-workflow.md`.

### Current behavior to characterize

- What validation errors appear?
- When is the API called?
- What is saved?
- When is email sent?
- What gets logged?
- What redirect happens?
- What happens on API failure?
- What happens on database failure?

### First seam

Wrap the API call.

Example:

```csharp
public interface IVendorClient
{
    VendorResponse Submit(VendorRequest request);
}
```

### Smallest safe next step

Do not rewrite the method.

First extract the API call behind a wrapper and use the real implementation in production.

Then add a test double in tests.

### What not to do yet

- Do not redesign the whole workflow.
- Do not convert the page to MVC.
- Do not change validation rules.
- Do not change database behavior.
