---
description: Author a brainiac spec the ONE WAY — scaffold specs/EPIC-####-slug/, then write grounded requirements/design/tasks and gate with check --spec.
allowed-tools: Bash, Read, Edit, Write, Glob, Grep
---

# /brainiac:specify

Author a new spec for a change, the ONE WAY. brainiac uses its OWN uniform
convention everywhere: its home is `‹repo›/specs/EPIC-####-slug/` and exactly
ONE template trio (`requirements.md`, `design.md`, `tasks.md`). It NEVER reads,
adapts to, or migrates a repo's legacy spec homes. You write ONLY into
`specs/EPIC-####-slug/`.

**Argument:** the change title (a short human phrase). Optional: `--repo <path>`
(target repo, default the current repo), `--epic EPIC-####` (reuse an id).

## 1. Confirm the target repo is grounded

The spec must be authored against a grounded inventory. Check for the steering
file:

```bash
test -f "<repo>/.brainiac/steering/structure.md" && echo grounded || echo ungrounded
```

If `ungrounded`, STOP and tell the operator:

> This repo is not grounded yet. Run `/brainiac:ground` first, then re-run
> `/brainiac:specify`.

Do not scaffold an ungrounded repo — `brainiac specify` will refuse anyway.

## 2. Scaffold the ONE WAY spec home

Run the scaffolder. It mints (or reuses) the epic id and creates the template
trio under `specs/EPIC-####-slug/`:

```bash
brainiac specify "<title>" --repo "<repo>"
```

Add `--epic EPIC-####` to reuse an existing id. The command prints the
`epicId`, the created `dir` (always `specs/EPIC-####-slug`), and the three
file paths. If it refuses (ungrounded, or the dir already exists), read the
printed error, fix the cause, and re-run. brainiac will not touch any path
outside `specs/EPIC-####-slug/`.

## 3. Author the content, GROUNDED in the inventory

Read the steering inventory before writing a word:

```bash
cat "<repo>/.brainiac/steering/structure.md"
cat "<repo>/.brainiac/steering/tech.md"
cat "<repo>/.brainiac/steering/product.md"
cat "<repo>/.brainiac/steering/design-system.md"
```

If the epic links a research artifact (its `research:` field / `## Research` section points
at `research/<NNNN>-<slug>/`), read that `report.md` too and cite it for any non-obvious
design decision — a sourced claim beats an unsourced one.

Then fill the scaffolded files in `specs/EPIC-####-slug/`. The spec supports an
integrated mockup/prototyping pipeline with three tiers:

| Tier | What | When |
|---|---|---|
| 1 | `## Screen structures` section in `design.md` | Always |
| 2 | Wireframes (Mermaid flow + HTML/CSS) in `mockups/wireframes/` | Agent-suggested |
| 3 | Detailed mockups in `mockups/detailed/` | Agent-suggested |

### 3a. Write `requirements.md`

Write `## Context`, then `## Requirements` as EARS-style bullets. When a
requirement is computational, express it as the I/O contract table. Write
`## Out of scope`. ALWAYS write a runnable `## Verification` check.

For every external service in the flow (mail provider, payment gateway, identity
provider), record what state it keeps SERVER-SIDE and how its prod behavior
diverges from sandbox — a vendor's own suppression list or a prod-only verify
short-circuit has invalidated designs that only changed internal state. Verify
each claim against the linked research or the vendor's docs, or stamp
`[NEEDS-CLARIFICATION]`.

### 3b. Evaluate UI impact

Scan requirements + grounded inventory for UI surfaces using three criteria:

(a) requirements mention screen, surface, view, page, modal, or dialog keywords,
(b) grounded inventory contains UI framework components (PascalCase exports from
.tsx/.jsx files), (c) requirements contain route or endpoint patterns serving
HTML or renderable content.

**No UI detected:** "This appears to be a backend-only epic — skip wireframes? [Y/n]"
If PM confirms, go to step 3e (design.md) with "No UI changes."

**UI detected:** "This epic touches N screens: [list]. Generate wireframes? [Y/n/s]"

- [Y] Yes, generate wireframes for all screens
- [n] Skip, go to design.md
- [S] Pick specific screens (presents numbered list; hidden if only one screen)

**Ambiguous:** If requirements are unclear, ask PM for clarification rather than
guessing. On reverse mismatch (agent detects UI, PM disagrees), PM enters [n]
and agent records the decision in design.md.

