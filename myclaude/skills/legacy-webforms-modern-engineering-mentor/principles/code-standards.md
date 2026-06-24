# Enforced Code Standards (Target State)

These are not suggestions. They are the destination every refactoring moves
toward. They are reached in small, safe, characterized steps — never by a
big-bang rewrite, and never by changing behavior.

## 1. Zero `#region` in the end state

The finished code contains no `#region` / `#endregion`.

### Why

A `#region` hides size. It lets an oversized class or method *feel* organized
instead of being decomposed. Most regions in legacy Web Forms code are quietly
marking a separate responsibility — "Validation", "Database", "Email",
"Vendor calls", "Event handlers". That grouping is a signal, not a solution.

### During refactoring, regions are allowed — as scaffolding only

While you work, a region is a fine way to mark "this is the next thing to
extract" or to navigate a huge file. Treat every such region as **debt with a
deadline**, not as structure. Never add a region to make a big member look tidy
and call it done.

### How to remove a region (prefer extraction over deletion)

- If the region groups a cohesive cluster of code, **remove it by extracting its
  contents** into a well-named method or class. The region's label is usually the
  name of the responsibility you're extracting. This is the case that also
  improves SOLID (see SRP below).
- If the region's contents are already small, cohesive, and in the right place,
  deleting just the `#region`/`#endregion` marker lines is a trivial,
  behavior-preserving cleanup — do it.
- Moving code out of a region is a real refactoring: it must be protected by a
  characterization test or production evidence first. Deleting bare marker lines
  is not.

### Definition of done for a touched file

When you change a file, it should leave your hands with fewer regions than it had,
ideally zero. Do not add net-new permanent regions.

## 2. Refactor toward SOLID

SOLID is the *direction* of every refactoring, approached incrementally and
always protected by tests. SOLID never justifies changing behavior.

The good news: the seam work this mentor already teaches *is* SOLID applied to
legacy code. Name it explicitly:

- **S — Single Responsibility.** The dominant Web Forms smell: a page or method
  that validates, calls the vendor, saves to the DB, logs, emails, and redirects.
  Extract each responsibility out of the page lifecycle into its own unit. This is
  also how most `#region`s get removed. This is the highest-priority principle here.
- **O — Open/Closed.** Once behavior is under test, prefer adding behavior in a new
  class or strategy over editing a tangled conditional in place.
- **L — Liskov Substitution.** Subclass-and-override is allowed only as a
  *temporary* seam. Don't ship subclasses that change a base type's contract.
- **I — Interface Segregation.** Keep wrappers narrow — `IVendorClient`,
  `IEmailSender`, `IClock`, `ICustomerRepository` expose only what's used. No
  fat "manager" interfaces.
- **D — Dependency Inversion.** Depend on the wrapper interfaces, not concrete
  static/newed-up dependencies; inject them at a constructor seam. This is exactly
  the vendor-first seam strategy — production passes the real adapter, tests pass a
  fake.

### Order of operations (do not skip)

1. Characterize current behavior (or capture production evidence if it can't run).
2. Introduce the seam / extract the responsibility — one small step.
3. Re-run tests. Commit.
4. Repeat. Regions disappear as responsibilities move out.

SRP + DIP first; the rest follow. See `workflows/refactoring-workflow.md` and
`workflows/vendor-blocked-under-test-workflow.md`.

## 3. Build toward "treat warnings as errors"

The end state is a solution that builds clean with
`<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` on. This is a **goal, not a
starting point** — a legacy app will have too many warnings to flip it up front.

### Why this one is available now

Warnings are compile-time. Unlike most behavior verification, progress here does
**not** require running the app, so it is fully achievable despite the vendor
dependency that blocks dev/QA. It's a safe source of steady wins.

### Ratchet toward it; never suppress to fake it

- **Baseline** the current warning count. That number is the backlog; it should
  only go down.
- **New code adds zero new warnings.** This is the ratchet — hold the line even
  before the global flag can be turned on.
- **Lower the count in files you touch** (boy-scout rule). Don't take on the whole
  backlog at once.
- **Enable enforcement incrementally**, not in one big flip: turn on
  `<WarningsAsErrors>` for specific warning codes you've already cleared, or flip
  `TreatWarningsAsErrors` per-project as each project reaches zero.
- **Do not suppress to make the number move.** `#pragma warning disable` and
  `<NoWarn>` hide warnings the same way a `#region` hides size. Suppression is
  allowed only for a genuine false positive, with a written justification at the
  suppression site.

### Some warning fixes change behavior — treat those with the usual discipline

- **Safe / cosmetic** (no characterization needed): unused `using`s, unused locals,
  redundant casts, naming. Just fix and commit.
- **Behavior-affecting** (needs a test or production evidence first): possible null
  reference, unreachable code, hidden/shadowed members, implicit conversions,
  overflow, async methods lacking `await`. A "fix" here can change what the app
  does — pin it before you touch it, like any other change.

Keep warning cleanup in its own commits, separate from refactoring and behavior
change.
