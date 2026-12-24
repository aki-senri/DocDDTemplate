---
name: pre-pr
description: |
  Comprehensive pre-PR check skill run before creating a pull request.
  Runs invariant checks, document freshness checks, review checklist, tests, exec-plan progress update,
  and — when run-exec-plan calls it after its review — reports instead of fixing,
  and the completion-boundary check (is the plan completed; did implementation change after the
  complete commit) all at once.
disable-model-invocation: true
---

# Skill: Pre-PR Comprehensive Check

> **When to run**: After implementation is complete, immediately before creating a PR
>
> **Purpose**: Detect all quality standard violations, documentation inconsistencies, and missing progress records
> before reaching CI, minimizing PR review time.
>
> **Prerequisites**:
> - Implementation must be complete
> - `docs/04_implementation/invariants.md` must exist
> - `docs/05_quality/review_checklist.md` must exist

---

## What this skill does

Runs the following steps in order. If all pass, PR creation is allowed.

```
① check-invariants      → Verify code invariants
② check-doc-freshness   → Verify documentation freshness
③ check-doc-invariants  → Verify document structural invariants
④ review_checklist      → Code review checklist
⑤ run-tests             → Run tests and verify against spec, incl. [E2E] AC coverage
                          and red-first evidence (⚠️ only)
⑤b process walkthrough  → For a plan that changed a process: evidence check (⚠️ only)
⑤c AC sources           → ## Sources present + spec re-anchor recorded per AC (⚠️ only)
⑤d docode-review evidence → For a plan whose ACs run-exec-plan finished: verdict recorded? (⚠️ only)
⑥ exec-plan update      → Record progress in log
⑦ completion boundary   → Plan completed? (❌ only for implementation changed after the complete
                          commit, or an unchecked AC inside the completed plan)
⑧ confirmation sheet    → Every AC done: write the sheet the human confirms with (never blocks)
                          and report 違和感 points whose 扱い is 未定 (⚠️ only)
```

> **Which plan.** "The plan" in ⑤–⑦ is the one this branch implements. Before the complete commit
> it is in `exec-plans/active/`; when this skill is run again after the complete commit, it is the
> one this branch moved into `exec-plans/completed/`. Look in both places as
> [`../complete-exec-plan/completion-boundary.md`](../complete-exec-plan/completion-boundary.md)
> 「Finding the plan of this branch」 describes. On both paths that file allows, this skill normally
> runs **before** the complete commit.
>
> **When it is re-run after the complete commit,** every step reports what it finds instead of
> fixing it — ①/② that would rewrite code or documents, ④ "requires fix", a failing test at ⑤: a fix
> is an implementation change after the boundary, so it would turn ⑦ into ❌ by this skill's own
> hand. If a fix is wanted, it goes through a reopen.

> **When `run-exec-plan` runs this skill (its Step 4b),** it does so after its mandatory
> `docode-review` (Step 4a), and the diff that review judged must be the diff handed off. So on that
> call **every step that would rewrite code or documents reports instead of fixing** — ① and ② (the
> driver ran both over the whole branch just before the review), and a ④ item that "requires fix".
> A finding that would have needed a fix is reported as ❌ for the step, and the driver opens no PR;
> after the human has it fixed, a new run reviews again. ⑥ still updates the plan's progress log.
> ⑤d finds the Step 4a verdict already recorded. ⑧ still writes the confirmation sheet: it goes to
> `.claude/views/`, outside the code and the documents, and changes nothing the review saw.

> **Changes made with no exec-plan.** ⑤ (red-first evidence), ⑤b, ⑤c, ⑤d, ⑥ and ⑦ all read or write a
> plan file. A change made under the `exec-plans/.spec-override` exception has none — its evidence
> lives in the branch's commit messages instead. Note that CLAUDE.md has the override file **deleted
> once implementation completes**, which is before this skill runs: do not expect to find it. Check
> `git log main..HEAD` for the evidence before reporting ⚠️ for any of ⑤–⑤d. Evidence recorded
> outside a plan file is a `➖`, not a missing record, and ⑥ has nothing to update. With no plan and
> no such record anywhere, the ⚠️ stands. ⑦ is `➖` when the change is plan-less by the rule below —
> there is no plan to complete.
>
> This does **not** relax ⑤'s blocking parts for what the change itself is answerable for: failing
> tests block a plan-less change exactly as they block any other. The ACs of the plans in `active/`
> are not its work, so their coverage is not held against it — **provided the change is plan-less**:
> it changed nothing outside `exec-plans/` and `docs/`, or a commit message carries the
> `Spec-Override:` trailer. A branch that changed code, touched no plan and carries no trailer is not
> taken as plan-less: ask the human which plan it implements; until they answer, ⑤ holds on every
> active plan's coverage and ⑦ reports ⚠️ "プランが特定できない". An answer of "none — it was an
> override" is recorded as the trailer (an empty commit), after which the change is plan-less
> (`../complete-exec-plan/completion-boundary.md`「A change with no plan」).