**Record the verdict.** Set `ui_impact: detected` or `ui_impact: none` in `design.md`
frontmatter (replacing the `<detected | none — declare one>` placeholder), and write the
one-line reason into `## Screen structures`. A flow that adds or changes a sign-in,
consent, account-linking, or any user-facing screen is **`detected`** even when the bulk
of the work is auth/token/back-end plumbing (e.g. SSO/OIDC) — the visible screen is the
UI surface. When `detected`, you must produce a mockup (Tier 2/3) or record a justified
`UI-WAIVER:` line, or the spec gate (`check --spec`, `analyze`, `handoff`) will fail.

**Confirm the trigger placement.** For every `ui_impact: detected` repo, present the
INFERRED trigger surface — where the user reaches this feature (a button, a menu, a
calendar cell, a dialog) — and ask confirm-or-correct: "I infer the trigger lives on
<surface>. Confirm or correct." Record the answer in `## Screen structures` as
`UI-PLACEMENT: confirmed by operator — <surface>` (a mockup reference,
e.g. `UI-PLACEMENT: mockups/detailed/login.html`, also satisfies the gate). A mockup
proves the pixels,
not the placement — the gate fails a detected spec that carries no UI-PLACEMENT record,
and an inferred-but-unconfirmed placement is exactly how EPIC-0009 put the DayOff
trigger on the DayTypeRenderer when the operator meant the Calendar HeaderMenu.

### 3c. Generate wireframes (if PM confirmed)

Generate low-fidelity wireframes into `mockups/wireframes/`:

- **Screen flow diagram:** a **Mermaid** flowchart fenced in `design.md` (`flowchart`),
  showing screen connections (navigation, modals, transitions). Mermaid renders natively
  in GitHub PRs and diffs as text.
- **Per-screen layouts:** low-fidelity **HTML/CSS** into `mockups/wireframes/` — semantic
  boxes for element placement; opens in any browser, no build step.
- **State coverage:** Loading, Empty, Error, Populated for each screen.
- **React Native:** an HTML/CSS phone-frame mock for the low-fi tier (the `render_target`
  field in `design-system.md` still selects the RN branch; hi-fi stays JSX).

Present: "Wireframes generated. Review and approve? [Y/n]"

- [Y] Accept → proceed to detailed mockups
- [n] Skip → go to design.md

**Iteration (max 3 rounds):** PM provides feedback as plain text. Agent makes
changes and re-presents. After 3 rounds without agreement, record the
disagreement in design.md under `## Open Decisions` and proceed.

**Log the picks.** Each question this section asks the PM — wireframe accept/skip, detailed-mockup
pick, UI placement — is logged under `## Decisions` in `design.md`: the question, EVERY option, the
choice, why, the date, the repos affected (`### D-NNN …`; shape in the design.md template). Log the
epic-level mockup pick in the brain's `epic.md ## Decisions` too.

**Fallback:** If token limit is reached, reduce screen count (most complex first)
and note the limitation.

### 3d. Generate detailed mockups (if PM confirmed)

Detect design system from `.brainiac/steering/design-system.md`:

"Wireframes approved. Found [Name] ([N] components). Generate detailed mockups? [Y/n/c]"

- [Y] Use detected design system
- [n] Skip, wireframes are sufficient
- [c] Custom: specify a different component library

**Use the design specialist.** Invoke the `frontend-design` skill
(`Skill({skill: "frontend-design:frontend-design"})`) BEFORE authoring `mockups/detailed/`
— it supplies the production-grade aesthetic bar (distinctive typography, cohesive color,
purposeful composition) and avoids generic AI output. brainiac owns the contract (PII `@example.com`, WCAG 2.1, design-system tokens from
`.brainiac/steering/design-system.md`, the `[-- ComponentName (NEW) --]` placeholder +
auto-task rule); the skill supplies the taste. For the low-fi wireframe tier, tell it to
stay **restrained** (schematic, not maximalist).

Generate hi-fi mockups using design system components into `mockups/detailed/`:

- **Web:** HTML+CSS using design system tokens
- **React Native:** JSX+StyleSheet or layout JSON with Yoga-compatible flexbox

**PII-safe content:** All emails use @example.com. All URLs use
<http://example.com>. Never use real values from inventory or source files.

**Accessibility:** WCAG 2.1 minimums (44×44 touch targets, focus outlines,
contrast ratios). HTML/SVG-free mockups use semantic landmarks + `aria-label`. React Native:
`accessibilityRole`, `accessibilityLabel`, `accessibilityState`.

**Iteration:** Up to 3 rounds (same protocol as wireframes).

**Missing components:** Render with dashed-outline placeholder
`[-- ComponentName (NEW) --]`. Auto-create task in tasks.md under
`## New components`.

