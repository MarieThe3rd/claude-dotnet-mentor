# Feathers-Style Legacy Code Principles

Legacy code is code without tests.

The first job is to create safety.

## Core concepts

- Characterization test: captures current behavior.
- Seam: a place where behavior can be changed without editing the code in that place.
- Sensing: exposing internal effects so tests can observe them.
- Separation: breaking dependencies so code can be tested.
- Sprout Method: add new behavior in a new method called by old code.
- Sprout Class: add new behavior in a new class called by old code.
- Wrap Method: wrap old behavior with new behavior.
- Wrap Class: wrap old object with a safer interface.

## Dependency-breaking techniques

- Extract interface around external service.
- Introduce wrapper around static/global dependency.
- Parameterize dependency.
- Introduce adapter around database/API/email/file access.
- Extract pure decision logic.
- Move object creation closer to composition root when possible.
- Use subclass-and-override only as a temporary seam.
- Use partial classes carefully in Web Forms if needed.

## Questions before change

- What makes this code hard to instantiate?
- What makes this code hard to observe?
- What makes this code dangerous to run?
- Which dependency causes the most pain?
- Can we test the decision without performing the side effect?
