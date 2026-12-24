# DocDD Skill Operation Flow & Gap Analysis

> **Human-perspective flow & responsibility split** (the two-layer split of skills the human invokes
> vs. skills the AI runs internally) is documented in
> [`ONBOARDING.md` §6-0](ONBOARDING.md#6-0-what-the-human-does-responsibility-split)
> (日本語: [`ONBOARDING.ja.md` §6-0](ONBOARDING.ja.md#6-0-人が何をするか責任分担)).
> This document covers the detailed flow including all skill dependencies.

## 1. Overall Flow

```mermaid
flowchart TD
    START([Project Start]) --> INIT

    subgraph PHASE01["Phase 0→1: Initialization"]
        INIT["/init-project\n· Ask for overview / tech stack / dev rules\n· Generate docs/**\n· Generate CONTEXT.md"]
    end

    INIT --> REQ

    subgraph PLAN_PHASE["Implementation Planning (at each feature start)"]
        REQ["/create-requirements\n· Interview on User Story\n· Define goal image (REQUIRED):\n  what the user can do when done /\n  primary journey / non-goals\n· Define AC conditions\n· Generate docs/01_requirements/user_stories/US-XXX.md\n· Update constraints.md\n· Q6: record the material the requirement\n  was decided from in ## 関連 (offer a\n  research note for material outside the repo)"]
        REQ -.->|optional review| DR
        DR["/doc-review\n· Independent agent reviews docs (requirements or spec)\n· AC testability via the shared\n  ac-readiness.md checks (advisory)\n· Process docs: walks 2nd-lap / resume /\n  exemption / dependency backflow\n  (process-walkthrough.md)\n· Checks completeness / reference direction\n· §6: conclusions with no recorded basis,\n  ADRs missing the rejected-options section\n  (advisory)\n· Returns verdict: ✅/⚠️/❌"]
        SPEC["/create-spec\n· Draft application spec (what the app does)\n· from approved requirements + goal image\n  (no goal image yet: drafts anyway and\n  reports 相互チェック未了)\n· E2E scenarios (REQUIRED), one file each\n  in docs/01-02_e2e/ (range: two-way with\n  requirements and spec):\n  E2E-001 → AC-001, AC-003 (cross-cutting)\n· Generate docs/02_spec/ (status: draft)\n· Step 2b: material behind the spec in ## 関連\n· Step 2c: ADR candidates — draft only\n  the ones the human says yes to\n· Independent review + HUMAN approval"]
        REQ --> SPEC
        SPEC -.->|optional review| DR
        SPEC -->|"bundled (standard): same branch,\none PR approves US+spec+E2E+plan"| PLAN
        SPEC -.->|"staged: after human approval"| PLAN
        REQ -.->|small change: skip spec| PLAN
        PLAN["/create-exec-plan\n· Approved US: draft the plan, show the\n  expanded view, ask only the decisions\n  (scope, NOT READY, n/a, E2E findings)\n· No approved US: interview on goals & scope\n· Process-changing plan: require a\n  walkthrough AC (laps, not description matching)\n· Define AC-001~\n· Define at least one [E2E] AC\n  (AC-NNN: [E2E] ...) from E2E-NNN,\n  or from the US goal image if spec skipped\n· documentation-only plan: no [E2E] AC —\n  record E2E: n/a in the Decision Log\n· ## Sources: per-AC pointer to the US bullets\n  and spec section it condenses (n/a with a reason)\n· AC readiness check (R1-R5):\n  rewrite NOT READY ACs with the user\n· Save to exec-plans/active/\n· Update priority tasks in CONTEXT.md"]
        PLAN --> SF
        PLAN -.->|"autonomous path:\none run-exec-plan invocation"| DRIVER
        SF["/start-feature (manual path)\nrun-exec-plan Step 0 does the same\non the autonomous path\n① Confirm baseline with run-tests\n② Select the exec-plan (AC)\n③ AC readiness check (R1-R5)\n   NOT READY → ask the user\n④ Load CONTEXT.md\n⑤ Load invariants.md + the US/spec\n   sections in ## Sources\n⑥ Decide branch name\n⑦ Record start in progress log\n⑧ Implementation order: red-first,\n   then stable layer first"]
    end

    SF --> IMPL

    subgraph IMPL["Implementation Loop"]
        DRIVER["/run-exec-plan (opt-in)\nStep 0: prepare — plan, own branch,\nbaseline, docs, start record (0d)\nStep 0b: AC readiness gate over ALL\nunchecked ACs — NOT READY → HALT (a),\nloop never starts\nStep 0c: place each [E2E] test RED\nbefore any AC is implemented\nThen per AC: read sources→red test→implement\n→verify→re-anchor→next\n(a) before any code for a functional AC:\nhold it, go on with unrelated ACs,\nask all held questions together\nStep 4a: once every AC is - [x], run\ndocode-review — MANDATORY here\n(after a sweep of pre-pr ①②).\n❌ with 人の判断が要る → HALT (f);\n❌ with only impl errors / missing tests\n→ self-repair + NEW review (max 2)\n✅/⚠️ → Step 4b pre-pr\n(report-only); Step 4c draft PR only\nif invoked with 「PR まで」\nHalts only on stop conditions;\neach HALT is a decision request"]
        SOURCES["Step 1b: read the AC's sources\n· the US bullets + spec section\n  named in the plan's ## Sources\n· NOT the implementation code\n· separate outcome / contradiction /\n  cannot be opened → HALT (a)"]
        REDFIRST["Write the failing test\n(red-first / INV-T02)\n· transcribe given/when/then from\n  the AC line AND its sources\n· run it: valid red required\n· record the red → expectation frozen\n· cannot transcribe → HALT (a)"]
        REANCHOR["Step 3a: spec re-anchor\n· does the implemented behavior do what\n  the AC's spec section describes?\n· impl gap → fix | test gap → new red-first test\n· spec contradicts the AC /\n  source cannot be opened → HALT (a)\n· record it on the AC-NNN done line"]
        CODE["Code change\n(Write / Edit)"]
        HOOK["PostToolUse hook\n⚠ Warning message only\n(does not block)"]
        CDF["/check-doc-freshness\nUpdate docs corresponding to\nchanged files via tracks: field"]
        CI["/check-invariants\nVerify no INV-XXX violations"]
        RT["/run-tests\nRun tests + spec alignment gate\n(forbids adjusting tests to match impl)\nred-first run: classify valid vs invalid red"]

        DRIVER -->|drives inner loop| SOURCES
        SOURCES -->|goal received in full| REDFIRST
        REDFIRST -->|valid red observed| CODE
        CODE --> HOOK
        HOOK -.->|manual, or auto via driver| CDF
        HOOK -.->|manual, or auto via driver| CI
        HOOK -.->|manual, or auto via driver| RT
        CDF --> CODE
        CI --> CODE
        RT -->|green| REANCHOR
        RT -->|red: fix| CODE
        REANCHOR -->|一致: check the box, next AC| DRIVER
        REANCHOR -->|gap vs. the spec section| CODE
    end

    IMPL --> PREPR
    DCR ==>|"autonomous: Step 4b\n(report-only), then Step 4c\ndraft PR if asked at invocation"| PREPR
    IMPL -.->|"optional, manual path\n(no run-exec-plan)"| DCR
    DRIVER ==>|"mandatory once every AC is - [x]\n(Step 4a)"| DCR
    DCR["/docode-review\n(mandatory on autonomous completion,\noptional on the manual path)\n· Independent agent reviews the diff\n· Against ACs AND the US/spec sections\n  in the plan's ## Sources\n· Tests vs ACs (independence)\n· Process diffs: walks the laps, incl.\n  dependency backflow (call-site table,\n  then grep — the sites the diff did NOT\n  touch are the point)\n· No implementation context\n· Returns verdict: ✅/⚠️/❌, each finding\n  classified 実装の誤り / テストの不足 /\n  人の判断が要る (by the reviewer)\n· Step 4a ❌: 人の判断が要る → HALT (f),\n  else driver repairs (max 2 rounds)"]

    subgraph PREPR_PHASE["Before PR Creation"]
        PREPR["/pre-pr\n① check-invariants\n② check-doc-freshness\n③ check-doc-invariants\n④ Confirm review_checklist\n⑤ run-tests + AC coverage check,\n   incl. [E2E] AC covered and green\n   (uncovered → blocks PR)\n   + red-first evidence per AC (⚠️ only)\n⑤b process-walkthrough evidence (⚠️ only)\n⑤c ## Sources + spec re-anchor record (⚠️ only)\n⑤d docode-review verdict recorded?\n   for autonomous completions (⚠️ only)\n⑥ Update exec-plan progress checkboxes\n⑦ Completion boundary: not completed → ℹ️,\n   ACs left → ⚠️, implementation changed\n   after the complete commit → ❌\n⑧ Confirmation sheet (every AC done):\n   evidence per AC + [E2E] demonstration,\n   in .claude/views/ (not committed)\n   + 違和感: 未定 → ⚠️ only;\n   a fix whose AC is done → marked"]
    end

    PREPR --> CONFIRM
    CONFIRM{"HUMAN confirms every AC of the plan\nwith the confirmation sheet (pre-pr ⑧):\n[E2E] by seeing the flow run,\nfunctional ACs by reading the sheet\n(before a PR, or in PR review)\n+ asked once: does anything differ from\nwhat you had in mind? (違和感 —\nrecorded, never blocks)"}
    CONFIRM -->|findings| IMPL

    subgraph COMPLETE_PHASE["Completion (on the implementation branch, before the merge — same PR)"]
        COMPLETE["/complete-exec-plan\n① Human confirmation record?\n   (the human's words or a PR approval,\n   transcribed — else stop and ask;\n   documentation-only: their delegation\n   of the AC check also counts)\n   + the second question (違和感):\n   transcribe the answer; none → go on\n② All AC checkboxes + run-tests:\n   tests, AC coverage, [E2E] passing (else hold)\n③ Move active/ → completed/\n④ Update CONTEXT.md priority tasks\n⑤ The complete commit = the boundary\n   between the agent's work and the\n   human's confirmation"]
    end

    CONFIRM -->|confirmed| COMPLETE
    COMPLETE --> PR
    PR["Create the PR, or push to the open one → Merge\n(merge only with the complete commit and\nno implementation change after it)"]
    PR -->|"finding before the merge:\nhuman reopens the plan → active/"| IMPL
    PR --> NEXT
    NEXT{Next plan exists?}
    NEXT -->|Yes| PLAN
    NEXT -->|No| GC_WAIT

    subgraph GC_PHASE["Periodic Maintenance (weekly)"]
        GC_WAIT["Standby"]
        GC["/gc\n① Full scan: check-doc-freshness\n② Full scan: check-invariants\n③ Full scan: check-doc-invariants\n④ Document lifecycle cleanup\n  (+ research notes due for a recheck\n  that a current decision cites — candidates;\n  + 違和感 tally, counts only)\n⑤ update-context\n⑥ Generate GC report"]
        GC_WAIT -->|Weekly or after large merge| GC
        GC --> GC_WAIT
    end

    subgraph SPEC_PROMO["Spec Version Promotion (sprint boundary)"]
        SPECBR["spec/* branch\n· Accumulate next-version spec (docs only)\n· In-version fixes commit to main directly"]
        PROMO["/promote-spec\n· Drift guard: check 次版戻し markers survived\n  the merge of main (stop if a line is gone)\n· Diff main vs the spec branch → classify NEW/CHANGED/REMOVED ACs\n  and E2E scenarios (by E2E-NNN)\n· Find stale impl + in-flight collisions,\n  incl. E2E collisions with no AC change\n· ADR candidates: CHANGED/REMOVED items\n  no ADR on the branch names (asked, not gated)\n· HUMAN decision, then merge --no-ff\n· Tag new target snapshot (spec-target-*); prev already tagged, seed baseline on 1st\n· Create reconcile exec-plan for stale ACs\n  (carries an [E2E] AC; re-opened ACs are\n  re-tested red-first against the new spec)"]
        SPECBR --> PROMO
    end

    PROMO -->|reconcile + new-AC plans| PLAN

    UC["/update-context\n· On phase transition\n· On priority task change\n· On tech stack change\n(called automatically from gc)"]
    GC --> UC
```

> **Note**: `complete-exec-plan` updates `CONTEXT.md` **directly** in its own Step 5; it does not invoke the `update-context` skill. Only `gc` calls `update-context` internally.

---

## 2. Skill Call Relationships

| Caller | Callee | Type |
|--------|--------|------|
| `create-requirements` | `create-spec` | Handoff (suggests next step) |
| `create-requirements` | `doc-review` | Optional handoff (user-triggered) |
| `create-spec` | `doc-review` | Handoff (suggests independent review of the spec) |
| `create-spec` | `create-exec-plan` | Handoff (after human approval of the spec) |
| `pre-pr` | `check-invariants` | Internal call |
| `pre-pr` | `check-doc-freshness` | Internal call |
| `pre-pr` | `check-doc-invariants` | Internal call |
| `pre-pr` | `run-tests` | Internal call |
| `start-feature` | `run-tests` | Internal call (manual path; on the autonomous path `run-exec-plan` Step 0 does the preparation) |
| `run-exec-plan` | `run-tests` | Internal call (per AC — once for the red-first run before implementing, once to verify; via Skill tool, `run-tests` is model-invocable) |
| `run-exec-plan` | `docs/01_requirements/` + `docs/01-02_e2e/` + `docs/02_spec/` | Not a skill call — Step 1b **reads** the sections the plan's `## Sources` names, and Step 3a re-reads the spec section before checking the box |
| `run-exec-plan` | `check-invariants` | Internal call (per AC, inline) |
| `run-exec-plan` | `check-doc-freshness` | Internal call (advisory) |
| `complete-exec-plan` | `run-tests` | Internal call |
| `complete-exec-plan` | `check-doc-invariants` | Internal call (DOC-INV-012 on the plan alone, before it moves out of `active/`) |
| `complete-exec-plan` | —— | Updates `CONTEXT.md` directly (does not call `update-context`) |
| `gc` | `check-doc-freshness` | Internal call (full scan) |
| `gc` | `check-invariants` | Internal call (full scan) |
| `gc` | `check-doc-invariants` | Internal call (full scan) |
| `gc` | `update-context` | Internal call |
| `promote-spec` | `create-exec-plan` | Handoff (suggests new-AC plans after promotion) |
| `promote-spec` | `start-feature` | Handoff (reconcile exec-plan → begin reconciliation) |
| `run-exec-plan` | `docode-review` | Internal call, **mandatory** (Step 4a) — runs once every AC is `- [x]`, after the sweep and before `pre-pr` (Step 4b); a ❌ verdict halts with stop condition (f) |
| `run-exec-plan` | `pre-pr` | Internal call (Step 4b, inline — `pre-pr` is not model-invocable), after a ✅/⚠️ review, in report-only mode so nothing the review saw changes |
| `run-exec-plan` | —— | Step 4c: push the branch and open a **draft** PR — only when the human asked for it (「PR まで」) in the instruction that started this run, and Step 4b has no ❌ |
| —— (human-invoked, optional) | `docode-review` | Standalone independent code review before `pre-pr`, on the manual (`start-feature`) path — spawns a subagent via the Agent tool (no internal caller on this path) |
| `PostToolUse` hook | —— | Warning message only (no skill call) |

> **Shared reference file (not a skill):**
> [`.claude/skills/init-project/adr-format.md`](.claude/skills/init-project/adr-format.md)
> — the ADR format for `docs/00_project/decisions.md` (the section for the options considered and why
> they were rejected is required), when a decision is an ADR candidate, and the procedure at the sites
> that ask: `init-project` (Q2), `create-requirements` (Q6, a requirement-level choice), `create-spec`
> (Step 2c) and `promote-spec` (Steps 3, 5 and 7) list candidates and draft an ADR only for each one
> the human says yes to; `doc-review` (§6) reports a conclusion with no recorded basis; `update-context` reads only the technology and process ADRs.
> None of them is a gate — a no stops nothing — because recording that is enforced gets written after
> the fact. `create-requirements` (Q6) and `create-spec` (Step 2b) are the matching entry for the
> material itself: `## 関連`, and a research note under `docs/00_project/research/` for material that
> exists only outside the repository. All of it is background, never a source.
>
> **Shared reference file (not a skill):**
> [`.claude/skills/init-project/research-note-format.md`](.claude/skills/init-project/research-note-format.md)
> — a research note is an observation of the outside world as of `collected`, never rewritten and
> never turned into an ADR. Material that can change carries `recheck_by` (the human sets it at
> `create-requirements` Q6; `n/a（理由）` for what cannot change). `gc` ④ reports, as candidates, the
> notes due for a recheck that a current decision still cites; the human looks at the outside world
> again, appends the result, and — if it changed — writes a new note and routes any decision change
> separately. Deprecated notes are never deleted.
>
> **Shared reference file (not a skill):**
> [`.claude/skills/create-exec-plan/process-walkthrough.md`](.claude/skills/create-exec-plan/process-walkthrough.md)
> — the laps to walk when a plan changes a **process** (a loop, a resumable run, a stop condition, a
> gate, an exemption, or a single source other rules consume). `create-exec-plan` (Q3e) requires the
> plan to carry a walkthrough AC, the implementer records the laps, `doc-review` (§2c) and
> `docode-review` walk them against the diff, and `pre-pr` (⑤b) checks the record exists (⚠️ only).
> It exists because comparing call-site descriptions cannot see a process that deadlocks: the
> descriptions agree and the states do not. The laps run in two directions — six forward through
> what the change added, and one (**dependency backflow**) inward from every existing site that
> consumes what changed, since a single-source edit alters those sites' input requirements without
> editing a character of them. The six forward laps apply where the change alters a state transition;
> a change that only alters what other sites read (a single source's rule, a record format, a step
> name) walks the backflow lap alone, and walks the forward laps from any consumer it finds
> behaving differently.
>
> **Shared reference file (not a skill):**
> [`.claude/skills/create-exec-plan/ac-sources.md`](.claude/skills/create-exec-plan/ac-sources.md)
> — the `## Sources` table an exec-plan carries (which US bullets and which spec section each
> one-line AC condenses), and the two moments it is read: **before** drafting the test
> (`run-exec-plan` Step 0b for readiness and Step 1b, `start-feature` Step 1b / Step 2) and
> **before** the AC's box is checked (`run-exec-plan` Step 3a — the spec re-anchor). A row that
> cannot be opened halts the loop rather than falling back to the one-liner. `create-exec-plan` (Q3d)
> writes the table, `promote-spec` writes it for reconcile plans against the *new* spec (and has rows
> a promotion breaks repointed before pushing), `pre-pr` (⑤c) reports a missing table or re-anchor
> record (⚠️ only), `check-doc-invariants` (DOC-INV-012) blocks on a file an active plan's row names
> that does not exist (❌ — before a PR, only rows in a plan the PR changed or added, or naming a file
> it deleted or renamed; other plans' rows are listed apart for their owners, and `gc` blocks on
> all), and `docode-review` judges the diff against the sources rather than the one-liner. It exists because the AC line is a condensation by design —
> `spec-gate.py` parses `AC-(\d{3}):`, so the verifiable detail stays in the US and the spec, and
> without a pointer it never reaches the implementer. Documents are in three classes there: sources
> (a test may be drafted from them), **background** (`docs/00_project/**` — ADRs and research notes —
> and the parts of layers 1–2 that are not a source section; read for *why*, never transcribed; a row
> naming one is NOT READY), and **not read** (the code, the tests, and `docs/03_design/**` down).
>
> **Shared reference file (not a skill):**
> [`.claude/skills/complete-exec-plan/completion-boundary.md`](.claude/skills/complete-exec-plan/completion-boundary.md)
> — what `completed` means (a human confirmed every AC of the plan, and the record of it is in the
> plan's Decision Log — not "the PR merged"), the **complete commit** that marks the boundary between
> the agent's work and that confirmation on the implementation branch, the merge condition (no
> intermediate state; a plan is sized for one branch and one confirmation, `create-exec-plan` Q3f),
> how to find the boundary and the implementation changes after it, and reopening before the merge.
> It also holds the **discrepancy record** (Decision Log bullets beginning `- 違和感`): what the human said
> differs from what they had in mind even though the ACs are met, transcribed at confirmation with
> its 種別 and 扱い. It never blocks completion — `pre-pr` ⑧ and `complete-exec-plan` report the
> points whose 扱い is 未定 (⚠️), and `gc` tallies them; a point to fix goes to the existing
> procedures (reopening before the merge, 変更のルーティング) once the human has named the AC the
> fix stands on, and is marked as fixed when that AC is done again. For a documentation-only plan
> the human may **delegate the AC-by-AC check** to the agent (a `- 確認の委任:` record stands where
> the confirmation does); the second question is never delegated.
> `complete-exec-plan` applies it (entry condition, commit, reopen), `pre-pr` ⑦ reports against it
> (❌ only for implementation changed after the complete commit, or an unchecked AC inside the
> completed plan), `docode-review` and `pre-pr` find
> the plan in `completed/` through it, and `run-exec-plan`, `start-feature` and `gc` point at it.
>
> **Shared reference file (not a skill):**
> [`.claude/skills/create-spec/e2e-interaction.md`](.claude/skills/create-spec/e2e-interaction.md)
> — when an `E2E-NNN` scenario **freezes** (when the exec-plan that names it in `## Sources` is
> finalized; before that, scenario, US and spec may correct one another in either direction — an
> approved one still through the routing; approval is per document, the freeze is per plan), and
> **complement detection**: a scenario stating an outcome nowhere in its comparison set (the row's
> sources, the goal images of the row's US and of its `由来ジャーニー` USs, and the US / spec
> sections of its `満たす AC`) is a detected requirements
> gap, which a human resolves (① promote it, ② drop it, ③ rework thin requirements).
> `create-exec-plan` (Q3d) resolves it before the freeze, `start-feature` (Step 2) asks the
> human, and `run-exec-plan` halts with (a) at Step 0b (backstop 0c / 1b / 3a) — these gate sites
> are the only ones that halt. `check-doc-invariants` (DOC-INV-006's symmetric check, via `pre-pr` ③
> and `gc` ③) and `doc-review` run the same comparison as **advisory** sites: they report
> (⚠️ 要決定 / ⚠️ 要確認 / ℹ️ deferred), never block and never edit. Each scenario also traces upward —
> `由来ジャーニー` (the US journey it realizes) and `満たす業務要求` (its outer anchor in
> `docs/00_project/`, background) — checked by DOC-INV-006. A plan deferred until a promotion is not
> started by `run-exec-plan`, and `promote-spec` lists it for the human to lift.
>
> **Shared reference file (not a skill):**
> [`.claude/skills/run-tests/red-first.md`](.claude/skills/run-tests/red-first.md) — the red-first
> procedure (INV-T02): write the test from the AC before its implementation, observe a **valid** red,
> record it (which freezes the expectation), then implement. `run-exec-plan` (Step 0c / Step 2a),
> `run-tests` (red-first run), `start-feature` (implementation order), `pre-pr` (evidence check, ⚠️
> only) and `docode-review` all reference it. The action on
> failure differs by site — HALT for the unattended loop, ask the human on the manual path, report
> only after the fact — for the same reason as readiness below: deciding an expected result the AC
> does not state is an outer-gate call.
>
> **Shared reference file (not a skill):** `run-exec-plan` (every HALT), `start-feature`, `pre-pr` ③,
> `create-spec`, `promote-spec` and `check-doc-invariants` apply
> [`.claude/skills/run-exec-plan/decision-requests.md`](.claude/skills/run-exec-plan/decision-requests.md)
> — the human decides, the agent writes it down. A decision is put to the human in product words,
> with every option, what each changes (the edit as a diff), the routing where one is needed and a
> recommendation. Once the human decides, the agent drafts the edit (the document that lost a
> contradiction, a repointed `## Sources` row, a deferral bullet, a scenario migration, an AC
> rewrite) and applies it only after the human approves that diff; landing it on `main` or
> `spec/<label>` is on the human's instruction. The unattended loop still edits neither document.
>
> **Shared reference file (not a skill):** `pre-pr` (⑧), `run-exec-plan` (Step 4c) and
> `complete-exec-plan` (Step 2 / 2b) apply
> [`.claude/skills/complete-exec-plan/confirmation-sheet.md`](.claude/skills/complete-exec-plan/confirmation-sheet.md)
> — the material a human confirms every AC with: the expanded view's frame with the evidence filled
> in (approved text, each test in product words, red before green, the re-anchor) and, for each
> `[E2E]` AC, a demonstration from a real run at the sheet's commit. `[E2E]` ACs are confirmed by
> seeing the flow work, functional ACs by reading the sheet. The sheet is a temporary file under
> `.claude/views/`, put into the PR for a reviewer; it is never a confirmation itself. Its
> 「確認してほしいこと」 block ends with the **second question** — does anything differ from what you
> had in mind, the ACs being met or not — and, for a plan with an `[E2E]` AC, invites trying one
> thing of the human's own, off the script; the answer is recorded as the discrepancy record.
>
> **Shared reference file (not a skill):** `create-requirements`, `create-spec`, `doc-review`,
> `create-exec-plan` and `e2e-interaction.md` apply
> [`.claude/skills/create-spec/bundled-approval.md`](.claude/skills/create-spec/bundled-approval.md)
> — the standard is to approve one feature's definitions in **one PR**: the human answers the
> requirements dialogue, the agent drafts the spec, the scenarios and the plan on the same branch
> and has them reviewed, and the human approves by merging, reading the expanded view. Before that
> merge, the documents in the bundle are read from the definition branch; approval and the
> scenario freeze both happen at the merge. Approving stage by stage remains available.
>
> **Shared reference file (not a skill):** `create-exec-plan` (drafting mode) applies
> [`.claude/skills/create-exec-plan/expanded-view.md`](.claude/skills/create-exec-plan/expanded-view.md)
> — when the plan is drawn from an approved US, the agent drafts it and shows the human an expanded
> view (the approved text quoted in through-flow order, the agent's own wording marked, the decisions
> first) as a temporary file under `.claude/views/` (not committed). Only the decisions are asked; the
> plan file is written once every question is answered, and its Decision Log records the commit the
> view was generated from. The checks and their sites do not change — only who writes and how the
> human is shown.
>
> **Shared reference file (not a skill):** `create-exec-plan` (Q3c), `start-feature` (Step 1b),
> `run-exec-plan` (Step 0b) and `doc-review` (§2) all apply
> [`.claude/skills/create-exec-plan/ac-readiness.md`](.claude/skills/create-exec-plan/ac-readiness.md)
> — the AC readiness (testability) checks R1–R5. It is read, not invoked; the criteria are identical
> at the four sites and only the action on NOT READY differs (rewrite with the user / ask the user /
> HALT / advisory). `doc-review` embeds the file's content in the subagent prompt, since an
> independent agent has no session context to inherit it from.

> **Invocation mode:** Among the callees above, `run-tests` is model-invocable
> (`disable-model-invocation: false`), so its callers invoke it via the Skill tool; the other
> *internal-call* callees keep `disable-model-invocation: true` and are executed inline by following
> their `SKILL.md` steps (the Skill tool is not exposed for them). `docode-review` is also
> model-invocable (`false`) — it spawns an independent subagent via the Agent tool. Unlike the other
> *internal-call* callees, it now has **two** call paths: `run-exec-plan` Step 4a invokes it via the
> Skill tool as a **mandatory** internal call once every AC is `- [x]`, while on the manual
> (`start-feature`) path it still has no internal caller and the human invokes it directly.
> See `.claude/skills/docdd-reference.md` "検証スキルの呼び出しポリシー".

---

## 3. Gap List

### 3-1. Structural Hook Issues (Most Critical)

> **Note**: As of the current implementation, both `PostToolUse` and `UserPromptSubmit` hooks are configured in `.claude/settings.json` using Python (`python3`). G1 and G3 from the original analysis are resolved; the remaining hook concern is G2.

| # | Issue | Impact | Severity |
|---|-------|--------|----------|
| G1 | ~~`PostToolUse` hook specifies `shell: "powershell"`, non-functional on Linux/Mac~~ **Resolved** — hooks now use `python3` commands | — | ✅ Resolved |
| G2 | **Hook only displays a warning message and does not block** | Developer can ignore the warning and continue implementing | 🟡 Medium |
| G3 | ~~`UserPromptSubmit` hook does not exist~~ **Resolved** — `spec-gate.py` is already configured | — | ✅ Resolved |

### 3-2. Bypasses Before Implementation Starts

| # | Bypass | Result | Severity |
|---|--------|--------|----------|
| B1 | Issue "implement this" without running `create-exec-plan` | Implementation starts with no AC / undefined spec | 🔴 Critical |
| B2 | Begin **manual** implementation without running `start-feature` (the autonomous path does not need it: `run-exec-plan` Step 0 prepares the run) | Baseline tests unchecked; CONTEXT.md / invariants.md unread | 🟠 High |
| B3 | exec-plan exists but manual implementation is instructed while skipping `start-feature` steps | Step 0 (baseline check) is skipped; pre-existing failing tests go unnoticed | 🟠 High |

### 3-3. Bypasses During Implementation

| # | Bypass | Result | Severity |
|---|--------|--------|----------|
| B4 | Ignore hook warning after code change | Proceeds to next implementation without verifying docs | 🟡 Medium |
| B5 | Skip manual call to `check-doc-freshness` | Doc/impl drift accumulates silently | 🟡 Medium |
| B6 | Skip manual call to `check-invariants` | INV violations go undetected until just before PR | 🟡 Medium |
| B7 | Fix failing tests without going through the spec alignment gate | Test changes without spec justification occur (INV-T01 violation) | 🟠 High |

> **Inner-loop automation**: The bypasses above stem partly from the implementation
> loop being a *manual chain* (code → manually invoke CDF/CI/RT). `/run-exec-plan` provides an
> **opt-in autonomous inner loop** that, within a frozen AC set, runs implement → run-tests →
> check-invariants → advance without per-step confirmation, while still halting at the
> **outer gates** (B7's spec alignment gate, irreversible actions, ambiguous AC). It automates
> *execution*, not *governance* — see "自律実装ループ" in CLAUDE.md for the stop conditions.

### 3-4. Bypasses Before PR

| # | Bypass | Result | Severity |
|---|--------|--------|----------|
| B8 | **Create PR without running `pre-pr`** | All checks skipped: invariants, doc-freshness, review_checklist, tests, AC coverage | 🔴 Critical |
| B9 | Create PR despite ❌ in `pre-pr` results | Quality gate becomes meaningless | 🟠 High |

### 3-5. Bypasses in Completion

| # | Bypass | Result | Severity |
|---|--------|--------|----------|
| B10 | Merge a branch whose plan was not completed (no complete commit, or implementation changed after it) | The merge carries implementation no human confirmation covers; the plan stays in `exec-plans/active/` on `main` and CONTEXT.md goes stale. `pre-pr` ⑦ blocks the second case (❌) and reports the first (ℹ️ / ⚠️); `gc` ④ reports an all-`[x]` plan left in `active/` on `main` | 🟡 Medium |
| B11 | Skip weekly `gc` runs | Drift accumulates, increasing future correction cost | 🟡 Medium |

### 3-6. Goal Quality (a different axis from bypasses)

B1–B11 above are about **skipping gates**. There is a second axis: passing every gate while the
goal itself is too thin to steer autonomous implementation toward. The gaps found on that axis
(G-A … G-F) are listed below with where the flow above now closes each:

| # | Issue | Status |
|---|-------|--------|
| G-F | No layer defined the finished picture, so a spec could satisfy every requirement and still be the wrong thing; and per-AC greens never proved the through-flow | ✅ Resolved — `create-requirements` goal image (required) → `create-spec` E2E scenarios (required, one file each in `docs/01-02_e2e/`, `E2E-NNN → AC-xxx`) → `create-exec-plan` `[E2E]` AC → `run-tests` / `pre-pr` / `complete-exec-plan` E2E coverage gate |
| G-C | AC testability was only judged **inside** the loop, subjectively, after implementation had begun | ✅ Resolved — shared `ac-readiness.md` (R1–R5) applied at `create-exec-plan` Q3c / `start-feature` Step 1b / `run-exec-plan` Step 0b (NOT READY → loop never starts) / `doc-review` §2 |
| G-A | The acceptance test was written by the implementer, at the same time as the implementation, so it recorded the code's behavior rather than the AC — a green run proved nothing | ✅ Resolved — shared `red-first.md` (INV-T02): `run-exec-plan` Step 0c ([E2E] test placed red before the loop) / Step 2a (per-AC test red before implementing) / `run-tests` valid-vs-invalid red / `start-feature` order guide / `pre-pr` evidence (⚠️) / `docode-review` tests-vs-ACs check |
| G-B / G-D | The goal reaching the driver was one condensed line — the US bullets and the spec section it stands for were never opened (in), and a green run was never checked back against the spec the traceability points at (out) | ✅ Resolved — shared `ac-sources.md`: `create-exec-plan` Q3d (`## Sources` table) / `run-exec-plan` Step 1b (read the sources before drafting the test) + Step 3a (spec re-anchor before the box is checked) / `red-first.md` source set / `start-feature` Step 2 / `pre-pr` ⑤c (⚠️) / `docode-review` / `promote-spec` reconcile template |
| G-E | Mandatory final goal review (independent verification against the goal image, not just the ACs) | ✅ Resolved — `run-exec-plan` Step 4a runs `docode-review` mandatorily once every AC is `- [x]`, halting (stop condition (f)) on a ❌ verdict instead of handing off to `pre-pr`; the manual `start-feature` path keeps it optional |

---

## 4. Mandatory Gates vs. Optional Gates in the Flow

```mermaid
flowchart TD
  A[Implementation request] --> R["create-requirements (optional)"]
  R --> S["create-spec (optional)"]
  S --> B["create-exec-plan (optional)"]
  B --> C["start-feature (optional; manual path)"]
  B -.->|"autonomous path"| RX["run-exec-plan: one invocation\nStep 0 prepare → loop → sweep\n→ docode-review → pre-pr\n→ draft PR if asked (「PR まで」)"]
  RX ==> H

  C --> L[Implementation loop: optional checks]
  L --> L

  L -.->|manual path| DCR["docode-review\n(mandatory if run-exec-plan\ncompleted every AC; optional\non the manual path)"]
  L ==>|run-exec-plan completes\nevery AC — Step 4a| DCR
  DCR --> P["pre-pr (optional)"]
  P --> H{"Human confirms every AC\n(before the PR, or in its review)"}
  H --> Q["complete-exec-plan (optional)\ncomplete commit on the branch"]
  Q --> M[Create PR / push → Merge]
  M --> G["gc (optional, weekly)"]
  G --> Z[Done]
```

**Mandatory gates (impossible to skip): one, once it is required — CI.** All skills are manually
invoked, and hooks do not block execution. The CI workflow (`.github/workflows/docdd-checks.yml`)
runs, on every PR, the two checks a script can decide: the document lint
(`check_doc_lint.py --base`, DOC-INV-007〜012) and the completion boundary
(`check_completion_boundary.py` — an implementation change after a plan's complete commit, or an
unchecked AC inside a completed plan). A violation fails the job; it stops the merge once the job is
made a required status check in branch protection (a repository setting the human makes). Checks
that need a reading — AI review, the weekly `/gc` — are not run there.

> **Blocking *within* a skill is a different thing.** Once `pre-pr` or `complete-exec-plan` is
> actually run, an uncovered or failing `[E2E]` AC blocks PR creation / completion — it cannot be
> waved through the way an advisory warning can. The same holds for AC readiness inside
> `run-exec-plan`: a NOT READY criterion stops the loop from starting at all. That does not make the
> skills themselves unskippable; it means those checks are not optional for anyone who runs the gate.
>
> **Red-first is the deliberate exception to that pattern.** Inside `run-exec-plan` it blocks (a test
> that cannot be transcribed halts the loop; an invalid red stops implementation), but at `pre-pr` it
> is ⚠️ only (and `complete-exec-plan`, run on the same branch after `pre-pr`, does not report it
> again). The evidence is a hand-written Decision Log entry, so after the
> fact a missing line cannot be told apart from a missed note — and blocking there would mainly teach
> people to write the line retroactively, destroying the very evidence. It is enforced where it can
> still be observed, and merely reported where it cannot.
>
> The AC-sources checks follow the same shape for the same reason: inside `run-exec-plan` a source
> that contradicts its AC halts the loop (Step 1b / Step 3a), while at `pre-pr` ⑤c a missing
> `## Sources` table or re-anchor record is ⚠️ only. Back-filling either after the implementation
> exists would mean inferring the goal from the code, which is exactly the reading the rule forbids.
>
> Readiness is also the one check deliberately applied at **three** points on the path
> (`create-exec-plan` → `start-feature` → `run-exec-plan`), because each is the last moment before a
> different kind of cost: writing the plan, writing code by hand, and handing the plan to an
> unattended loop.
>
> **`docode-review` follows the same shape, inverted.** On the manual (`start-feature`) path it stays
> optional — a human already looked at the diff while writing it, so the marginal gap is smaller.
> Inside `run-exec-plan`, once every AC is `- [x]`, Step 4a calls it as a **mandatory, blocking**
> step: the driver and the reviewer of its own work would otherwise be the same agent from start to
> finish, which is exactly the self-verification bias the other three checks above cannot see (they
> all still run *inside* the same session that wrote the code). A ❌ verdict with a finding the
> reviewer classified as needing a human's judgement halts with stop condition (f); one whose
> findings are all implementation errors or missing tests is repaired by the driver under a fresh
> review, at most twice, then halts with (f) — the skill itself is still opt-in, but once chosen,
> this gate inside it is not.

> **Spec version promotion** (`/promote-spec`) is a separate, human-gated event that runs at sprint
> boundaries rather than on the linear path above. It merges a `spec/*` branch into `main`, tags the
> outgoing version (`spec-target-*`), and feeds reconcile / new-AC plans back into the planning phase.
> The merge is a deliberate human decision; the skill only assists analysis before and bookkeeping after.
> Collisions are found by AC-ID **and** by `E2E-NNN`, so a scenario rewritten with no AC line changed
> still shows up; edits made outside a promotion are caught weekly by `/gc`'s E2E backstop, which also
> reports scenarios no plan has taken up (derived from the `## Sources` rows — there is no ledger file).

---

## 5. Improvement Proposals

### High Priority

| Improvement | Approach |
|-------------|----------|
| **Extend `spec-gate.py` to also check for `create-requirements`** | Currently `spec-gate.py` (UserPromptSubmit) checks for an exec-plan but not a User Story. Add a check for `docs/01_requirements/user_stories/` so that implementing without a US also triggers a warning |
| **Remind to run `pre-pr` before PR creation** | Add a `PostToolUse` hook that detects MCP calls like `mcp__github__create_pull_request` and warns if `pre-pr` has not been executed |

### Medium Priority

| Improvement | Approach |
|-------------|----------|
| **Change hook warnings to blocking** | Return `exit 1` from `post-tool-notify.py` to block Write/Edit and force user confirmation (use `exit 2` for a softer block if full blocking is too aggressive) |
| **Merge-condition check in CI — the rest** | CI already fails a PR that changed implementation after its complete commit or carries an unchecked AC in a completed plan (`check_completion_boundary.py`). Failing a PR whose plan is still in `exec-plans/active/` with every AC done (no complete commit yet) is reported (ℹ️) but not blocked: on the confirm-in-review path that is the normal state during review |
| **Weekly `/gc` on a schedule** | Run `/gc` (an AI skill) from a scheduled job — a separate change, since it needs an agent runtime in CI |