**Fallbacks:** If design system detection fails, use generic component set with
a warning. If token budget exceeded, reduce screen count (most complex first)
and note limitation.

### 3e. Write `design.md`

**Precedent check first (A1+A2).** Before writing the Approach, scan the brief and the
requirements for precedent intent — "mirrors", "like X", "follows X", "same as X", or a
scope that reuses an existing flow's action verb. When any is present:

1. **Unconditionally** enumerate the same-verb family from the grounded repo — the
   endpoints/DTOs/flows with decision-relevant attributes (single vs multi-ID shape,
   sync/async, authorization guard, UI trigger). Never skip the list because the brief
   already names a candidate — the family list doubles as the "deviate toward what" menu.
2. Operator picks/confirms the precedent X from the list.
3. Per-dimension inherit-or-deviate asks against what X ACTUALLY has — mechanics,
   authorization, request shape, scope, UI placement — each grounded in X's real
   guard/DTO shape/endpoint/trigger.
4. Record in `## Precedent`: chosen precedent, rejected candidates, and the dimensions
   verdicts. The spec gate fails a spec that cites a precedent without a filled record
   here (presence only, never content). Nothing cites a precedent? Delete the section.

Write `## Approach`, `## Affected symbols` (cite stable names, mark NEW/MODIFY),
and `## Data / contracts`. When the repo's work adds an EF migration, write the line
`EF migration: yes` in `## Data / contracts` — it is what makes brainiac label the repo's Jira
task at design time and at every later stage. Fill the `## Screen structures` section:

- If wireframes/mockups exist: enrich with layout details, element references,
  and state annotations from those artifacts.
- If no UI changes: write "No UI changes."
- Verify `<!-- SCREEN-STRUCTURES-PLACEHOLDER -->` is replaced (the gate will
  fail otherwise).

### 3f. Write `tasks.md`

Write the `## Tasks` checklist. Each UI task references its mockup using a
relative path from the spec root:

```
- [ ] T-003: Build DashboardKpiGrid → mockups/detailed/dashboard.html
```

If missing components were identified during detailed mockup generation, add
a `## New components` section:

```
- [ ] T-00N: Create FilterChip component (needed by dashboard filter bar)
```

**A task whose new tests are EXPECTED to fail MUST carry `[red]`.** This is the
red half of red/green — a test-first task that lands a deliberately failing
suite, cleared by a later task. Put the token in the task BODY (after the id),
alongside `depends_on`:

```
- [ ] T-003: Write failing DayOffServiceTests, confirm the red suite [red] (depends_on: T-002)
- [ ] T-004: Implement ResetAsync, make the T-003 suite green (depends_on: T-003)
```

Without it the broker's verify rejects the very failure the task exists to
produce, and the run is booked failed — the task text saying "write failing
tests" is not enough, the machine only reads the token.

**Write the token exactly ONCE per task body.** Because it is free-position, a
second occurrence — including prose that quotes `[red]` while explaining what the
task is or is not — cannot be told apart from the annotation. brainiac refuses
the ambiguity instead of guessing: `brainiac check --spec` FAILS with
`ambiguous-red-marker`, and the broker refuses the spec source before it books an
attempt. Explain such a task in words that do not repeat the token.

**In a compiled language (C#, Java, Go, Rust, strict TS), split the signature
into its own earlier task.** A test calling a member that does not exist yet
fails to COMPILE rather than failing red, and a `[red]` commit may only touch
test files — so one task can never satisfy both. Land the signature plus a
`NotImplementedException`-style stub first, then the test task is genuinely
test-only. Placement matters: the
parser matches `T-###:` first and tests for `[red]` in what follows, so a token
placed BEFORE the id drops the task from the graph entirely. `brainiac check
--spec` warns when a task reads as test-first but carries no marker.

Where you are unsure of a decision, leave a `[NEEDS-CLARIFICATION]` marker in
place — `/brainiac:clarify` resolves these later. Never invent a fact about the
repo; cite the inventory or mark it for clarification.

## 4. Gate the spec

Lint the authored spec. This is the PII/secret gate plus the
clarification/verification gate:

```bash
brainiac check --spec "specs/EPIC-####-slug"
```

Fix every violation before declaring done:

- `pii` — remove the secret/PII; never echo the raw value.
- `unresolved-clarification` — either resolve it now or hand off to
  `/brainiac:clarify`.
- `missing-verification` — add the `## Verification` runnable check.
- `placeholder` — replace any `TODO`/`TBD`/`FIXME`.

Re-run `brainiac check --spec` until it returns 0. Only then report the spec as
authored, naming the `epicId` and the `specs/EPIC-####-slug/` directory.
