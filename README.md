# Claude Legacy Web Forms Mentor Pack

A ready-to-drop-in `.claude/` folder that turns Claude Code into a **mentor** for
safely getting a legacy .NET Framework Web Forms app under test and refactoring
it **without changing production behavior**.

It is built around three influences:

- **David Farley** — fast feedback, small batches, releasable software, continuous delivery.
- **Martin Fowler** — disciplined, behavior-preserving refactoring; code smells; naming.
- **Michael Feathers** — characterization tests, seams, dependency breaking, sprout/wrap.

The goal is *not* to make Claude write all the code. It is to make Claude help you
understand existing behavior, add characterization tests, find seams, refactor in
small safe steps, and review PRs with evidence.

## Designed for the hard case: an app you can't run

This pack assumes the situation many real legacy apps are in: **the app cannot be
built or run in dev/QA** (here, a vendor API dependency blocks it, and vendor calls
are made directly all over the code). That changes the strategy — production logs
and captured vendor request/response pairs become the source of truth, and the
vendor becomes the *first* seam. See
`skills/legacy-webforms-modern-engineering-mentor/workflows/vendor-blocked-under-test-workflow.md`.

This is the **starting** condition, not a permanent one. The first goal of that
workflow is to *remove* it by faking the vendor — once a fake exists, the app runs
in non-prod against it and the normal under-test workflow resumes. The pack treats
"can't run it" as the problem to eliminate, not a fact to live with.

---

## Install

This pack ships as a folder named **`myclaude/`** plus an **`.mcp.json`** file. To
use it, place the folder contents at the **root of your application's repository**
renamed to `.claude/`, and copy `.mcp.json` to the repo root next to it:

```text
your-legacy-app-repo/
  .claude/        <-- the contents of myclaude/ go here
  .mcp.json       <-- the Microsoft Learn MCP server config (see below)
  src/
  YourApp.sln
  ...
```

```bash
# run from your repo root, with the unzipped pack in ./pack:
cp -r pack/myclaude/. .claude/
cp pack/.mcp.json .mcp.json
```

On Windows PowerShell:

```powershell
Copy-Item -Recurse pack\myclaude\* .claude\
Copy-Item pack\.mcp.json .\.mcp.json
```

Commit `.claude/` to the repo so the whole team shares the same mentor. Then open
the repo in Claude Code (CLI, VS Code, or JetBrains).

> The files only work once they're under `.claude/` — that's how Claude Code
> discovers the skill, agents, and commands. The `myclaude` name is just so the
> pack doesn't collide with an existing `.claude/` before you've looked at it.

---

## The four ways to use it

### 1. The skill (automatic)

`skills/legacy-webforms-modern-engineering-mentor/` loads automatically when you
talk about Web Forms / legacy .NET code, characterization tests, seams, or PR
review. You don't invoke it explicitly — its description triggers it. It carries
the principles, workflows, checklists, and templates the mentor reasons from.

It runs in two **modes**:

- **Coach mode (default)** — leads with questions and checklists so *you* make the
  engineering decisions.
- **Unblock mode** — for when coaching isn't what you need (see `/unblock` below).

### 2. The `/unblock` command (when you're stuck)

Type `/unblock` in Claude Code. The mentor stops asking questions, **diagnoses why
you're stuck** (unknown behavior, no seam, can't observe, can't run it, don't know
the smallest step, brittle test, fear of breaking prod), then **decides the help**:
either names the concrete next move for you to implement, or writes the single
smallest safe step for you to review. The safety rules still apply.

```text
/unblock the Submit_Click test keeps calling the real vendor API
```

You can also run `/unblock` with no argument and it'll ask what you're stuck on.

### 3. The agents (focused mentors)

Ask Claude to use one of the subagents in `agents/` for a specific job:

| Agent | Use it for |
|---|---|
| `legacy-webforms-mentor` | Overall strategy: what to characterize, where the seams are, the smallest safe next step. |
| `characterization-test-mentor` | Capturing current behavior in tests before changing anything. |
| `pr-review-mentor` | Fair, evidence-based PR review focused on behavior, deploy risk, and test evidence. |

```text
Use the legacy-webforms-mentor agent.
I have a 2400-line Web Forms method that validates, calls the vendor API, saves to
the database, logs, and sends email. Help me find characterization targets and the
first seam before I touch anything.
```

### 4. The prompts (copy-paste anywhere)

`skills/.../prompts/` holds standalone prompts you can paste into any fresh chat —
including outside Claude Code. Each one already states the can't-run-the-app
constraint, so the assistant on the other end has the context it needs.

