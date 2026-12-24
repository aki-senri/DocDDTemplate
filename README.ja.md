# DocDD Template

**Document-Driven Development（ドキュメント駆動開発）** のスターターテンプレートです。  
Claude Code と組み合わせることで、AIエージェントがドキュメントを読みながら自律的に開発を進められる環境を構築します。

> English version: [README.md](README.md)

---

## DocDD とは

コードと常に同期した「生きたドキュメント」を中心に置き、AIエージェントが開発フロー全体を通じて正しい文脈で動けるようにする開発手法です。

```
ドキュメント = 定義（何を作るか）
スキル       = 操作（どうやって進めるか）
settings.json = トリガー（いつ自動実行するか）
```

- **CONTEXT.md**（≤50行）が常に「今どこにいるか」を示すナビゲーションマップとして機能します
- `tracks:` フィールドがドキュメントとコードの対応を定義し、乖離を自動検出します
- フェーズ0〜4の構造化されたワークフローで、要件定義から運用まで一貫して管理します

---

## 開発フェーズ

| フェーズ | 内容 | 主な成果物 |
|---------|------|-----------|
| Phase 0 | プロジェクト初期化 | CONTEXT.md, overview.md, decisions.md |
| Phase 1 | ナレッジベース構築 | invariants.md, patterns.md, architecture.md |
| Phase 2 | 要件定義・仕様・設計 | user_stories, app_spec.md, api_spec.md, data_model.md |
| Phase 3 | 実装 | コード + ドキュメントの同期維持 |
| Phase 4 | 品質・運用 | review_checklist.md, test_strategy.md |

---

## クイックスタート

### 1. テンプレートをコピーする

このリポジトリを新しいプロジェクトのリポジトリにコピーするか、テンプレートとして使用します。

```
.claude/                   ← そのまま残す（スキル・設定）
.github/workflows/         ← そのまま残す（CI: PR ごとにドキュメント lint と完了の境界を検査）
```

CI でマージを止めるには、リポジトリの branch protection で `DocDD checks` のジョブを必須のステータスチェックにする（リポジトリ設定）。

### 2. プロジェクトを初期化する

Claude Code で以下を実行します：

```
/init-project
```

インタビュー形式でプロジェクト概要・技術スタック・開発ルール・プラットフォームを収集し、Phase 0 → Phase 1 のドキュメントを自動生成します。

### 3. 機能実装を始める

```
/create-requirements ← User Story・ゴール像・AC 条件を定義（任意・推奨）
/create-spec         ← アプリ仕様と E2E シナリオを起草（任意・小さな変更ならスキップ）
/create-exec-plan    ← 実行計画を作成（AC-001~ と [E2E] AC を定義し、各 AC の起点を
                       記録して AC readiness を検査。承認済みの US からは起草され、
                       人は「決めてほしいこと」にだけ答える）
   （標準: 上の3つを同じブランチで続け、1つの PR でまとめて承認する）
/start-feature       ← 実装前の確認・AC readiness の再検査・ブランチ作成
                       （手動の経路。run-exec-plan は準備を自分で行う）
/run-exec-plan       ← AC を1つずつ自走実装（起点を読む→テストを先に赤で置く→実装→
                       緑になったら spec 該当節へ再アンカー）（opt-in）。その後
                       docode-review と /pre-pr まで回し、「PR まで」で起動すればドラフト PR も作る
   （手動で進める場合: その AC のテストを書いて赤を確認 → コードを書く
     → /check-doc-freshness → /check-invariants → /run-tests）
/pre-pr              ← PR前の総合チェック
（人が全 AC を確認 — /pre-pr が書く確認シートで。[E2E] は実演で、他はシートで。
  PR の前でも、PR レビューでもよい。あわせて「思っていたものと違う点はあるか」も尋ねられる
  — 答えは違和感として記録され、完了は止めない）
/complete-exec-plan  ← 確認を記録し、同じブランチに complete コミットを積んでからマージ
                       （1 PR で完結。移動だけの PR は作らない）
```

> 最小ループに必須なのは `create-exec-plan` 以降のみ。`create-requirements` / `create-spec` は
> 「何を作るか」が曖昧なときやチームで共有するときに推奨。

---

## 人とAIの役割分担

DocDD は責任を分ける ── **「決定」は人、「実行」は AI**。

- **人が起動する**のは統治・判断のスキル（要件定義、AC 凍結、自走起動、レビュー、マージ）。
- **AI が内部で回す**のは検証・支援のスキル。人は直接呼ばず、上位スキルが自動で回す。

