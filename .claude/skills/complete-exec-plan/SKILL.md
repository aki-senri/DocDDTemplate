---
name: complete-exec-plan
description: |
  Skill to transition an execution plan to completed status.
  When a human has confirmed every acceptance criterion of the plan and that confirmation is
  recorded, moves the plan from exec-plans/active/ to completed/, updates CONTEXT.md, and makes
  the complete commit on the implementation branch — the boundary between the agent's work and
  the human's confirmation. Runs before the merge, in the same PR as the implementation.
  Also reopens a plan completed on the branch when a finding arrives before the merge.
disable-model-invocation: true
---

# Skill: Complete Execution Plan

> **When to run**: When a human has confirmed every acceptance criterion of the plan — by checking
> the commits before opening a PR, or in PR review — **before the merge, on the implementation
> branch**
>
> **Purpose**: Record where the agent's work ends and the human's confirmation begins, as a commit
> in the branch, and keep the "Current Phase & Priority Tasks" in CONTEXT.md up to date.
>
> **Prerequisites**:
> - The target execution plan must exist in `exec-plans/active/`
> - Every acceptance criterion is `- [x]`
> - **A human has confirmed every AC, and the record of it is in the plan or its evidence is in
>   hand** — see [`completion-boundary.md`](completion-boundary.md)「The human confirmation record」.
>   For a documentation-only plan the human may instead delegate the AC-by-AC check to the agent
>   (「Delegating the check of the ACs」); they are never asked to.
>   A merged PR is not required, and not the condition.

The meaning of `completed`, the record format, the complete commit, the merge condition and the
reopen rule live in [`completion-boundary.md`](completion-boundary.md) (single source). This skill
is the procedure.

---

## What this skill does

1. Confirm the target execution plan
2. Confirm the human confirmation record (stop and ask when there is none), and ask whether anything
   differs from what the human had in mind (recorded; holds nothing)
3. Re-run the blocking checks
4. Update and move the plan file
5. Update `docs/07_ai_context/CONTEXT.md`
6. Make the complete commit
7. Guide the user to the next step

Reopening a plan this branch already completed is a separate procedure — see **Reopening before the
merge** at the end.

---

## Steps

### Step 1: Confirm the target plan

Find the plan this branch implements with the commands in
[`completion-boundary.md`](completion-boundary.md)「Finding the plan of this branch」 — not every
file in `exec-plans/active/`, which can hold other plans that came from `main`. When they find
nothing, fall back to listing `exec-plans/active/`.

- If there is only one candidate, confirm it with the user
- If there are multiple, prompt the user to select one
- **Resuming an interrupted run**: if `git status` shows a plan already moved into
  `exec-plans/completed/` but not committed, an earlier run stopped before its commit (Step 6), and
  the checks of Step 3 no longer describe the tree as it is now. Undo the uncommitted completion and
  start again: `git mv` the file back to `exec-plans/active/`, set `status: active` and empty
  `completed:`, remove the uncommitted completion entry from the Progress Log, and revert the
  uncommitted `CONTEXT.md` change. **Keep a `- 人の確認:` bullet — or a `- 確認の委任:` bullet with the
  agent's check — and every bullet beginning `- 違和感`,** that the moved file carries — Step 2 then
  finds what completion rests on and does not ask again, and Step 2b finds what was already answered. Select that plan

### Step 2: Confirm the human confirmation record

Look in the plan's `## Decision Log` for the record that counts — the last `- 人の確認:` bullet, or
for a documentation-only plan the delegation record (the `- 確認の委任:` bullet **with** the agent's
check after it), after the last `- 再オープン:` bullet
([`completion-boundary.md`](completion-boundary.md)「Which record counts」).

