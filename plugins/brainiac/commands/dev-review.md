---
description: Epic-level implementer stress-test between handoff and develop/approve — per-repo context read, implementer-perspective grill, then gate + stamp `dev_review` on the epic home. Never autonomous; runs brain-first (epic-wide, from the brain) or repo-upward (a dev runs it from the target repo on the epic branch).
allowed-tools: Bash, Read, Edit, Glob, Grep, Skill
---

# /brainiac:dev-review

$ARGUMENTS

This is the **new pipeline stage** between `handoff` and `develop`/`approve`:

```text
ship (PM) → handoff → dev-review (here) → approve --agentic
                                         ↘ develop (human)
                                         ↘ broker/agent (hard gate)
```

`grill` (Phase 3.6 of `ship`) attacks the design from the **PM's** perspective — is the
plan coherent, are the trade-offs sound. `dev-review` attacks it from the
**implementer's** perspective, one question: *could I build this exactly as written?*
It runs once per epic, over every affected repo, and its pass/fail is what
`brainiac approve` requires before an epic can become agent-dispatchable — no dev
review, no autonomous run.

**Argument:** `--epic EPIC-####` — the epic to review (the flow opens with a Quick-or-detailed ask, Phase 0.5). There is no default and no
per-task or per-spec mode; the review and its stamp are epic-scoped.

---

## Phase 0: Resolve the Target (hard stop — never autonomous)

`--epic EPIC-####` is **required**. If it is missing from `$ARGUMENTS`, stop and ask
the operator which epic to review — do not guess, and do not fall back to "the most
recently handed-off epic." Confirm the epic home exists before doing anything else:

```bash
ls "epics/EPIC-####-slug/epic.md"
```

If it does not exist, refuse — `dev-review` reviews an existing, handed-off epic; it
never mints (`/brainiac:ship` mints). This command touches no code and writes no
stamp until Phase 3; Phases 1-2 are read-only reconnaissance.

---

## Phase 0.5: Mode — Quick or Detailed (ask first)

Before any reading, ask the operator, exactly:

