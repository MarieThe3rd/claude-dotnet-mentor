# Getting an Un-runnable, Vendor-Coupled App Under Test

## When to use this

Use this workflow when the app **cannot be built or run** in dev/QA because a
vendor API dependency (or similar hard external coupling) blocks it, and the
vendor calls are made **directly, in many places**.

This is the situation the other workflows assume away. `webforms-under-test-workflow.md`
opens with "Phase 1: Build and run." If you cannot run the app, you cannot start
there. Start here instead.

## The reframe

You cannot characterize a running system, so you do not start by exercising it.

But **"can't run it" is a starting condition, not a permanent fact.** The whole
point of this workflow is to remove it: once you fake the vendor (Phase 3), the
app runs in non-prod against the fake, and the standard
`webforms-under-test-workflow.md` resumes. Treat the can't-run state as the
problem you are here to eliminate — not a law of the project. Until that
milestone, production is the source of truth.

Two consequences drive everything below:

1. **The vendor is the first seam, not a later one.** Normally the vendor wrapper
   comes in "Phase 5: wrap side effects." Here it comes first, because nothing
   runs locally until a fake can stand in for the vendor.
2. **Production is your only source of truth for current behavior.** When you
   can't run it, reading the code tells you what it *looks like* it does, not
   what it *actually* does. The actual behavior lives in production logs,
   captured vendor request/response pairs, and database state.

Do not confuse "I read the code" with "I know the behavior." Legacy code is
exactly where that gap bites.

## Phase 0: Make current behavior observable (no behavior change)

The safest, most useful first deploy is usually **observability**, not a refactor.

- Add logging around every vendor call site: inputs sent, raw response, exceptions, timing.
- Log the decisions made before and after each call.
- Confirm logs reach somewhere you can read them from production.

This changes no behavior, is low-risk to deploy, and gives you the evidence you
need to build trustworthy fakes and golden masters. It is a Sprout, not a rewrite.

Caution: vendor traffic and logs may contain PII, credentials, or tokens.
Sanitize before capturing or storing anything as a test fixture.

## Phase 1: Map the vendor surface (sensing)

With direct calls everywhere, first catalog them. For each call site record:

- The vendor operation called (method / endpoint).
- Inputs and their source (page fields, Session, DB, config).
- Return shape and how it is consumed.
- Exceptions thrown and how they are handled.
- Side effects that happen around the call (DB writes, emails, redirects).

The goal is a finite list of vendor *operations actually used* — usually far
smaller than the number of call sites. That list becomes your interface.

See `templates/seam-catalog.md` and `checklists/legacy-seams.md`.

## Phase 2: Introduce the vendor seam

1. Define a narrow interface covering only the operations from Phase 1:

   ```csharp
   public interface IVendorClient
   {
       VendorResult DoThing(VendorRequest request);
       // ...only the operations actually used
   }
   ```

2. Wrap the real vendor SDK/HTTP in a **thin pass-through adapter** with no logic:

   ```csharp
   public class VendorClientAdapter : IVendorClient
   {
       public VendorResult DoThing(VendorRequest request)
           => RealVendorSdk.DoThing(request); // pass-through only
   }
   ```

   This adapter is the only code that touches the real vendor. It is too simple
   to need a test.

3. Replace direct calls **one site at a time**, behavior-preserving. Use a
   constructor/parameter seam so production still uses the real adapter by
   default but tests can inject a fake (Feathers: Parameterize Constructor):

   ```csharp
   private readonly IVendorClient _vendor;

   public OrderPage() : this(new VendorClientAdapter()) { }   // production default
   public OrderPage(IVendorClient vendor) { _vendor = vendor; } // test seam
   ```

   Each replacement is one tiny commit. Do not batch them.

## Phase 3: Build a fake vendor — now you have a local harness

Create a `FakeVendorClient` that:

- Returns canned responses you control (seed from captured production pairs).
- Records the requests it received, so tests can assert on them.
- Can be told to throw, to characterize error paths.

This is the unlock: extracted logic — and eventually pages — can run against the
fake. The vendor no longer blocks a local test environment, because in tests the
vendor is the fake.

> **Milestone — the can't-run-it condition ends here.** From this point, non-prod
> runs are possible against the fake. Any standing note that says "the app can't
> be run" is now out of date — it can, in non-prod, with the fake vendor. What
> remains true is narrower: production is still the only source of truth for *real*
> vendor behavior, so keep capturing prod request/response pairs to keep the fake
> honest. Once this milestone is reached, rejoin `webforms-under-test-workflow.md`.

## Phase 4: Extract pure decision logic away from the vendor

The logic that decides **what to send** and **what to do with the response** is
pure and testable with no vendor at all. Sprout it out of:

- Page_Load, click handlers, GridView events
- static helper chains
- data-access classes that also hold business rules

Move it into plain classes that take inputs and return decisions. See
`workflows/characterization-testing-workflow.md` steps 1–4.

## Phase 5: Characterize at two levels

- **Pure logic tests** — no vendor, no fake. Fast. Pin the decisions.
- **Interaction tests against the fake** — golden master of *what calls we would
  make to the vendor* and *what we do with each canned response*. Seed inputs and
  expected vendor responses from the production pairs captured in Phase 0.

Name tests for what currently happens, not what should happen:

```csharp
[Fact]
public void Checkout_WhenVendorReturnsDeclined_CurrentlyLeavesOrderPendingAndSendsNoEmail() { }
```

If a captured production case surprises you, that is a characterization win, not
a bug to fix yet. Record it; do not change it in the same step.

## Phase 6: Only now refactor, and only with a test holding each step

Follow `workflows/refactoring-workflow.md`. Keep characterization, mechanical
refactoring, and behavior change in separate commits.

## What "deployable" means here

You still cannot fully run the app in QA, so deploy confidence comes from:

- Pure logic tests green.
- Fake-vendor interaction tests green against production-captured fixtures.
- New production logging confirming real behavior matches the characterized behavior.
- A simple, fast rollback.

Treat the first few production deploys as experiments: small, observable, reversible.