---

## Microsoft best practices (Microsoft Learn MCP server)

The pack ships an `.mcp.json` that connects Claude Code to the **Microsoft Learn
MCP server** — Microsoft's official, remote MCP server that serves trusted,
up-to-date documentation and code samples straight from Microsoft Learn.

```json
{
  "mcpServers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

- **Remote, streamable HTTP, no authentication, free.** Nothing to install or sign in to.
- Exposes tools to search the docs, fetch a full article, and search code samples.
- After copying `.mcp.json` to your repo root, run `/mcp` in Claude Code to confirm
  the `microsoft-learn` server is connected. (You can also add it manually with
  `claude mcp add --transport http microsoft-learn https://learn.microsoft.com/api/mcp`.)
- Optional: cap response size by appending `?maxTokenBudget=2000` to the URL.

**How the mentor uses it.** The skill is wired to prefer Microsoft Learn over
memory for Microsoft-specific guidance — .NET Framework / Web Forms / ADO.NET /
config / security APIs, what a specific compiler warning means and its
recommended fix (handy for the `TreatWarningsAsErrors` goal), and DI / async /
`IDisposable` patterns. It quotes the official guidance with the Learn URL so you
can verify.

**Important — it reconciles, it doesn't blindly apply.** Microsoft Learn describes
the *destination* (the modern, correct pattern). The pack's safety rules still own
the *sequencing*: characterize first, smallest step, no behavior change hidden in
a refactor. If official guidance conflicts with current behavior, that's a
deliberate, characterized behavior change to schedule — not a "the docs say so"
edit.

Source: [Microsoft Learn MCP Server overview](https://learn.microsoft.com/en-us/training/support/mcp).

---

## A sensible first session

1. Pick one risky flow (money movement, vendor integration, a frequently-broken page).
2. Ask the `characterization-test-mentor` agent to inventory its behavior, side
   effects, and dependencies.
3. Follow the **vendor-blocked workflow**: add logging around the vendor calls
   (safe, no behavior change), capture real request/response pairs from production,
   introduce a thin `IVendorClient` wrapper, build a fake, and extract the pure
   decision logic.
4. Write characterization tests against the fake and the extracted logic.
5. Only then refactor — one small step per commit.
6. When you get stuck at any point, `/unblock`.

---

## Folder structure

```text
your-legacy-app-repo/
  .mcp.json                          # Microsoft Learn MCP server config (repo root)
  .claude/
    agents/
      legacy-webforms-mentor.md
      characterization-test-mentor.md
      pr-review-mentor.md

    commands/
      unblock.md                     # the /unblock help mode

    skills/
      legacy-webforms-modern-engineering-mentor/
        SKILL.md                     # entry point + modes
        principles/                  # Farley / Fowler / Feathers + code-standards.md
        workflows/
          vendor-blocked-under-test-workflow.md   # start here if you can't run the app
          webforms-under-test-workflow.md
          characterization-testing-workflow.md
          refactoring-workflow.md
          pr-review-workflow.md
          junior-developer-coaching.md
        checklists/
        prompts/
        templates/
        examples/
```

## Guardrails the mentor keeps, in every mode

- Characterization or production evidence comes **before** any behavior-affecting change.
- One small step at a time. No big-bang rewrite, no Web Forms → ASP.NET Core as step one.
- Never mix refactoring and behavior change — separate commits.
- The vendor is the first seam; nothing runs locally until a fake can replace it.
- AI-generated code is a draft, not a decision — you must be able to explain and verify it.

## Enforced target state

Three standards every refactoring drives toward, in small safe steps
(`skills/legacy-webforms-modern-engineering-mentor/principles/code-standards.md`):

- **Zero `#region`s in the end state.** Regions are allowed as temporary
  scaffolding while you refactor, but the finished code has none. A region usually
  marks a hidden responsibility — remove it by *extracting* its contents into a
  well-named method or class, not by deleting the marker lines alone.
- **Refactor toward SOLID** — Single Responsibility first (split the page/method
  that does everything), then Dependency Inversion (depend on injected wrapper
  interfaces like `IVendorClient`). SOLID is the direction, never an excuse to
  change behavior.
- **Build toward `TreatWarningsAsErrors`** — a goal, not a day-one switch, but one
  you can make progress on *now* since warnings are compile-time (the vendor
  blocker doesn't stop it). New code adds zero warnings; lower the count in files
  you touch; never suppress warnings to fake progress.
