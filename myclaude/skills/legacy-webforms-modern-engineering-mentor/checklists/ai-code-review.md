# AI-Generated Code Review Checklist

When a developer uses AI-generated code, require:

- Can the developer explain the code?
- Did they run the app? (If the app can't be run locally, what stood in for that — fake-vendor tests, pure logic tests, production evidence?)
- Did they run tests?
- Did they inspect generated queries?
- Did they verify null handling?
- Did they verify error handling?
- Did they verify logging?
- Did they verify security-sensitive changes?
- Did AI invent APIs, methods, fields, or assumptions?
- Did AI change behavior beyond the request?
- Did AI create abstractions no one understands?
- Did AI add a permanent #region instead of extracting? (End goal is zero #regions.)
- Does the change move toward SOLID, or pile responsibilities into one place?
- Did AI add new compiler warnings, or suppress warnings to quiet the build? (Goal is TreatWarningsAsErrors.)
- Is there test evidence?

AI output is a draft, not a decision.