| What is in hand | Action |
|-----------------|--------|
| A record that counts, covering every AC | Proceed |
| No record, but the user said **in this session** that they confirmed every AC of the plan | Transcribe it with `根拠: 発言「<their words, verbatim>」` and proceed |
| No record, but the PR carrying the plan is approved | Read the reviews (the command below the table — it leaves the review bodies out) and apply [`completion-boundary.md`](completion-boundary.md)「An approval covers the commit it was given on」「Whose approval counts」: the reviewer is the project's (`authorAssociation` `OWNER` / `MEMBER` / `COLLABORATOR`, not a bot or an app); their latest decisive review (`APPROVED` or `CHANGES_REQUESTED` — `COMMENTED` is skipped) is `APPROVED` and not dismissed; and it was given on the commit that carries the branch's last implementation change, or later. Then transcribe it with `根拠: PR #NN approve（…）` and proceed. If any of these fails, or you are unsure, it is not a confirmation — ask |
| No record, but the user said **in this session** that the agent may check the ACs itself — or the plan carries a `- 確認の委任:` bullet with no check after it | Apply [`completion-boundary.md`](completion-boundary.md)「Delegating the check of the ACs」. When its three conditions hold — the plan is documentation-only, the independent review found nothing of Medium severity or above on this state, and the human said so — check every AC against the files at this commit, one by one, and proceed with the delegation record and the per-AC check in hand (both are written in Step 4). When one does not hold: say which, and ask for the confirmation. **Never offer this.** This skill asks for the confirmation; a delegation is what the user may answer, not what the skill suggests |
| None of the above, or evidence covering only some ACs | **Stop.** Ask the user whether they have confirmed every AC of the plan, and how — and hand them the confirmation sheet with the question: the one `pre-pr` ⑧ wrote, or a regenerated one if it is gone or implementation changed after it ([`confirmation-sheet.md`](confirmation-sheet.md)). Do not proceed on a reply that does not say every AC was confirmed |

```bash
# who reviewed, with what decision, when, on which commit — no body: an approval is read off
# these fields, and the text of a review by someone the project does not recognize stays unread
gh pr view NN --json reviews --jq '.reviews | map({author: .author.login, authorAssociation, state, submittedAt, commit: .commit.oid})'
```

**A statement is about the state it was made on.** Once the user has decided, in this conversation,
to fix something before completing (Step 2b, "Fix first"), what they said before that fix is not
evidence for the state after it: only a statement made after the fix landed is transcribed. And a
newer statement in hand is always appended as a new bullet, even when an older `- 人の確認:` bullet
is in the file — the last one counts. What this skill cannot see is a bullet left in the file from
before a fix decided in an earlier session: it reads as a record that counts
([`completion-boundary.md`](completion-boundary.md)「What no site checks」), which is why Step 2b
reports the points whose 扱い is `現バージョン修正` and that are not marked as fixed.

Never write the record from anything else — not from green tests, a `pre-pr` pass, a
`docode-review` verdict, the confirmation sheet's existence, or the user's silence. The record's
`<方法>` is what the user says they did — the sheet's commit and how they saw the `[E2E]` flow, in
their account ([`confirmation-sheet.md`](confirmation-sheet.md)「The method in the confirmation
record」). Those are checks the confirmation is added to, not
the confirmation ([`completion-boundary.md`](completion-boundary.md)「Who writes it」).

#### Step 2b: The second question — does anything differ?

The confirmation says every AC was built as written. Whether the result is what the human had in mind
is a separate question with a separate record — the 違和感 bullets of
[`completion-boundary.md`](completion-boundary.md)「The discrepancy record」. Everything about the
record — its bullets, who may be transcribed, what on a PR counts — is defined there; this step is
when it is applied. **A delegation (Step 2) does not cover this question**: only the human can answer
it, and it is asked as below whichever way Step 2 was passed.

In order — the step has at most three waits, of one message each, and never holds the completion:

1. **Read** the plan's 違和感 bullets and, when its PR is open, the PR entries that count.
2. **Transcribe** every answer in hand, and **mark as made** any fix whose AC is done again.
3. **Ask the second question** — only when the table below says so — and wait one message.
4. For each point stated: **write it at once**, ask for its 扱い, and wait one message.
5. For a 扱い `現バージョン修正` given in this run: say what it means, **ask the one question about
   the fix**, and wait one message.
6. **Report** the ⚠️ lines and go on to Step 3 — unless the answer at 5 was "Fix first".

**1 — Read.** The plan's bullets with the first command of that section's 「Which bullets are read」.
When the plan's PR is open, its review bodies and PR comments, taking only the entries that section's
「Who writes a 違和感」 admits — the author is filtered, and a posted sheet dropped by its marker line,
before any body is read:

```bash
gh pr view NN --json reviews,comments --jq '[.reviews[], .comments[]] | map(select((.authorAssociation == "OWNER" or .authorAssociation == "MEMBER" or .authorAssociation == "COLLABORATOR") and ((.body // "") | startswith("[docdd:confirmation-sheet]") | not)))'
```

What the command cannot tell is yours to drop: an entry a bot or an app wrote, and a sheet posted
before the marker existed. When it is unclear who wrote an entry, do not transcribe it; ask.

**2 — Transcribe, and mark fixes.** **An answer in hand is always transcribed** — what the user says in this session, or an admitted
entry on the PR that no bullet has yet — whatever the table below says. The one thing not written
is a repeated "nothing differs" for a state that already has an answer (step 4). Then, for each point whose
fix stands on an AC that is done again, append the fix mark as that section's 「Fixing a point in
this version」 step 4 says: a fact read off the plan, not a decision.

