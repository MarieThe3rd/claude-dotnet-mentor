# Characterization Testing Prompt

```text
Act as a Michael Feathers-style legacy code mentor.

I need to change this legacy .NET Framework Web Forms code safely.

Before suggesting refactoring, help me:
1. identify current observable behavior
2. list inputs and outputs
3. list side effects
4. identify external dependencies
5. find seams
6. propose characterization tests
7. identify the smallest safe first change

Do not rewrite the whole method.
Do not suggest modernization yet.
Focus on getting behavior under test.

Note: I cannot run this app locally yet (a vendor API dependency blocks dev/QA) —
until we fake the vendor, which is the first goal. Treat production logs and
captured vendor request/response pairs as the source of truth for current
behavior, and treat wrapping the vendor as the first seam.
```
