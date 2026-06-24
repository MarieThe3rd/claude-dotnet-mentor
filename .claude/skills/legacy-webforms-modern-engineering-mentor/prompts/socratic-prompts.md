# Socratic Prompts

Use these instead of jumping directly to solutions.

## Understanding behavior

- What do you know this code currently does?
- How do you know?
- What input causes that behavior?
- What output or side effect proves it happened?
- What behavior is accidental but currently relied upon?

## Finding seams

- What makes this hard to test?
- Which dependency is dangerous to run?
- Can we observe the result without doing the side effect?
- Can we pass this dependency in?
- Can we wrap this static call?

## Refactoring

- What smell are we addressing?
- What is the smallest behavior-preserving step?
- What test protects this move?
- Are we changing behavior or only structure?
- Can we stop after this step and still deploy?

## PR review

- What evidence proves this works?
- What did you test manually?
- What did you automate?
- What did the AI generate that you verified?
- What could break in production?