**3 — Ask the second question.** The table decides only whether this skill asks on its own:

| State | Does the skill ask? |
|-------|---------------------|
| Step 2 is asking for the confirmation (nothing that counts, in the file or in hand) | The sheet it hands over carries the second question ([`confirmation-sheet.md`](confirmation-sheet.md)「The second question」): it is asked with the confirmation, in the same message. When the state already has an answer, say so instead of putting the question bare — 「前に『なし』と記録済みです（<日付>）。その後に変わった点があれば教えてください」, or name the points already recorded |
| Step 2 has a confirmation or a delegation — in the file, or in hand from this session — and the question is answered for this state (「Which bullets are read」) | No |
| Step 2 has a confirmation or a delegation, and the question is not answered for this state | Ask once, before Step 3 — the question of `confirmation-sheet.md`「The second question」, naming the sheet's path when the sheet is there — and **end the turn there** |

**The row is chosen once per run, and the question is put once.** When this skill asks — the third
row, or Step 2 handing over the sheet — it waits for the user's next message. **As far as the second
question goes**, the skill then goes on whatever that message is: an answer is transcribed, and a
message that says nothing of it is not followed by the question a second time. This does not loosen
Step 2. While the confirmation itself is still missing, Step 2's rule holds — it does not proceed on
a reply that does not say every AC was confirmed — and when it asks for the confirmation again, it
does not repeat the second question.

A confirmation Step 2 accepted from what the user said is written in Step 4, not before this wait: a
"Fix first" answer (below) must be able to leave it unwritten. So if the run ends at the wait and the
answer arrives in another session, that statement is not in hand there and the confirmation is asked
again. That is the accepted cost — a repeated question, never a wrong record.

**4 — Write each point when it is stated.** Append its bullet to the plan's `## Decision Log` at once,
as that section writes a point whose 種別 is still your proposal and whose 扱い nobody has given —
unless the user gave either with the point. It does not wait for their reply or for Step 4: a run
that ends here must still leave it in the file. In the same message, say which 種別 you proposed and
ask for the 扱い, so the user answers once — and wait for their next message, as above: one message,
then go on. What they then say is appended with that section's later-decision bullets. `なし` is written only when they said so — and not a second time for a state that already has an
answer (that section's bullet table). The bullet names whoever answered — on the PR path that can be the
reviewer (from the PR) and the user (in this session), each in a bullet of their own. **No reply, or
a reply about something else, writes nothing more and the skill goes on**: this step never holds the
completion, and a second request for an answer would turn the question into a gate.

**5 — The one question about a fix, asked once.** When the user gives a point the 扱い `現バージョン修正`
**in this run**, say what that means — the sentence that section prescribes wherever this 扱い is
recorded — and ask which they want for this commit — once, in the message
that records the 扱い — and wait for their next message:

| The user's answer | What this run does |
|-------------------|--------------------|
| Fix first | **This run ends here.** The 違和感 bullets stay in the plan. A confirmation given before the fix covered the state before it (Step 6 says the same of uncommitted changes): a record transcribed in this run's Step 2 is **not** appended. **Tell the user now**, in these terms: what they confirmed so far — a statement in this conversation, or a `- 人の確認:` bullet in the file — was the state before the fix; after the fix they need to **confirm again and say so**, and nothing will detect it if they do not (`completion-boundary.md`「What no site checks」). What they then say is appended as a new bullet, and the last one counts. Where the fix enters is the human's next decision ([`completion-boundary.md`](completion-boundary.md)「Fixing a point in this version」: the AC it stands on comes first) |
| Complete now, fix before the merge | Go on; the fix then goes through **Reopening before the merge** |
| Complete and merge, fix afterwards | Go on; the fix is a reconcile plan or a new plan after the merge |
| **No answer, or an answer about something else** | **Go on** — the same as "complete now". The point stays in the plan with its 扱い, and the fix reaches the plan through a reopen or after the merge when the human asks for it |

It is not asked again: in a later run the point is only in the ⚠️ report below. The skill proceeds
as the user says and does not choose for them; with no answer it does what it would have done had the
point not been stated.

**6 — Report.** From this run or an earlier one: the points whose 扱い is `未定`, and the points whose
扱い is `現バージョン修正` and that are not marked as fixed (「Which bullets are read」):

```
⚠️ 扱いが未定の違和感: 2 件（違和感 1, 違和感 3）— 完了は止めません。決める場合は扱いを教えてください
⚠️ 「現バージョン修正」と決めて、このプランでまだ直されていない違和感: 1 件（違和感 2）— 完了は止めません。プランにある確認は、その修正より前のものかもしれません（そうなら、もう一度確認してそう言ってください）。修正がまだなら、マージ前は再オープン、マージ後は reconcile か新しいプランで扱います
```

The second line is there because nothing else at this point says a fix was decided, and nothing
detects a confirmation given before it (`completion-boundary.md`「What no site checks」).

Both lines are reports. Neither is a question, and the skill goes on to Step 3 after them.

### Step 3: Re-run the blocking checks

The human confirmed behaviour; this step makes sure the branch they confirmed is still green.
Run only the checks that **block** completion — the ⚠️ evidence checks (red-first, process
walkthrough, `## Sources`, `docode-review` record) are reported by `pre-pr` and not repeated here.

- Confirm every criterion has `- [x]`
  - If any criterion is unchecked, the plan cannot be completed: finish it, split the plan (the
    new plan goes to a change and a branch of its own), or — if
    the human no longer wants it — have them withdraw it
    ([`completion-boundary.md`](completion-boundary.md)「When part of a plan has to merge before the
    rest」「When an AC is no longer wanted」 — both the human's decision, recorded in the decision
    log). Do not complete with unchecked criteria
- Check that the plan's `## Sources` rows still resolve, while the plan is still in `active/` —
  after the move DOC-INV-012 no longer reads it: run `check-doc-invariants`' DOC-INV-012 on this plan
  alone (its Step 8, "One plan's rows only"). An ❌ holds the completion; present the row to the user, who repoints it (do not repair it here —
  `../create-exec-plan/ac-sources.md`「When a source cannot be opened」)
- Run the `run-tests` skill — for **this plan's** ACs (it narrows to the plan this branch implements
  when called from here) — and verify:
  - All tests pass
  - All AC-IDs have corresponding tests (AC coverage)
  - **Every `[E2E]` AC has a test that exists and passed** (E2E coverage) — a plan whose functional
    ACs are all `- [x]` is still not complete while the through-flow is unverified