> **Quick (today's flow) or detailed?**

- **Quick** — today's flow, unchanged: Phases 1-4 below run as written, nothing added.
- **Detailed** — the same Phases 1-4, plus the **decision walk-through** (Phase 1.5) between the
  context read and the implementer grill. Pick this for an epic whose ship-time choices the
  implementer should re-examine before building.

Never choose for the operator; if they gave no answer, ask again. Everything else in this command —
the stamp, the readiness record, `approve`, what the broker reads — is identical in both modes.

---

## Phase 1: Context — Read Every Affected Repo

Read the epic's `repos:` list from `epics/EPIC-####-slug/epic.md` frontmatter. For
**each** repo in that list, resolve `<repo-root>` — the repo checkout — the same way
handoff left it: the epic workspace first, the pushed branch checkout second.

```bash
# 1. epic workspace (still materialized) — <repo-root> = .references/.epics/EPIC-####/<repo>
ls ".references/.epics/EPIC-####/<repo>/specs/EPIC-####-slug"
# 2. fallback — the epic branch checkout, when the workspace was discarded post-handoff
#    <repo-root> = .references/<repo>
ls ".references/<repo>/specs/EPIC-####-slug"
```

Whichever candidate resolves is `<repo-root>`; `<spec-home>` is
`<repo-root>/specs/EPIC-####-slug`. Steering always lives at the repo root, never under
the spec home, so read it unconditionally from there:

```bash
cat "<repo-root>/.brainiac/steering"/*.md 2>/dev/null
cat "<spec-home>/requirements.md" "<spec-home>/design.md" "<spec-home>/tasks.md"
```

Refresh every home BEFORE reading it (the verb does this again at the gate — this step
protects the interview's judgments; a workspace 14 commits behind origin once read as
"the dependency never landed"):

```bash
git -C <repo-root> fetch origin +refs/heads/<branch>:refs/remotes/origin/<branch>
git -C <repo-root> pull --ff-only
```

A home that cannot fast-forward (diverged / dirty tree) or cannot reach origin is a
BLOCKING finding for that repo — record it and stop; the verb will refuse to stamp it
anyway. Never `reset`/`rebase` a home to force the refresh.

If **neither** home resolves for a repo, do not skip it silently — record it as a
blocking finding for that repo (spec unreachable) and carry it into Phase 3's report.
A repo dev-review cannot read is a repo it cannot clear.

---

## Phase 1.5: Decision walk-through (detailed mode only)

Skip this phase on Quick. Read-only until a decision actually changes.

**(a) The epic in brief.** Show a short description of the whole epic: the `## Goal` from
`epic.md`, then one line of scope per repo from the `## Per-repo spec map` / each repo's
`requirements.md`. When `epic.md` carries `mockups:` entries, print each canvas link
(`<slug>#<id>`) so the operator can open the design the epic was shipped from.

**(b) One decision at a time, grill-me style.** Load the log for ONLY the repos under review:

```bash
brainiac decisions --epic EPIC-#### --repo <repo>[,<repo>…] --json
```

Cross-repo decisions (the brain's `epic.md ## Decisions`) always show; a per-repo decision (that
repo's `design.md ## Decisions`) shows only when its repo is under review — a frontend-only
review never walks backend-only questions. For each decision, in log order, show the question,
EVERY option with its text, the current choice and why it was made, then ask: **keep it, or
change it?** Wait for the answer before showing the next. Every decision is shown — settled ones
too, not only the deferred ones.

**(c) A changed decision.** Edit the spec to match (the affected `FR-###`, `## Affected symbols`,
tasks), update that entry's `Choice` and `Why` in the log with the new date (never delete the
rejected option), correct the epic prose if the Goal states the old choice, then re-gate before
the next decision:

```bash
brainiac check --spec <spec-home>
brainiac analyze --spec <spec-home>
```

Fix what fails, then continue. A change that reaches another repo's spec is made there too.

**(d)** When the walk is done, continue into Phase 2 — the existing grill, then the gate and the
stamp (Phase 3).

**An epic with no log.** When `brainiac decisions` reports no log (`hasLog: false`: the epic was
shipped before the decision log existed), say so plainly, then fall back to what exists: the
`## Open Decisions` entries, `[DECISION: …]` replacements and dated operator bullets in each
`design.md`. Show them labelled **"reconstructed, may be incomplete"** and walk them the same way.
Never invent a decision, an option or a reason that no artifact records; say "not recorded" instead.

---

## Phase 2: Implementer Grill — "Could I Build This Exactly As Written?"

With every reachable repo's context loaded, invoke the grilling discipline in
**implementer perspective** — a narrower brief than `ship`'s design-attacker pass:

```text
Skill({skill: "brainiac:grill"})
```

Walk each repo's spec against four implementer questions, self-answering from the
grounded inventory (`.brainiac/steering/`) wherever it settles the question:

- **Affected symbols real** — does every symbol `design.md` names (NEW or MODIFY)
  actually exist, or not yet exist, where the spec says it does?
- **Blast radius of shared symbols** — for every requirement that touches a
  PRE-EXISTING or shared symbol (one the spec MODIFYs, or that other code already
  calls), resolve the symbol's OTHER usages from the grounded inventory
  (`.brainiac/steering/` + the repo itself) and ASK the operator the blast radius
  before anything is built: "is this change intended only for the uniqueness check,
  or import matching too?" A requirement can be satisfied while silently widening
  behavior nobody asked to widen (EPIC-0004 T-004 loosened pre-existing import
  merge-matching to `OrdinalIgnoreCase` and sailed every gate) — dev-review is
  pre-diff, so it is the stage that PREVENTS that instead of discovering it.
- **Technical schema fits repo reality** — do the proposed types, migrations, and
  interfaces match the repo's actual conventions and dependencies, not an assumed
  ideal? If the work adds an EF migration, `design.md`'s `## Data / contracts` must say
  `EF migration: yes` (it drives the repo's Jira label); add the line if it is missing.
- **Contracts consumable** — for every `[repo:name]` cross-repo annotation, can the
  declared consumer actually reach and use what the producer publishes, in the shape
  it publishes it?
- **Task graph sane** — do `tasks.md`'s `depends_on` edges reflect a buildable order,
  with no task hiding an undeclared prerequisite?
- **Cross-repo pass** — check plan.md's contract ordering against the sequencer's
  injected edges — contracts publish before consumers.
- **Epic summary honest** — read the epic home's prose (Goal / Cross-repo plan /
  Verification in `epics/EPIC-####/epic.md`) against the spec trio. A contradiction is a
  gate finding: correct the epic prose before stamping, or HALT if the *spec* is the
  wrong side. This is a semantic check only this gate can make — EPIC-0013's spec said
  encrypted-at-write while its Goal said "plaintext — encryption deferred", and two
  dev-review passes stamped green without looking sideways at the summary the approver
  actually reads.

Record every unresolved branch as a `[NEEDS-CLARIFICATION] <the open question>` marker
on the affected `requirements.md`/`design.md` line — the same notation and the same
resolver as everywhere else in brainiac. Immediately offer to resolve them:

> Dev-review added N markers. Resolve now? [clarify / later]

On `clarify`, run `/brainiac:clarify <spec-dir>` per affected repo; on `later`,
continue — Phase 3's gate will surface them again.

For each challenge the grill **resolved**, record it under `## Dev Review notes` in
`design.md` — a symbol verified real (or confirmed not-yet-existing where the spec says
NEW), a schema/migration that fits the repo's actual conventions, a `[repo:name]`
contract confirmed consumable in the shape published, a hidden prerequisite surfaced and
ordered, a cross-repo contract ordering confirmed. One bullet per load-bearing finding:
what was checked, the verdict, and anything to **watch** while building it. This is the
enrichment the dev-review grill exists to produce — the findings land in the spec the
dev/broker reads, not just the markers for the branches that stayed open. Do not
transcribe the interview; capture only what a cold builder cannot recover from the code
or the checkboxes alone.

**Never hand-author or hand-edit `dev-review.md`.** That file is a machine-generated
readiness record owned by the `brainiac dev-review` verb (Phase 3) — it carries a
`kind: dev-review-readiness` frontmatter marker, a digest of the reviewed spec (`digest:`,
the v1 value older binaries verify, plus `digest_v2:` from newer binaries — a reader verifies
the record at the highest version it implements), and an
ISO timestamp. The broker's reconcile parses exactly that shape to authorize dispatch;
a hand-written `dev-review.md` is silently rejected (`no readiness record`), so the epic
stays gated and the daemon never picks it up. Grill findings go in `design.md`
`## Dev Review notes` — never in `dev-review.md`.

**Record every blast-radius answer in the spec itself** — this is what turns the ask
into something the epic-review reverse-direction lens can enforce later. Where the
operator's answer says the change is NARROWER than the touched semantics, write an
explicit boundary line in `design.md` under the affected symbol:
`MUST-NOT-CHANGE: <what stays exactly as-is, and for which callers>`. Where the answer
says it is BROADER, add an explicit extra requirement in `requirements.md` covering the
other usage. Either way, one `## Dev Review notes` bullet names the symbol, the other
usages found, the question asked, and the operator's answer — so a reviewer reading the
spec cold sees both the boundary and why it is there.

---

## Phase 3: Gate + Stamp (all-or-nothing across repos)

Run the CLI verb from the brain repo root:

```bash
brainiac dev-review --epic EPIC-####
```

For each repo in scope it re-runs `brainiac analyze --spec <dir>` (must end green —
errors block) and checks for zero unresolved `[NEEDS-CLARIFICATION]` markers. The
stamp is **epic-level and all-or-nothing**: it writes `dev_review: <date>` to
`epics/EPIC-####-slug/epic.md` frontmatter and appends a dated `## Dev Review` entry
(one verdict line per repo reviewed) **only when every repo in scope is green** — a
partial pass stamps nothing.

On `BLOCKED`, the command prints the still-failing repos and their findings. Act on
them — resolve markers, fix the analyze violations, or reconcile a spec-unreachable
repo from Phase 1 — then re-run `brainiac dev-review --epic EPIC-####` until it
stamps.

### Verify the stamp/record landed (mandatory — not complete until this passes)

A green grill in your head is not a reviewed epic — the artifact the verb owns must
actually exist on disk, or the epic stays gated. Confirm it before declaring done:

- **Repo-upward** — the readiness record the broker reconciles:

  ```bash
  head -2 specs/EPIC-####-slug/dev-review.md
  ```

  The second line must read `kind: dev-review-readiness`. If instead you see prose you
  wrote (`verdict:`, `context:`, a findings table), you skipped the verb — run
  `brainiac dev-review --epic EPIC-####` now so it overwrites the file with the real
  record. Then **commit and push** that record to the epic branch: an uncommitted record
  in the worktree is not durable — the daemon's next checkout refresh can discard it,
  and reconcile only trusts what has landed on the remote branch.

- **Brain-first** — the epic-level stamp:

  ```bash
  rg '^dev_review:' epics/EPIC-####-slug/epic.md
  ```

  It must show a date, not `none`. A stamp that never landed reads `none` and authorizes
  nothing.

---

## Phase 4: Seam — Print the Next Step

Once the stamp lands, print the seam into authorization, exactly:

```text
next: commit and push epic.md, then brainiac approve --epic EPIC-#### (interactive)
```

Run from the brain root, `dev-review` grants no agentic authorization itself — `brainiac
approve` is a **separate, interactive, never-autonomous** step that an operator runs
deliberately. `dev-review` only proves the design is implementable as written; `approve` is
the human say-so that lets the broker act on it. (On the repo-upward path below, the
brain-cred `dev-review reconcile` mirrors a reviewed repo into `agentic_repos` on its own —
see that section.)

---

## Repo-upward path: reviewing from inside a target repo

Everything above assumes a brain-root checkout. `dev-review` also runs from **inside a target
repo**, on the epic branch, against that repo's own `specs/EPIC-####-slug/` — no brain checkout
required. The CLI auto-detects which context it's in: an `epics/EPIC-####-slug/` directory at
the root means brain-first (Phases 0-4 above); a `specs/EPIC-####-slug/` directory with no
matching `epics/` entry means repo-first. Same command either way:

```bash
brainiac dev-review --epic EPIC-####
```

Run from the repo, Phase 1's context read and Phase 2's implementer grill still apply, scoped
to this one repo's spec. On green it writes a **readiness record** in the repo — reviewer
identity, date, and a digest of the reviewed spec content — to
`specs/EPIC-####-slug/dev-review.md`, plus a `dev_review` patch to the repo's own
local status cache (`.brainiac/status.local.json`), and prints the seam:

```text
next: commit + push specs/EPIC-####-slug/dev-review.md to the epic branch, then brainiac dev-review reconcile --epic EPIC-####   (run at the brain, or let the broker daemon do it)
```

The record never touches the brain by itself. A **brain-credentialed** actor mirrors it up:

```bash
brainiac dev-review reconcile --epic EPIC-####   # or: --all, to sweep every epic
```

`reconcile` re-verifies each affected repo's readiness record **at the origin epic-branch tip**
(reviewer identity present + the digest still matching the spec at that sha — a spec edited
after review fails the check and blocks
that repo's mirror, no manual demote needed) and mirrors **each trusted repo INDEPENDENTLY**
into `agentic_repos` on the brain's `epic.md`, alongside `dev_review: <date>`. There is no
all-or-nothing barrier: a repo with no record, a stale record, or a demoted record never blocks
a sibling's mirror, and the broker's dispatch gate authorizes on `agentic_repos` membership, so
a mirrored repo becomes dispatchable immediately. The epic-wide `agentic: approved` stamp is
**derived** only once `agentic_repos` covers every repo the epic lists. There is no separate
`brainiac approve` call on this path; the review that proves a repo implementer-ready is the
same act that authorizes the broker for it. The **post-merge hook** installed on the brain's git
checkout runs `brainiac dev-review reconcile --all --plan` after a merge: it prints which epics a
reconcile would mirror or re-arm and writes nothing. Apply with `brainiac dev-review reconcile
--epic EPIC-####` (or `--all`) at the brain — or let the broker daemon's own reconcile do it.

**Brain-first + `approve` stays the alternative for brain-holding operators.** Running
`dev-review` from the brain root behaves exactly as Phases 0-4 above describe — it stamps
`dev_review` only, and the separate, interactive `brainiac approve --epic EPIC-####` remains
the authorization step for that path. Pick whichever context you're actually in; both paths
converge on the same `epic.md` fields, so a human `develop` session or the broker never has to
know which one produced them.

---

## Complete

Summarize for the operator: the epic id, the repos reviewed and their verdicts,
markers added (and whether they were resolved or deferred), and — on a clean
stamp — the `brainiac approve --epic EPIC-####` seam from Phase 4. `dev-review`
writes nothing but the stamp and, via `/brainiac:clarify`, resolved markers; it never
touches code, tests, or the task graph itself.