---

## Steps

### ① Invariant check (check-invariants)

Load `docs/04_implementation/invariants.md` and verify the following for each INV.

1. List changed files (`git diff --name-only HEAD` or from the known changes)
2. Review each INV and extract conditions applicable to the changed files
3. Report any violations and provide fix instructions
4. If no violations: display "✅ invariants: all passed"

**The check criteria follow `docs/04_implementation/invariants.md`.**
Typical violation pattern examples (adapt according to the project's invariants.md contents):

| Common INV types | Example check points |
|-----------------|---------------------|
| Layer dependency direction | Does an upper layer directly depend on a lower layer's implementation? |
| File size limit | Does the line count exceed the limit defined in the INV? |
| Naming conventions | Does the file follow the naming pattern defined in the INV? |
| Forbidden patterns | Are language/framework-specific forbidden APIs or antipatterns used? |
| Validation location | Is input validation performed in the layer specified by the INV? |

---

### ② Document freshness check (check-doc-freshness)

Verify that documents corresponding to changed code files are up to date.

1. List the paths of changed files
2. Check the `tracks:` field in the frontmatter of `docs/**/*.md`
3. Identify documents whose `tracks:` pattern matches the changed files
4. Open each matching document and check for discrepancies with the code changes
5. If discrepancies exist, identify the update locations and fix them
6. If no discrepancies: display "✅ doc-freshness: all passed"

**Typical cases requiring a check:**

| Code change | Documents to check |
|------------|-------------------|
| Model / Entity added or changed | `docs/03_design/data_model.md` |
| API endpoint added or changed | `docs/03_design/api_spec.md` |
| Directory structure changed | `docs/04_implementation/directory_structure.md` |
| New pattern or convention introduced | `docs/04_implementation/patterns.md` |
| External library added | `docs/04_implementation/dependencies.md` |

---

### ③ Document invariant check (check-doc-invariants)

Run the `check-doc-invariants` skill **in PR mode**: at its Step 8, pass
`--base <the branch this PR will merge into>` — fetch first and pass the remote-tracking branch
(`origin/main` unless the PR targets another; the local `main` is often behind, which makes other
plans' rows look like this PR's). This and the CI workflow (`.github/workflows/docdd-checks.yml`,
which runs the same script in the same mode on every PR) are the only sites that pass it.

1. Collect all `docs/**/*.md` and `exec-plans/**/*.md`
2. Check every built-in invariant the skill defines. The list — and each invariant's range —
   lives in `check-doc-invariants`, not here, so a new invariant needs no edit at this site. The
   script-backed ones are run by that skill, not by this one, and some reach beyond `docs/**`
   (the convention documents themselves, and active plans' `## Sources` tables)
3. Blocking vs. reporting follows the skill's own levels — a ❌ blocks the PR, a ⚠️ is reported.
   The one exception is DOC-INV-012's other-plans group, below: an ❌ that does not block.
   A DOC-INV-012 finding (an active plan's `## Sources` row that cannot be opened) is **presented to
   the user, not repaired here** — do not repoint the row to a guessed file and do not replace it
   with `n/a`; that is a decision about what the AC condenses
   (`create-exec-plan/ac-sources.md`「When a source cannot be opened」). Present it as a decision
   request, and once the user names the target, draft the row edit for their approval
   (`run-exec-plan/decision-requests.md`) — the agent writes the row, the user chooses it.
   In PR mode the DOC-INV-012 ❌s come in two groups (`check-doc-invariants`「Which ❌ blocks which
   run」): the rows this PR is answerable for — in a plan it changed or added, or naming a file it
   deleted or renamed — block as before; the rows listed under **"In other plans — not blocking this
   PR"** do not. Present the second group as a note for each plan's **owner** (name the plan file and
   row, and say the owner repoints it), not as something to fix in this PR — and do not repair those
   rows here either. Nothing is lost by not blocking: they still block their own plan's PR while that
   plan is in `active/` (once its branch completes it, `complete-exec-plan` has already checked the
   rows, and ⑦ reports a Sources file a later merge of `main` moved), and
   `gc` ③ reports them as ❌ until they are repointed. If the script reports that it could not
   determine this PR's plans, every DOC-INV-012 ❌ blocks; fix the cause it names (a missing base
   branch, say) rather than dropping `--base`. The same holds for
   DOC-INV-006's scenario findings — the symmetric check (要決定 / 要確認) and the upward-trace lines
   (`由来ジャーニー` / `満たす業務要求`), even an ❌ among them: present them, and do not drop a
   scenario step, promote it into the US, or fill in a line to make the check pass. Each is an edit to
   an approved document, routed by a human (`create-spec/e2e-interaction.md`「Where this is applied」)
4. If no violations: display "✅ doc-invariants: all passed"

---

### ④ Review checklist

Load `docs/05_quality/review_checklist.md` and verify each item.

- ✅ Passed
- ❌ Not addressed (requires fix)
- N/A Not applicable

---

### ⑤ Test execution & spec verification (run-tests)

Run the `run-tests` skill.

1. All tests must pass
2. Every AC-ID of **this branch's plan** must have a corresponding test (coverage check) — `run-tests`
   narrows to it when called from here; a plan the branch has **not started** (⑦'s ➖ row — no box
   ticked and nothing changed outside `exec-plans/` and `docs/`) is reported, not held, for its
   functional and `[E2E]` ACs alike
3. **Every `[E2E]` AC must have a test that exists and passed** (E2E coverage check)
4. If there are changes to test files, confirm the changes are grounded in a spec (AC-ID)

**Why E2E coverage is checked separately.** Steps 1–2 can both be ✅ while the feature does not
work when used end to end: each functional AC is green in isolation, and nothing verifies that
they add up. The `[E2E]` ACs (see `create-exec-plan`) are the criteria that cover the through-flow,
so they are checked as their own gate rather than folded into the per-AC count.

```
E2E acceptance criteria:
  ✅ AC-005 [E2E] → LoginJourneyE2ETest: SignIn_To_Dashboard_EndToEnd  (passed)
  ❌ AC-006 [E2E] → No test created
```

Two situations, two outcomes (same split as `run-tests`):

| Situation | Outcome |
|-----------|---------|
| The plan **has** a `[E2E]` AC, but its test is missing / did not run / failed | ❌ **blocks PR creation** — same weight as a failing test |
| The plan **has** a `[E2E]` AC, but the branch has **not started** the plan (⑦'s ➖ row) | ➖ **report as not started, does not block** — nothing of the through-flow is built yet |
| The plan has **no** `[E2E]` AC at all | ⚠️ **report only, does not block** |

The second case has legitimate causes (the plan predates the E2E requirement, or it is
documentation-only — see `create-exec-plan`), so it is a warning. Report it and direct the user to
`create-exec-plan`. Do not write the criterion here — defining what to build is an outer gate.

**Red-first evidence check (⚠️ report only):**

For each AC in the plan, look in the plan's `## Decision Log` for an `AC-NNN red-first:` entry
positioned **before** that AC's `AC-NNN done.` entry — the record that the test was written from the
AC and observed failing before the implementation existed (see
[`../run-tests/red-first.md`](../run-tests/red-first.md)).

```
Red-first evidence:
  ✅ AC-001 → red 観測あり (done より前)
  ⚠️ AC-002 → 記録なし（テストが実装の写しでないことを後から確認できない）
  ➖ AC-003 → n/a（既存テストで保証される preservation AC）
```

This is a **warning, not a blocker**. The evidence lives in hand-written Decision Log text, so a
missing entry cannot be distinguished mechanically from a missed note; blocking on it would push
people to write the entry after the fact, which is exactly the evidence being destroyed. What blocks
PR creation stays what it was: failing tests, uncovered ACs, uncovered `[E2E]` ACs.

Report missing entries and, when the tests for those ACs were written after their implementation,
say so plainly rather than back-dating a `red-first` line. `/docode-review` is the check that can
still judge those tests on their content.

**Test file change verification:**

If test file changes are detected via `git diff --name-only main...HEAD`, verify the following:

```
⚠️ Test file changes detected:
  AuthServiceTest.cs has been modified.
  Please record the reason for the change in the decision log:
    [ ] Test fix due to spec change (AC-XXX update)
    [ ] Test addition for new acceptance criteria
    [ ] Refactoring (no behavioral change to tests)
    ❌ Test fix to match implementation behavior (this is NOT allowed)
```

- If tests fail: resolve through the `run-tests` spec alignment gate before re-running
- If AC-IDs are uncovered: add tests before re-running
- If a `[E2E]` AC is uncovered or its test did not pass: the through-flow is not verified — add or
  fix the E2E test before re-running. Do not proceed to PR on functional ACs alone
  (a plan with no `[E2E]` AC at all is a ⚠️ and does not block — see the table above)

---

### ⑤b Process walkthrough evidence (⚠️ report only)

If the plan changed a **process** — a loop, a resumable run, a stop condition, a gate, an exemption,
or a rule other rules consume (scope table in
[`../create-exec-plan/process-walkthrough.md`](../create-exec-plan/process-walkthrough.md)) — check
the plan's `## Decision Log` for a walkthrough record naming its laps.

```
Process walkthrough:
  ✅ AC-008 → 7周（happy / 2周目 / 再開 / 免除 / ゲート境界 / 成功時 / 依存の逆流）、検出 2 件 → 修正済み
  ✅ AC-004 → 依存の逆流のみ（状態遷移を伴わない変更のため 1〜6周は適用外と明記）、列挙あり、昇格なし、検出 1 件 → 修正済み
  ⚠️ 依存の逆流のみの記録に昇格の結果がない（遷移が変わった参照元が無かったのか、見ていないのかを判別できない）
  ⚠️ 記録なし（プロセスを変更しているが、記述の突き合わせしか行われていない可能性）
  ⚠️ 依存の逆流の記録に参照元の列挙がない（何も見つからなかったのか、どこも見なかったのかを判別できない）
  ➖ n/a（状態遷移を伴わず、変更した箇所を指す記述も他に無い）
```

A lap-7-only record is **not** an under-specified one: the scope table in the single source gives a
change with no state transition of its own (a rename, a single source's rule, a record format) lap 7
alone, and the record format for it requires saying which laps do not apply and why, and what the
escalation found. Read for those sentences rather than for a lap count.

**When the change has no plan at all**, see the note under the ①–⑥ overview above — it governs ⑤,
⑤b, ⑤c, ⑤d and ⑥ alike, and is stated once there rather than repeated per check.

The lap-7 line is the one worth reading closely. `process-walkthrough.md` requires that lap to record
**both halves of its enumeration** — the call-site table it started from and the grep it widened
with — plus the referrers they returned, precisely because "依存の逆流: PASS" alone is not
falsifiable. Report the enumeration's absence separately from the record's absence.

**Warning, not a blocker**, for the same reason as the red-first evidence check: the record is
hand-written, so a missing line cannot be told apart mechanically from an unrecorded-but-done check.
Report it; do not reconstruct the walkthrough here — after the fact, "it looked consistent" is
exactly the judgement this check exists to replace.

### ⑤c AC sources and spec re-anchor (⚠️ report only)

Two things, both read from the plan file (see
[`../create-exec-plan/ac-sources.md`](../create-exec-plan/ac-sources.md)):

1. **`## Sources` present** — a table with a row for every AC, each naming a section or an explicit
   `n/a（理由）`. A plan authored before this convention has no table at all; report that too.
2. **Spec re-anchor recorded per AC** — each `AC-NNN done.` entry in the `## Decision Log` should
   carry a `spec 再アンカー:` line naming the section the finished result was checked against, or
   `n/a（理由）`.

```
AC sources / spec re-anchor:
  ✅ ## Sources: 5/5 AC に行あり
  ✅ AC-001 → spec 再アンカー記録あり（app_spec.md §「タグの付与」）
  ⚠️ AC-002 → 再アンカー記録なし（緑判定が spec に照らされたか後から確認できない）
  ➖ AC-003 → n/a（起点なし）
```

**Warning, not a blocker**, same reasoning as ⑤ and ⑤b: both artifacts are hand-written prose, so a
missing line cannot be distinguished mechanically from an unrecorded-but-performed check, and
blocking would teach people to add the line afterwards — destroying the evidence. What blocks PR
creation stays what it was: failing tests, uncovered ACs, uncovered `[E2E]` ACs.

**Whether the rows resolve is not checked here.** That is DOC-INV-012, run at ③ by
`check-doc-invariants`: a file a row names that does not exist is a ❌ there and already blocks.
This step stays about what only a reader can judge — whether the table and the re-anchor records
exist — so the two checks do not overlap.

**Do not fill in a missing table here.** Reconstructing sources after the implementation exists
means inferring them from the code, which is the one reading `ac-sources.md` forbids. Report the
absence; if the plan is still active, the rows are written at the plan from the US and spec — the
`create-exec-plan` path — never from the diff in front of you.

### ⑤d docode-review evidence when run-exec-plan finished the ACs (⚠️ report only)

`run-exec-plan` Step 4a makes `docode-review` **mandatory** once every AC in a plan reaches `- [x]`
(on a ❌ verdict it halts with stop condition (f), or — when the reviewer classified every finding as
an implementation error or a missing test — repairs them under a fresh review, at most twice; see
[`../run-exec-plan/SKILL.md`](../run-exec-plan/SKILL.md)). On the manual `start-feature` path,
`docode-review` stays optional, as before.

Check whether the plan's `## Decision Log` carries an `AC readiness: ... (Step 0b)` entry. Use
**only** this phrase as the marker — not `red-first:` / `spec 再アンカー:` entries, which are part of
the general Decision Log convention and can appear in a manually-authored plan too (a human following
the same write-up style writes the same phrases without ever running `run-exec-plan`). The
`(Step 0b)` phrase is the one that is actually unique to that skill's own gate, since only its Step
0b produces it. If such a marker is present, look for the **most recent**
`docode-review (Step 4a): verdict ...` entry — recency matters here, since a plan can legitimately
carry more than one (a reconcile plan reopening ACs runs Step 4a again on its own later completion,
per `run-exec-plan`'s resume rule).

```
docode-review evidence:
  ➖ n/a（手動実装 — run-exec-plan の痕跡なし。docode-review は引き続き任意）
  ✅ run-exec-plan 完了 → 直近の docode-review verdict ✅ Approved 記録あり
  ⚠️ run-exec-plan 完了の痕跡があるが docode-review の記録なし（Step 4a が実行されたか後から確認できない）
  ⚠️ 直近の docode-review verdict が ❌ Changes requested のまま（run-exec-plan は本来ここで HALT する
     はずであり、それでも PR に進むのは記録の上では未解決の指摘を残したままの手動判断）
```

**Warning, not a blocker**, for the same reason as ⑤/⑤b/⑤c: the marker and the verdict are both
hand-written Decision Log prose, so an absent line cannot be told apart mechanically from an
unrecorded-but-performed step. The real enforcement is upstream, inside `run-exec-plan` itself
(Step 4a blocks its own handoff on ❌) — this check is a backstop, not the gate. **Do not run
`docode-review` here to fill the gap**; report the absence and let the human decide whether to go
back and run it.

### ⑥ exec-plan progress update

Update the `exec-plans/active/*.md` corresponding to the implemented work.

1. Check off completed tasks (`- [x]`)
2. Append today's date and a description of what was done to the progress log
3. If all acceptance criteria are met, say what comes next — the merge waits for it: the human
   confirms every AC with the confirmation sheet ⑧ writes (by checking the commits, or in PR
   review), then `complete-exec-plan` makes the complete commit **on this branch, before the merge**
   ([`../complete-exec-plan/completion-boundary.md`](../complete-exec-plan/completion-boundary.md)
   「Order relative to the PR」)

If the plan is already in `exec-plans/completed/` (this skill re-run after the complete commit),
there is nothing to update: ⑥ is `➖`. Do not edit a completed plan here — progress after the
boundary belongs to a reopened plan.

### ⑦ Completion boundary

Where the branch stands relative to the human confirmation
([`../complete-exec-plan/completion-boundary.md`](../complete-exec-plan/completion-boundary.md)).

**Run the script; do not re-derive the judgement.** The rows below are decided by
`.claude/scripts/check_completion_boundary.py`, the same script the CI workflow runs on every PR, so
the judgement is written once:

```bash
git fetch --no-tags origin && python .claude/scripts/check_completion_boundary.py --base origin/main
```

(use the branch the PR merges into in place of `main`). Its report is ⑦'s result; its exit code is
1 exactly when a ❌ row below holds, or when it cannot read the branch's state — then it says why,
and every row blocks until the cause is fixed. The table describes what it reports:

| State of the plan | Outcome |
|-------------------|---------|
| The branch has **not started** the plan — it only adds it, or re-opens ACs in it with the spec fix that re-opens them: no AC goes to `- [x]` **and** nothing changed outside `exec-plans/` and `docs/` (「A plan this branch has not started」 — both checks, working tree included) | ➖ nothing to confirm yet — not an intermediate state. A branch that changed code but ticked no box is not this row, and neither is a documentation-only plan whose branch changed `docs/` with no box ticked: both are the ⚠️ row below |
| No plan found, the branch changed something outside `exec-plans/` and `docs/`, and no commit message carries a `Spec-Override:` trailer | ⚠️ **does not block by itself** — "プランが特定できない". Ask the human which plan the change implements; until then ⑤ covers every active plan (「A change with no plan」) |
| In `active/`, every AC `- [x]` | ℹ️ **not completed yet — does not block.** PR creation is fine (the second path completes after review); the merge waits for the human confirmation (for a documentation-only plan, their delegation of the AC check also counts — `completion-boundary.md`「Delegating the check of the ACs」) and the complete commit on this branch |
| In `active/`, some ACs still `- [ ]` | ⚠️ **intermediate state — does not block PR creation**, but the branch is not merged like this. Finish the plan, or the human splits it (「When part of a plan has to merge before the rest」) |
| Moved to `completed/` in the working tree but **not committed** | ℹ️ **does not block.** A `complete-exec-plan` run stopped before its commit; resume it (its Step 1) — there is no boundary to check against yet |
| Moved to `completed/` on this branch, no implementation change after the boundary | ✅ |
| Moved to `completed/` on this branch, **and the branch changed implementation after the boundary, or the complete commit itself carries an implementation change** (「After the boundary」 — committed or uncommitted, merges of `main` not counted) | ❌ **blocks.** The human confirmation does not cover the branch as it stands. The human reopens the plan (「Reopening before the merge」) and confirms again |
| Moved to `completed/` on this branch, **and the completed plan has an unchecked AC** (a re-opened AC that a merge of `main` carried into it) | ❌ **blocks.** Nobody would implement it once merged. The human reopens the plan |
| Moved to `completed/` on this branch, and a merge of `main` after the boundary changed, moved or renamed a file the plan's `## Sources` names (checked with `--no-renames`, so a rename shows its old path) | ⚠️ **does not block.** Whether the named section changed is a reading: the human decides whether the confirmation still holds or the plan is reopened |

```
Completion boundary:
  ℹ️ 2026-10-login.md → 全 AC 完了・未 complete（マージ前に人の確認 → /complete-exec-plan）
  ⚠️ 2026-10-login.md → AC-004 が未完了（途中状態ではマージしない）
  ✅ 2026-10-login.md → complete 9876fed（確認: <確認者>, PR #12 のレビュー）以降の実装変更なし
  ❌ 2026-10-login.md → complete 9876fed の後に src/auth.ts を変更（再オープンして確認をやり直す）
```

Only the two ❌ rows block, and they are the mechanical ones: the boundary, the changes after it and
an unchecked box are read from git and the plan file, not judged from prose. The ℹ️ rows and the
first ⚠️ row do not block because running this skill before the complete commit is the normal order,
and the plan's state then is exactly what they describe; the second ⚠️ needs a reading of the section.

**Do not reopen the plan or write a confirmation record — or a delegation record — here.** Report; reopening withdraws the
human's confirmation and is theirs to decide, and the record is theirs to give.

---

### ⑧ Confirmation sheet (never blocks)

When every AC of the plan is `- [x]` and the plan is still in `exec-plans/active/`, write the
confirmation sheet the human will confirm with, following
[`../complete-exec-plan/confirmation-sheet.md`](../complete-exec-plan/confirmation-sheet.md): the
approved text, each AC's test in product words, red before green, the re-anchor, and for each
`[E2E]` AC a demonstration from a real run at this commit. Name its path in the report, and put its
"確認してほしいこと" block in the conversation.

| State | ⑧ |
|-------|---|
| Every AC `- [x]`, plan in `active/` | Write (or regenerate) the sheet |
| ACs still `- [ ]` | ➖ — there is nothing to confirm yet |
| Plan already in `completed/` (re-run after the complete commit) | ➖ — the confirmation is already recorded |
| No plan (a plan-less change) | ➖ |

The sheet is material for the human, not a check: it never blocks, and it is never a confirmation
(`../complete-exec-plan/completion-boundary.md`「Who writes it」). An AC whose evidence is missing
from the record is shown as `記録なし` in the sheet, not filled in.

**The second question, and the 違和感 count.** The sheet's 「確認してほしいこと」 block ends with the
second question — whether anything differs from what the human had in mind
(`confirmation-sheet.md`「The second question」). When the human answers it in reply to this skill's
report, transcribe the answer into the plan's `## Decision Log` as
[`../complete-exec-plan/completion-boundary.md`](../complete-exec-plan/completion-boundary.md)
「The discrepancy record」 defines — the bullet is written when the point is stated, with the 種別
you propose marked as a proposal and the 扱い they give (`未定` when they give none); what they decide
later is appended. Never infer one, and never infer `なし`. The confirmation itself is still not
written here (⑦): `complete-exec-plan` transcribes it. On the `run-exec-plan` Step 4b call nobody is
there to answer: nothing is written.

A repeated "nothing differs" for a state that already has an answer is not written again (that
section's bullet table). And when the human gives a point the 扱い `現バージョン修正` here, say what
that section prescribes wherever it is recorded: what they confirmed so far was the state before
the fix, and after it they confirm again and say so.

⑧ also **marks a fix as made**, and does so **before it generates the sheet** — the sheet's order
depends on it: for a point whose fix stands on an AC that is `- [x]` again and that has no fix mark
yet, append the mark as that section's 「Fixing a point in this version」 step 4 says — a fact read
off the plan, written on the `run-exec-plan` Step 4b call too (bookkeeping in `exec-plans/`, like ⑥).

These are the only things ⑧ appends to a plan, and it does so for a plan already in `completed/`
too: records of what the human said and of what the plan shows, not progress (⑥ still does not edit
a completed plan). How such an append is committed is in that section (「When it is written」).

Whatever the row above — ACs left after a reopen, a plan already in `completed/` — read the plan's
違和感 bullets with the first command of that section's 「Which bullets are read」 and report the points
whose 扱い is `未定`:

```
Discrepancies:
  ⚠️ 2026-10-login.md → 扱いが未定の違和感 2 件（違和感 1, 違和感 3）— 人が扱いを決める（ブロックしない）
```

**⚠️, never ❌.** A 違和感 is a measurement the human gave, and deciding its 扱い is theirs; blocking on
it would teach people not to say it. A plan with no 違和感 bullets, and a plan-less change, are `➖`.

---

## Result report format

```
=== pre-pr check results ===

① invariants       : ✅ all passed  / ❌ {count} violation(s)
② doc-freshness    : ✅ all passed  / ⚠️ {count} update(s) needed
③ doc-invariants   : ✅ all passed  / ❌ {count} violation(s) / ⚠️ {count} warning(s)
  └ other plans    : ➖ none  / ❌ {count} row(s) in other plans — tell their owners (does not block)
④ review_checklist : ✅ all passed  / ❌ {count} item(s) not addressed
⑤ run-tests        : ✅ all passed, AC coverage complete  / ❌ {count} failure(s) or uncovered ACs
  └ E2E coverage   : ✅ {n}/{n} [E2E] AC covered and green  / ❌ {count} uncovered or failing (blocks)
                     / ⚠️ プランに [E2E] AC がありません (does not block)
  └ Red-first      : ✅ {n}/{n} AC に赤の観測記録あり  / ⚠️ AC-NNN 記録なし (does not block)
                     / ➖ n/a (documentation-only)
⑤b walkthrough     : ✅ {n} 周の記録あり（依存の逆流に参照元の列挙あり）
                     / ✅ 依存の逆流のみの記録あり（改称のため 1〜6周 適用外と明記）
                     / ⚠️ プロセス変更だが記録なし / ⚠️ 依存の逆流に列挙なし (does not block)
                     / ➖ n/a (状態遷移を伴わず、変更箇所を指す記述も他に無い)
                     / ➖ n/a (プラン無しの変更 — 記録は commit message)
⑤c AC sources      : ✅ {n}/{n} AC に起点行あり  / ⚠️ ## Sources なし (does not block)
  └ 再アンカー     : ✅ {n}/{n} AC に記録あり  / ⚠️ AC-NNN 記録なし (does not block)
                     / ➖ n/a (起点なし)
⑤d docode-review   : ✅ verdict 記録あり  / ⚠️ run-exec-plan 完了の痕跡ありだが記録なし (does not block)
                     / ⚠️ 直近の verdict が ❌ のまま (does not block) / ➖ n/a (手動実装)
⑥ exec-plan        : ✅ Progress updated  / ➖ plan already completed on this branch
⑦ completion       : ✅ complete {sha} 以降の実装変更なし  / ℹ️ 未 complete — マージ前に人の確認 → /complete-exec-plan
                     / ⚠️ AC-NNN 未完了（途中状態ではマージしない） (does not block)
                     / ❌ complete {sha} の後に実装変更あり — 再オープン (blocks)
                     / ❌ completed のプランに未チェックの AC-NNN — 再オープン (blocks)
                     / ⚠️ main の取り込みで ## Sources のファイルが変更 — 再オープンの要否を人が判断 (does not block)
                     / ⚠️ プランが特定できない — どのプランの実装かを人に確認 (does not block)
                     / ➖ 確認対象なし（プランの追加・AC の再オープンのみ）
                     / ➖ n/a (プラン無しの変更)
⑧ confirmation     : 📄 .claude/views/YYYY-MM-{name}.confirm.md（{commit} 時点）
                     / ➖ 確認対象なし（AC が残る・complete 済み・プラン無し）
  └ 違和感         : ⚠️ 扱いが未定 {n} 件（違和感 N, …） (does not block)
                     / ✅ 未定なし（記録 {n} 件{、修正済みと記録 {k} 件}）  / ➖ 記録なし

---
{If there are issues, list specific fix instructions here}
---

PR creation status: ✅ No issues / ❌ Fix the above and re-run
```

---

## Completion criteria

- [ ] All checks ① through ⑧ (including ⑤b, ⑤c and ⑤d) are complete
- [ ] All issues have been fixed, or documented as "N/A" with explanation — except a DOC-INV-012
      row, which the user repoints (③); it is neither repaired by the agent nor marked N/A
- [ ] ③ was run with `--base`, and any DOC-INV-012 row listed under another plan was presented as
      a note for that plan's owner (it does not block this PR)
- [ ] If tests failed, they were resolved through the spec alignment gate
- [ ] Every `[E2E]` AC in the plan has a test that exists and passed (or the plan's lack of an
      `[E2E]` AC was reported and referred back to `create-exec-plan`)
- [ ] Red-first evidence was checked per AC and any missing entry was reported (⚠️ — it does not
      block PR creation, and a missing entry is never filled in after the fact)
- [ ] For a plan that changed a process: the walkthrough record was checked and any absence
      reported (⚠️ — does not block, and is not reconstructed here)
- [ ] The plan's `## Sources` table and the per-AC `spec 再アンカー:` records were checked and any
      absence reported (⚠️ — does not block, and neither is filled in here)
- [ ] For a plan showing signs of `run-exec-plan` completion: the `docode-review` verdict record was
      checked and any absence reported (⚠️ — does not block, and `docode-review` is not run here to
      fill the gap)
- [ ] If test files were changed, the reason is recorded in the decision log
- [ ] The progress log in exec-plan has been updated (or ⑥ is `➖` because the plan is already completed)
- [ ] The completion boundary was checked (⑦): an implementation change after the complete commit is
      ❌; a plan not yet completed, or one with ACs left, was reported and the merge condition stated
- [ ] When every AC was done and the plan was in `active/`: the confirmation sheet was written (⑧),
      from the records only, and its path given
- [ ] The plan's 違和感 bullets were read and the points whose 扱い is `未定` reported (⑧ — ⚠️, does
      not block); a 違和感 the human stated in reply was transcribed, and none was inferred
- [ ] Output shows "PR creation status: ✅ No issues"