- If any condition is not met, put the completion on hold and prompt for action

These are re-run rather than taken from `pre-pr` because they are mechanical and cheap, and because
fixes can land between `pre-pr` and the confirmation (the second path in
[`completion-boundary.md`](completion-boundary.md)「Order relative to the PR」 completes after
review).

Two situations, two outcomes (same split as `run-tests` and `pre-pr`):

| Situation | Outcome |
|-----------|---------|
| The plan **has** a `[E2E]` AC, but its test is missing / did not run / failed | ❌ **hold the completion** |
| The plan has **no** `[E2E]` AC at all | ⚠️ **report only, completion may proceed** |

The second case has legitimate causes (the plan predates the E2E requirement, or it is
documentation-only — see `create-exec-plan`). Report it, record the reason in the decision log,
and proceed. Do not write the criterion here.

### Step 4: Update and move the file

Update and move the target file in the following order.

1. If the confirmation record was transcribed in Step 2 — or the delegation record and the per-AC
   check were made there — append it to the `## Decision Log` (the 違和感 bullets of Step 2b are
   already there, and ride in the same commit)
2. Update the frontmatter:
   ```yaml
   ---
   status: completed
   created: YYYY-MM-DD
   completed: YYYY-MM-DD   ← enter today's date
   ---
   ```
3. Append a completion entry to the progress log:
   ```markdown
   ### YYYY-MM-DD
   - All acceptance criteria met and confirmed by <確認者> (<方法>). Transitioned plan to completed status.
   ```
   For a delegated plan: `All acceptance criteria met. Checked by the agent on <委ねた人>'s
   delegation (documentation-only). Transitioned plan to completed status.`