詳しい責任分担・人間視点のフロー・どのスキルがどれを呼ぶかは
[`ONBOARDING.ja.md` §6-0](ONBOARDING.ja.md#6-0-人が何をするか責任分担)
（English: [`ONBOARDING.md` §6-0](ONBOARDING.md#6-0-what-the-human-does-responsibility-split)）を参照。
スキル依存関係を含む全体フローは [`SKILL_FLOW.md`](SKILL_FLOW.md) にあります。

---

## スキル一覧

スキルの実行は Claude Code のチャットで `/スキル名` と入力します。

### 人が直接起動する（統治・判断）

| スキル | 用途 |
|-------|------|
| `init-project` | プロジェクト初期化（Phase 0 → Phase 1）。導入時に一度 |
| `create-requirements` | User Story・**ゴール像**（完成時にできること／主要ユーザージャーニー／非ゴール）・受け入れ条件・制約と、判断に使った資料（`## 関連`。repo 外の資料は調査ノート化を提案）を定義（`docs/01_requirements/`） |
| `create-spec` | 承認済み要件からアプリ仕様（*何をするか*）と **E2E シナリオ**（`E2E-001 → AC-001, AC-003` の横断 traceability）を起草（`docs/02_spec/` と、1シナリオ1ファイルの `docs/01-02_e2e/`。`status: draft`。人間承認が必要）。仕様の決定に使った資料を `## 関連` に残し、決定を ADR（`decisions.md`）にするかを尋ねる |
| `create-exec-plan` | 受け入れ基準（AC-001~）と **最低1本の `[E2E]` AC**（documentation-only プランは持たない）を持つ実行計画を新規作成。各 AC の **AC readiness**（測定可能性）を検査し、**`## Sources`**（その AC が凝縮した US bullet と spec 該当節）を記録する。DocDD のプロセスを変えるプランには**周回を辿る**検証 AC を置く。承認済みの US から起票するときはプランを**起草**し、人には**展開ビュー**（起点の原文を通しの流れの順に引用した一時ファイル）を見せて決めてほしいことだけを問う |
| `start-feature` | 実装開始前の確認・**AC readiness の再検査**・`## Sources` が指す US / spec の読み込み・ブランチ名決定（機能ごとに一度。手動の経路で使い、`run-exec-plan` は準備を自分で行う） |
| `run-exec-plan` | ループ開始前に **AC readiness** を検査（NOT READY があれば開始せず HALT）し、`[E2E]` のテストを赤で配置してから、AC を1つずつ自走実装（**起点を読む**→**テストを先に赤で置く**→実装→テスト→修正→**spec 該当節へ再アンカー**→次）。停止条件でのみ HALT（opt-in）。起動1回で準備（`start-feature` 相当）も行い、`docode-review` の後に `pre-pr` を回す。「PR まで」で起動すれば push して**ドラフト** PR を作る。HALT は選択肢・推奨・選んだ場合の差分つきの決定依頼で出す |
| `pre-pr` | PR前の総合チェック（invariants / doc-freshness / doc-invariants / review_checklist / run-tests / exec-plan更新 / 完了の境界） |
| `complete-exec-plan` | 人が全 AC を確認した記録（ドキュメントだけのプランでは、人が AC の照合を AI に委ねた記録でもよい）を入口条件に、実行計画を `active/` から `completed/` へ移動し、実装ブランチに **complete コミット**（AI の作業と人の確認の境界）を積む。マージ前・実装と同じ PR |
| `promote-spec` | 次バージョン仕様（`spec/<label>` ブランチ）を現ターゲットへ昇格（スプリント境界） |
| `gc` | 定期ガベージコレクション（ドキュメント・アーキテクチャの健全性チェック。週次） |

### AI が内部で回す（検証・支援）

| スキル | 用途 |
|-------|------|
| `run-tests` | テスト実行・仕様照合（テスト失敗時は仕様照合ゲートで対処方針を決定。red-first 実行では妥当な赤／無効な赤を判別） |
| `check-invariants` | `invariants.md` の不変条件を実装コードに対して検証 |
| `check-doc-freshness` | 変更されたコードに対応するドキュメントの鮮度チェック |
| `check-doc-invariants` | ドキュメントの構造ルール（doc-INV）違反をチェック |
| `update-context` | CONTEXT.md を現在の状態に更新 |

### 独立レビュー（起草文脈を持たない）

| スキル | 用途 | タイミング |
|-------|------|-----------|
| `doc-review` | 独立エージェントが要件・仕様ドキュメントをレビュー（共通の AC readiness 基準による検証可能性・網羅性・参照方向・結論に根拠が残っているか） | 任意・必要に応じて人が起動 |
| `docode-review` | 独立エージェントが変更コードを AC と一般品質に対してレビュー | `run-exec-plan` が自走完了した時点で**必須**（Step 4a が `pre-pr` の前に本スキルを呼ぶ。❌ のうち「人の判断が要る」と分類された指摘があれば HALT、それ以外は driver が直して新しいレビューを受ける。最大2回）。手動実装（`start-feature`）経路では従来どおり任意 |

> `run-tests`・`doc-review`・`docode-review` はモデル起動可（呼び出し側は Skill ツールで起動）。他の内部スキルは上位スキルが `SKILL.md` の手順をインライン実行する。`.claude/skills/docdd-reference.md`「検証スキルの呼び出しポリシー」を参照。

---

## ディレクトリ構成

```
プロジェクトルート/
├── .github/workflows/         # docdd-checks.yml — CI: PR ごとにドキュメント lint と完了の境界を検査
├── .claude/
│   ├── settings.json          # フック設定（コード変更時の自動リマインド）
│   ├── hooks/                 # spec-gate.py（仕様ゲート）・post-tool-notify.py
│   ├── scripts/               # check_doc_lint.py（スクリプト化された DOC-INV。check-doc-invariants が実行）
│   │                          # check_completion_boundary.py（pre-pr ⑦ と CI）
│   └── skills/                # 各スキルの定義
│       ├── docdd-reference.md # 必要なときに開く参照（単一ソースの索引・stale の扱い・昇格など）
│       ├── init-project/
│       ├── create-requirements/
│       ├── create-spec/
│       ├── create-exec-plan/
│       ├── start-feature/
│       ├── run-exec-plan/
│       ├── pre-pr/
│       ├── complete-exec-plan/
│       ├── promote-spec/
│       ├── run-tests/
│       ├── check-invariants/
│       ├── check-doc-freshness/
│       ├── check-doc-invariants/
│       ├── doc-review/
│       ├── docode-review/
│       ├── update-context/
│       └── gc/
├── docs/                      # ← init-project が生成（初期は存在しない）
│   ├── 00_project/            # overview.md, decisions.md, glossary.md, research/（背景資料）
│   ├── 01_requirements/       # constraints.md, user_stories/
│   ├── 01-02_e2e/             # E2E-NNN_*.md（1シナリオ1ファイル。範囲 01-02 ＝要件・仕様の双方と双方向）
│   ├── 02_spec/               # app_spec.md（アプリが何をするか）
│   ├── 03_design/             # architecture.md, data_model.md, api_spec.md
│   ├── 04_implementation/     # invariants.md, patterns.md, dependencies.md
│   ├── 05_quality/            # test_strategy.md, review_checklist.md
│   ├── 06_operations/         # environments.md, monitoring.md
│   └── 07_ai_context/         # CONTEXT.md（ナビゲーションマップ）
└── exec-plans/                # ← create-exec-plan が生成（初期は存在しない）
    ├── active/                # 進行中の実行計画
    └── completed/             # 完了した実行計画
```

---

## ハーネス（自動化）

`.claude/settings.json` に PostToolUse フックが設定されています。

| トリガー | リマインド内容 |
|---------|--------------|
| `exec-plans/completed/` を編集 | `update-context` の実行を促す |
| `exec-plans/active/` を編集 | CONTEXT.md の更新確認を促す |
| テストファイルを編集（`*.Test.cs` / `*.test.ts` / `*.spec.ts` 等） | 変更が仕様（AC-ID）に基づいているか確認を促す |
| コードファイルを編集 | `check-doc-freshness` の実行と、テスト失敗時の `run-tests` による仕様照合を促す |

コードファイルの検出は言語非依存（`.md` `.json` `.yaml` 等のドキュメント・設定ファイル以外をコードとして扱います）。

---

## テスト保証（仕様照合ゲート）

DocDD では、テストを「仕様の実行可能な表現」として位置づけます。

### red-first（INV-T02）

仕様の表現である以上、テストは**仕様から**書かれなければなりません。AC ごとに、実装が存在しない
状態で **AC 行とその起点**からテストを起草し、実行して「正しい理由で赤になる」ことを確認します。
その観測を
exec-plan の Decision Log に記録した時点で期待値が凍結されます。実装と同時に書かれたテストは
コードの挙動を写したものになり、AC を満たしていても満たしていなくても緑になります。

`/run-exec-plan` は AC ごとにこれを行い、`[E2E]` のテストはどの AC の実装よりも先に赤で配置します。
手順・妥当な赤と無効な赤の区別・適用外は
[`.claude/skills/run-tests/red-first.md`](.claude/skills/run-tests/red-first.md) を参照してください。

### AC の起点と spec 再アンカー

exec-plan の AC は**1行**です（`spec-gate.py` が `AC-(\d{3}):` で拾うため）。検証可能な bullet は
User Story に、振る舞いは spec の「satisfies AC-NNN」節に残ります。どこを指しているかを書いていない
プランは、実装者に目標ではなく「1行の解釈」を渡すことになります。

そこで各プランは `## Sources` 表（AC ごとに1行）を持ち、それが2つの場面で読まれます。

- **テストを起草する前**（`run-exec-plan` Step 1b、`start-feature` Step 2）— given/when/then が、
  凝縮された1行ではなく凍結された目標そのものから来るようにするため。
- **AC を `- [x]` にする前**（`run-exec-plan` Step 3a）— *spec 再アンカー*。テストが緑でも、それは
  転記された分しか証明しません。出来上がった振る舞いを、その AC が辿る spec 該当節ともう一度
  突き合わせます。

起点として認めるのは人が凍結した仕様文書だけで、実装コードや設計文書（`docs/03_design/` 以下）は
含みません（含めると red-first が閉じた穴が開きます）。調査ノートや `docs/00_project/` の ADR などの
背景資料は「なぜその仕様か」を知るために読んでよいが、期待値を起草してはなりません。
`E2E-NNN` はそれを名指すプランの確定時に凍結し、要件に無い成果を述べる E2E は転記せず人が判断する要件の穴として扱います
（[`.claude/skills/create-spec/e2e-interaction.md`](.claude/skills/create-spec/e2e-interaction.md)）。
表の書式・起点が AC 行と食い違う4通り・再アンカーの判定は
[`.claude/skills/create-exec-plan/ac-sources.md`](.claude/skills/create-exec-plan/ac-sources.md)
を参照してください。

### 仕様照合ゲート

実装が存在する状態でテストが失敗したとき、すぐにテストを修正してはいけません。
`run-tests` スキルが以下の判断ゲートを提示します：

```
A) テストは仕様を正しく表現している
   → 実装にバグがある。実装を修正する。

B) 仕様が変更され、テストが古くなっている
   → 仕様（AC-ID）に基づいてテストを修正する。
   ⚠️ 実装の挙動に合わせてテストを修正することは禁止（INV-T01）
```

### AC-ID によるトレーサビリティ

受け入れ条件（exec-plan の `AC-001`, `AC-002`, ...）をテストコードに記載し、
仕様とテストの対応を追跡します。

```csharp
// C# / xUnit
[Trait("AC", "AC-001")]
public void Login_WithInvalidPassword_Returns401() { ... }
```

```typescript
// TypeScript / Vitest
describe('AC-001: 無効なパスワードでのログイン', () => {
  it('401 を返す', () => { ... });
});
```

`run-tests` スキルは、全 AC-ID にテストが対応しているかカバレッジを確認します。

### フロー内での実行タイミング

| タイミング | 目的 |
|-----------|------|
| `start-feature` 開始時 | ベースライン確認（グリーン状態で実装を始める） |
| 実装中（随時） | `/run-tests` で随時確認 |
| `pre-pr` | PR前の最終確認（失敗・未カバー AC があれば保留） |
| `complete-exec-plan` | 全 AC-ID テスト通過を完了の必須条件とする（人の確認記録とあわせて） |

---

## ドキュメントとコードの同期

各ドキュメントのフロントマターに `tracks:` フィールドを設定することで、対応するコードファイルを定義します。

```yaml
---
status: active
tracks:
  - src/**/models/**
  - src/**/repositories/**
---
```

`check-doc-freshness` スキルがこのフィールドを読み取り、コード変更時に対応ドキュメントの更新漏れを検出します。

---

## 詳細仕様

各スキルの `SKILL.md` を参照してください。ドキュメント構成・必須/任意の判断基準・statusライフサイクル・exec-planテンプレートは `init-project/SKILL.md` に集約されています。

---

## ライセンス

[MIT](LICENSE)
