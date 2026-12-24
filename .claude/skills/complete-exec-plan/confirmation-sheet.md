# Confirmation sheet — what was built, laid out so a human can confirm it

> **Single source.** `pre-pr` (generating the sheet), `run-exec-plan` (Step 4b / 4c),
> `complete-exec-plan` (Step 2 / 2b) and the human confirmation record and the discrepancy record in
> [`completion-boundary.md`](completion-boundary.md) all apply **this** file. Do not restate the
> sheet's layout, the demonstration rules, the second question or the method wording inline in a
> skill — reference this file.

## Why this exists

Completion waits for a human to confirm every AC of the plan
([`completion-boundary.md`](completion-boundary.md)「What `completed` means」). Nothing gave them the
material to do it. The run's report is a column of ✅ and a test count; the evidence — what the
approved documents asked for, what each test checks, the red that came before the green, the
re-anchor against the spec — is spread across the plan's Decision Log, the test files and the
sources. A confirmation made without that material is a confirmation of the ✅ column, which is the
agent's own claim.

So when every AC is done, the agent writes a **confirmation sheet**: the same frame as the expanded
view the plan was approved from (`../create-exec-plan/expanded-view.md`), with the evidence filled
in. At the freeze the view said *this is what will be built*; the sheet says *this is what was built,
and here is how you can tell*.

**The sheet is not a confirmation.** It is the material a human confirms with. Its existence, and
everything in it, are the agent's checks — the record of confirmation still comes only from the
human ([`completion-boundary.md`](completion-boundary.md)「Who writes it」).

---

## How the human confirms — the method

The unit is still **every AC of the plan**. The method differs by kind of AC:

| AC | How the human confirms it | Why |
|----|---------------------------|-----|
| `[E2E]` AC | **Sees the through-flow work**: runs it themselves (the sheet says how), or reads the demonstration record of a run at the sheet's commit | The through-flow is the one thing a list of green fragments cannot show. A human who has not seen it work has confirmed the fragments |
| Functional AC | **Reads the sheet**: the approved text, what the test checks, red before green, the re-anchor | A functional AC is a fragment the `[E2E]` flow is built from; its evidence is in documents and tests, which the sheet puts side by side |

A plan with no `[E2E]` AC — a documentation-only plan (`../create-exec-plan/SKILL.md`), or one that
predates the requirement — has no through-flow to see: every AC is confirmed by reading the sheet,
and the sheet has no demonstration and no "run it" item. For a documentation-only plan the human
may instead hand the AC-by-AC check to the agent
([`completion-boundary.md`](completion-boundary.md)「Delegating the check of the ACs」); the sheet is
written all the same, and the second question below stays theirs to answer.

**One thing of their own, off the script** — for a plan with an `[E2E]` AC. The demonstration follows
the path the builder walked, and an expectation nobody put into words shows up where the human leaves
that path. So besides the through-flow, the sheet asks the human to try **one real task of their
own** with what was built, without following the demonstration's steps, and says how to start it (the
command, the screen). It is an invitation, never a requirement: a reviewer with no environment to
run it in skips it, and the confirmation stands without it. The sheet of a plan with no `[E2E]` AC
does not carry the item: there is no through-flow whose path the human could leave.

**The second question.** Confirming every AC answers "was it built as written". The sheet also asks
what no AC can answer:

> 思っていたものと違う点はありますか。受け入れ基準を満たしていても構いません。無ければ「なし」と答えてください。

Every sheet carries it — a documentation-only plan's too — as the last item of its
「確認してほしいこと」 block, and `complete-exec-plan` asks it on its own when a confirmation — or a
delegation of the AC check — is in hand and it has not been answered for the state being confirmed (its Step 2b). The answer is recorded as a 違和感, in the format
and under the rules of [`completion-boundary.md`](completion-boundary.md)「The discrepancy record」:
transcribed, never inferred; no answer means no record; and **no answer, and no content of an answer,
holds the completion**.

The agent asks for confirmation in this form. It does not refuse a confirmation over its method: what
the human says they did is what the record says (`<方法>`, below), and the record is theirs.

---