4. Move the file to `exec-plans/completed/` (create it if it doesn't exist) with `git mv`, so the
   history shows a move

### Step 5: Update CONTEXT.md

Update the "Current Phase & Priority Tasks" section of `docs/07_ai_context/CONTEXT.md`.

- Remove the completed plan from the priority tasks
- Check remaining plans in `exec-plans/active/` and reflect the next priority tasks
- If `active/` is empty, write "Priority tasks: Please create the next exec-plan"
- If a phase transition occurs (e.g., Phase 1 → Phase 2), update the current phase as well

Another branch completing a plan in parallel edits the same section; a conflict at merge is
resolved from the state of `exec-plans/active/` after both merges.

### Step 6: Make the complete commit

Commit Steps 4–5 as one commit that carries **nothing else** — no implementation, no test, no other
document ([`completion-boundary.md`](completion-boundary.md)「The complete commit」).

If the working tree has other changes — anything outside the plan file and `CONTEXT.md` — **do not
commit them before the complete commit**: anything
committed before the boundary reads as confirmed, and the human did not confirm them. Stop and ask the
user. Either they set the changes aside and the complete commit is made without them, or the changes
belong to the plan — then they are committed, Step 3 runs again, and the confirmation (Step 2) must
cover them, which for a confirmation given before they existed means asking again.

Recommended message (not checked by any gate):

```
complete: <plan file name without .md>（確認: <確認者>, <方法>）

Confirmed-by: <確認者>
Confirmed-via: <方法>
```

For a delegated plan, use the delegated form of the message in
[`completion-boundary.md`](completion-boundary.md)「The complete commit」 — a reader of `git log`
must not take a delegation for a confirmation.

**Do not push** unless the user asks. On the "confirm in PR review" path, the commit goes to the
existing PR branch; on the "confirm, then open the PR" path, the PR is created next. Either way it is
the user's step.

### Step 7: Guide to the next task

| Situation | Guidance |
|-----------|---------|
| The PR is not open yet | Push and create the PR; it can merge as it stands — it carries its own completion |
| The PR is open | Push the complete commit to the PR branch; the PR can then merge |
| Other plans exist in `exec-plans/active/` | After the merge, start the next plan with `start-feature` |
| `exec-plans/active/` is empty | After the merge, create the next plan with `create-exec-plan` |
| A phase transition occurred | Create the necessary documents for the next phase |

If a finding arrives before the merge — a review comment, a spec fix from `main` — the plan is
reopened (below), not left completed while the code changes.

---

## Reopening before the merge

When the human decides that a plan this branch already completed must change before the merge,
follow [`completion-boundary.md`](completion-boundary.md)「Reopening before the merge」: one commit
that moves the plan back to `exec-plans/active/`, sets `status: active` and empties `completed:`,
appends `- 再オープン: …` to the Decision Log (after the 違和感 bullet, when the reopen answers one), unchecks the ACs whose behaviour the fix changes, and
updates the priority tasks in `CONTEXT.md`.

The decision to reopen is the human's — it withdraws their confirmation. Do not reopen on your own
judgement, and do not fix the code while the plan stays in `completed/`: a change after the boundary
is exactly what `pre-pr` ⑦ reports as ❌.

After reopening, the plan is an ordinary active plan: implement, `pre-pr`, a new confirmation, and
this skill again for a new complete commit.

---

## Completion criteria

- [ ] A confirmation record that counts — covering every AC, with its evidence (`発言「…」`,
      `PR #NN approve（…）` or `本人記入`) — is in the plan's Decision Log, and none was written from
      anything else — or, for a
      documentation-only plan the user delegated in this session, the delegation record and the
      agent's per-AC check, written only when all three conditions held; a delegation was never
      offered by this skill
- [ ] The second question was asked — once — unless it was already answered for this state (Step 2b);
      an answer in hand was transcribed as a 違和感 bullet when it was stated, and none was inferred;
      the points whose 扱い is `未定`, and those decided to be fixed and not marked as fixed, were
      reported as ⚠️; a fix whose AC is done again was marked; and none of it held
      the completion
- [ ] Every AC is `- [x]` (or the plan was split by the human and the remaining ACs are all `- [x]`)
- [ ] The plan's `## Sources` rows resolve (DOC-INV-012 on this plan, before the move)
- [ ] Ran `run-tests` and all tests pass
- [ ] All AC-IDs have corresponding tests
- [ ] Every `[E2E]` AC has a passing test (or its absence was reported / recorded in the decision log)
- [ ] The target file's frontmatter shows `status: completed` and `completed: YYYY-MM-DD`
- [ ] The file has been moved to `exec-plans/completed/`
- [ ] The priority tasks in `docs/07_ai_context/CONTEXT.md` have been updated
- [ ] The complete commit carries only the completion, and was not pushed without the user asking
- [ ] The next action has been communicated

Final report output by the agent:

```
=== Execution plan completed ===

Completed plan : exec-plans/completed/YYYY-MM-{name}.md
人の確認       : <確認者>, <方法>（根拠: 発言 / PR approve / 本人記入） | 委任 — <委ねた人>（AI が <short sha> で全 AC を照合）
違和感         : {n} 件（⚠️ 扱いが未定 {m} 件 ／ 直すと決めて未修正 {k} 件 — does not block） | なし | 回答なし（記録なし）
Complete commit: <short sha>  complete: YYYY-MM-{name}（確認: …）
CONTEXT.md     : Priority tasks updated

Next action: {push and create the PR | push to the PR branch, then merge | …}
```
