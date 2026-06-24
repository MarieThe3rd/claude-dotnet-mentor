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

If these cannot be answered, start with characterization.