## Rules for the sheet

The expanded view's rules apply unchanged — **V1** quote, do not summarize; **V2** follow the
through-flow; **V4** show what was left out; **V5** what the human must do comes first; **V6** no
convention terms in the body (`../create-exec-plan/expanded-view.md`「Rules for the view」). V3 (the
example) is replaced by the evidence:

| # | Rule | Why |
|---|------|-----|
| C1 | **Evidence, per AC, from the record — not from memory.** The `red-first` and `done` entries of the Decision Log, the test file and test name, and the `spec 再アンカー:` line. Write what they say; an AC whose record is missing says so (`記録なし`) | The sheet must not contain a claim the files do not back |
| C2 | **The test in the AC's words.** Restate each test's given / when / then in product words next to the approved text it was transcribed from, so a mismatch between the two is visible | This is the comparison the human is in the best position to make: does the test check what was asked for? |
| C3 | **The demonstration is a real run, at the sheet's commit.** For each step of the scenario: the action and what was observed — captured output, a screenshot, a terminal transcript. A step that could not be shown says `実演できず（理由）`; never write what the step *should* show | A demonstration written from expectations is the ✅ column again, in prose |
| C4 | **What needs the human's eye goes first**: every `⚠️` of `pre-pr`, the suggestions of `docode-review`, every decision a human made during the run (`人の決定` and HALT entries), every AC whose re-anchor is `n/a`, and every 違和感 already in the plan whose 扱い is `未定`, or is `現バージョン修正` and not marked as fixed (`completion-boundary.md`「The discrepancy record」— after a reopen, the points that led to it; a point with a `の修正` bullet is listed lower, with the AC that carried its fix) | These are the places where the evidence is thinner, a choice was made, or the human already said something differed; a human reading top-down meets them first |

---

## Where the sheet is written, and where a reviewer reads it

| Item | Rule |
|------|------|
| Place | `.claude/views/<plan file name without .md>.confirm.md` — the expanded view's place, under the same rules: **not committed** (`.gitignore`), outside every range a check reads. Captured images go in `.claude/views/<plan file name without .md>.confirm/` |
| Commit | The sheet names the commit it describes (`git rev-parse --short HEAD`), and says so when the working tree also had uncommitted implementation changes (`＋未コミットの変更`) |
| When it goes stale | When implementation changes after the sheet was generated. Regenerate it; a confirmation given on the stale sheet does not cover the change — the same rule as an approval given on an older commit ([`completion-boundary.md`](completion-boundary.md)「An approval covers the commit it was given on」) |
| On the PR path | A reviewer cannot read a file that is not committed, so the sheet goes **into the PR**: its body when the PR is opened by this flow (`run-exec-plan` Step 4c), or a comment, posted on the human's instruction, on a PR opened otherwise. What is posted **begins with the marker line `[docdd:confirmation-sheet] AI が作成した確認シート`** — in a project where the agent posts under the human's account, that line is how a later session tells the sheet from something the human wrote. It names its commit; when a new sheet replaces it, replace it in the PR too. Images under `.claude/views/` are not visible there: the PR carries the text of the demonstration (the captured output, the observed result per step) and says which images exist locally. A sheet too long for one body goes in comments, in order, **each part beginning with the marker line**. The reviewer answers the second question in a review body or a PR comment — not on a line of the diff — and the agent transcribes it from there when `complete-exec-plan` Step 2b reads the PR, under `completion-boundary.md`「The discrepancy record」 (who counts, and that the sheet the agent posted is never read back as an answer). What happens to an answer written after the complete commit is in that section's 「After the complete commit, nothing reads the PR again」 |
| In the conversation | The "確認してほしいこと" block and the path. Do not paste the whole sheet |

---

## Layout

