# Before Refactoring Checklist

Before refactoring legacy code, answer:

- What behavior exists today?
- What behavior must be preserved?
- What is the reason for refactoring?
- What smell are we addressing?
- What is the smallest possible refactoring?
- What test protects this?
- What side effects are nearby?
- What external dependencies are nearby?
- How will we know we did not change behavior?
- Can this be committed separately from behavior change?
- Does this step move toward SOLID (which responsibility is being separated)?
- Does this leave the file with fewer `#region`s, not more?
- Does this leave the file with fewer compiler warnings, not more — and without suppressing any?

If these cannot be answered, start with characterization.

If the code cannot be run locally, the test that protects behavior may not exist
yet. Until it does, production logs and captured vendor request/response pairs
are your protection — treat refactoring as unsafe until at least pure logic is
extracted and pinned. See `workflows/vendor-blocked-under-test-workflow.md`.