```markdown
# {プラン名} — 確認シート

対象: `<commit>` 時点{＋未コミットの変更}。起点の文書: {US-XXX}, {spec ファイル}, {E2E-NNN}

## このプランが終わると（できたこと）
{US のゴール像の該当部分を引用}

## 確認してほしいこと
1. 通しの流れ（{E2E-NNN}）を動かして確かめる — 実行方法: `{コマンド}` ／ 実演記録は下の「通しの流れ」
2. 自分の実際の用事を1つ、上の手順をなぞらずに試す — 始め方: `{コマンド・画面}`（動かせる環境が無ければ飛ばしてよい）
3. 目を通してほしい点（{n} 件）
   - {pre-pr の ⚠️ ／ docode-review の提案 ／ 走行中の人の決定 ／ 再アンカーが n/a の AC ／ 扱いが未定の違和感・直すと決めてまだ直されていない違和感}
4. 思っていたものと違う点はありますか。受け入れ基準を満たしていても構いません。無ければ「なし」と答えてください
{`[E2E]` AC の無いプラン（ドキュメントだけのプランなど）では 1 と 2 を置かない}

## 通しの流れ（{E2E-NNN}）
{Mermaid flowchart — シナリオのステップ}

### ① {ステップ} ── {AC-NNN}
- [承認済み・{US-XXX § AC-NNN}] {US の bullet の原文}
- [承認済み・{spec §「節」}] {spec の該当節の原文}
- [1行] {プランの AC 行}
- [テスト] `{テストファイル}::{テスト名}` — {前提} のとき {操作} すると {結果} になることを確かめる
- [赤→緑] 実装前に赤（期待: {…}／実際: {…}）→ 実装後に緑（{n} 件）
- [仕様との照合] {spec §「節」} と照合し一致 ／ n/a（{理由}）
- [実演] {操作} → {観察した結果}（{出力・画面}）／ 実演できず（{理由}）

### どのステップにも現れない AC
...

## このプランに入れなかったもの
{展開ビューと同じ。走行中に取り下げた AC があればここに}

## 機械向けの記録（読まなくてよい）
{Decision Log の該当行、pre-pr・docode-review の結果}
```

---

## The method in the confirmation record

The record keeps its format ([`completion-boundary.md`](completion-boundary.md)「The human
confirmation record」). Its `<方法>` names the sheet's commit and how the `[E2E]` AC was seen, as
the human described it:

```markdown
- 人の確認: 全 AC（AC-001〜AC-005）— <確認者>, YYYY-MM-DD, 確認シート（a1b2c3d）で機能 AC、[E2E] AC-005 は実演記録を確認。根拠: 発言「<their words, verbatim>」
- 人の確認: 全 AC（AC-001〜AC-005）— <確認者>, YYYY-MM-DD, PR #12 のレビュー（確認シート a1b2c3d、[E2E] AC-005 は自分で実行）。根拠: PR #12 approve（…）
```

The `<方法>` is the human's account of what they did, transcribed — not inferred from which files
exist. When they confirmed without the sheet, or without seeing the flow, the record says what they
did say; when they tried a task of their own, it says that too, in their words. Their answer to the
second question is not part of this record: it has its own bullets
([`completion-boundary.md`](completion-boundary.md)「The discrepancy record」).

---

## Where this is applied

| Call site | When | Action |
|-----------|------|--------|
| `pre-pr` (⑧) | Every AC of the plan is `- [x]` and the plan is still in `active/` | Generate the sheet (also in the report-only mode `run-exec-plan` Step 4b uses: the sheet is written outside the code and the documents) and name its path. The 「確認してほしいこと」 block it puts in the conversation carries the second question; an answer given there is transcribed |
| `run-exec-plan` (Step 4c) | Opening the draft PR | Put the sheet in the PR body |
| `complete-exec-plan` (Step 2) | No confirmation record is in hand | Hand the human the sheet — regenerated if it is stale or gone — when asking whether they have confirmed every AC; the sheet carries the second question |
| `complete-exec-plan` (Step 2b) | A confirmation or a delegation is in hand, and the second question has not been answered for the state being confirmed | Ask the second question once, on its own, naming the sheet's path when the sheet is there; transcribe an answer that is in hand |
| [`completion-boundary.md`](completion-boundary.md) | The human confirmation record | `<方法>` names the sheet's commit and how the `[E2E]` AC was seen |
| [`completion-boundary.md`](completion-boundary.md) | The discrepancy record | The answer to the second question, in that file's format |
