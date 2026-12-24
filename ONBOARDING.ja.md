# DocDD 導入マニュアル

ドキュメント駆動開発（DocDD）を既存または新規プロジェクトに導入するための手順書です。

> For the English version, see [ONBOARDING.md](ONBOARDING.md).

---

## 目次

1. [DocDD とは何か](#1-docdd-とは何か)
2. [前提条件](#2-前提条件)
3. [ケース A: 新規プロジェクト（ドキュメントなし）](#3-ケース-a-新規プロジェクトドキュメントなし)
4. [ケース B: 既存プロジェクト（ドキュメントあり）](#4-ケース-b-既存プロジェクトドキュメントあり)
5. [自動化の仕組み（フック）](#5-自動化の仕組みフック)
6. [日常の開発フロー](#6-日常の開発フロー)
7. [ドキュメント作成ルール](#7-ドキュメント作成ルール)
8. [トラブルシューティング](#8-トラブルシューティング)

---

## 1. DocDD とは何か

DocDD は「コードと常に同期した生きたドキュメント」を軸に置き、AI エージェント（Claude Code）が正しい文脈で開発フロー全体を進められるようにする開発手法です（実装などの「実行」は AI が自走し、AC 凍結・仕様変更・PR マージなどの「決定」は人が担う）。

```
ドキュメント  = 定義（何を作るか）
スキル        = 操作（どうやって進めるか）
settings.json = トリガー（いつ自動確認するか）
```

### DocDD がなければ何が起きるか

| 問題 | 結果 |
|------|------|
| 仕様なしに実装が始まる | AI がコンテキスト不足のまま動く |
| テスト失敗時に「とりあえず直す」 | テストが仕様ではなく実装に追従する |
| ドキュメントを更新し忘れる | コードとドキュメントが乖離していく |

DocDD は **仕様ファーストゲート**（spec-gate）と **スキル群**によって、これらを構造的に防ぎます。

---

## 2. 前提条件

| 要件 | 詳細 |
|------|------|
| Claude Code | インストール済み・プロジェクトで使用可能であること |
| Git リポジトリ | 対象プロジェクトが `git init` 済みであること |
| Python 3 | `python3` コマンドが利用可能であること（フック実行に使用） |
| DocDD テンプレート | このリポジトリへのアクセス |

---

## 3. ケース A: 新規プロジェクト（ドキュメントなし）

ゼロからプロジェクトを始める場合の最短手順です。

### 手順

#### Step 1: ファイルをコピーする

DocDD テンプレートから以下の 2 つをプロジェクトルートにコピーします。

```
your-project/
├── .claude/          ← テンプレートの .claude/ をそのままコピー
│   ├── hooks/
│   ├── settings.json
│   └── skills/
└── CLAUDE.md         ← テンプレートの CLAUDE.md をそのままコピー
```

> **注意**: `.claude/settings.local.json` はコピー不要です。各開発者のローカル設定なので git 管理外で構いません。

コピーコマンド例:

```bash
# テンプレートリポジトリを clone またはダウンロード後
cp -r DocDDTemplate/.claude your-project/.claude
cp DocDDTemplate/CLAUDE.md  your-project/CLAUDE.md
```

#### Step 2: プロジェクトを初期化する

コピー先のプロジェクトで Claude Code を開き、以下を実行します。

```
/init-project
```

Claude が以下の 4 つの質問をインタビュー形式で行います（一問ずつ）。

| 質問 | 答える内容 |
|------|-----------|
| Q1. プロジェクト概要 | 目的・対象ユーザー・主要機能を 3 行以内で |
| Q2. 技術スタック | 言語・フレームワーク・DB・配布方法と選定理由 |
| Q3. 開発ルール | ブランチ戦略・PR/レビュー方針・テスト方針・AI 関与度 |
| Q4. プラットフォーム | Windows (WPF/.NET)・Web (React/ASP.NET)・その他 |

インタビュー完了後、以下が自動生成されます。

**Phase 0（共通）:**
- `docs/00_project/overview.md` — プロジェクト概要
- `docs/00_project/decisions.md` — 決定の記録（ADR）。初期化時は技術選定。以降は `/create-spec`・`/promote-spec` が要件・仕様の決定を ADR にするかを尋ねる（書式は `.claude/skills/init-project/adr-format.md`。却下した案とその理由の節が必須）
- `docs/07_ai_context/CONTEXT.md` — ナビゲーションマップ

**Phase 1（プラットフォーム別）:**
- `docs/01_requirements/` — 要件・ユーザーストーリー
- `docs/03_design/` — アーキテクチャ・データモデル
- `docs/04_implementation/` — 不変条件・パターン・依存関係
- `docs/05_quality/` — テスト戦略・レビューチェックリスト

#### Step 3: 機能実装を開始する

ドキュメント生成後は [日常の開発フロー](#6-日常の開発フロー) に進みます。

---

## 4. ケース B: 既存プロジェクト（ドキュメントあり）

すでにドキュメントが存在するプロジェクトに DocDD を後から導入する場合、以下の 2 つの方針を選択します。

### 方針の選択基準

| 状況 | 推奨方針 |
|------|---------|
| ドキュメント量が少ない・構造が未整備 | **方針 1: スキルに合わせてドキュメントを整備** |
| ドキュメントが多く・独自の構造が確立している | **方針 2: ドキュメントに合わせてスキルを調整** |
| ドキュメント構造が DocDD と似ている | **方針 1 + 部分的な移行** |

---

### 方針 1: スキルに合わせてドキュメントを整備する

DocDD のディレクトリ構造に既存ドキュメントをマッピングするアプローチです。

#### Step 1: .claude/ と CLAUDE.md をコピーする

ケース A と同じ手順で `.claude/` と `CLAUDE.md` をコピーします。

#### Step 2: 既存ドキュメントを DocDD 構造に移行する

既存ドキュメントを以下のディレクトリに移行・再構成します。

```
docs/
├── 00_project/
│   ├── overview.md       ← プロジェクト概要（README.md から移植可）
│   ├── decisions.md      ← 技術選定・要件・仕様の決定理由（ADR 形式に変換。却下した案も残す）
│   └── research/         ← （任意）調査ノート — 背景資料。テストの起点にはしない（書き換えず、変わりうる情報は再確認の期日を持つ）
├── 01_requirements/
│   └── user_stories/     ← 要件定義・ユーザーストーリー
├── 01-02_e2e/
│   └── E2E-001_*.md      ← E2E シナリオ（1シナリオ1ファイル。/create-spec が起草）
├── 02_spec/
│   └── app_spec.md       ← アプリ仕様（アプリが何をするか）
├── 03_design/
│   ├── architecture.md   ← アーキテクチャ図
│   └── data_model.md     ← ER 図・スキーマ定義
├── 04_implementation/
│   ├── invariants.md     ← 不変条件（最重要: 必ず作成）
│   └── patterns.md       ← 実装パターン・規約
├── 05_quality/
│   ├── test_strategy.md  ← テスト戦略
│   └── review_checklist.md
└── 07_ai_context/
    └── CONTEXT.md        ← ナビゲーションマップ（最重要: 必ず作成）
```

> **最低限必要なファイル**: `docs/04_implementation/invariants.md` と `docs/07_ai_context/CONTEXT.md` の 2 つ。この 2 ファイルがないと `/start-feature` が動作しません。
>
> **README.md を `overview.md` に移すとき**は、`docs/` の他の層へのリンクを本文での言及に置き換えて
> ください。`docs/00_project/` は最上流の層で、下の層へリンクしません
> （`.claude/skills/check-doc-invariants/SKILL.md` の DOC-INV-001）。

#### Step 3: CONTEXT.md を手動作成する

既存プロジェクトの状況を反映した `CONTEXT.md` を作成します。

```markdown
---
status: active
---

## プロジェクト概要
（プロジェクトの目的・対象ユーザー・主要機能を 3 行以内で）

## 技術スタック
| 区分 | 内容 |
|------|------|
| 言語 | |
| FW   | |
| DB   | |

## 開発ルール
- ブランチ戦略: 
- PR/レビュー: 
- テスト方針: 
- AI 関与度: 

## ドキュメント構成
（主要ドキュメントへのリンク）

## 現在のフェーズと優先タスク
Phase: Phase X
次のアクション → exec-plans/active/ を参照

## 参照ドキュメント
- docs/00_project/overview.md
- docs/04_implementation/invariants.md
```

#### Step 4: 各ドキュメントにフロントマターを追加する

DocDD のドキュメント鮮度チェック（`check-doc-freshness`）が動作するために、ドキュメントに `tracks:` フィールドを追加します。

```yaml
---
status: active
tracks:
  - src/**/models/**
  - src/**/repositories/**
---
```

`tracks:` フィールドがないドキュメントは鮮度チェックの対象外になります。

---

### 方針 2: ドキュメントに合わせてスキルを調整する

独自のドキュメント構造を維持しつつ、スキルのパスや期待するファイル名を変更するアプローチです。

#### 調整が必要なファイル一覧

| ファイル | 変更箇所 | 具体例 |
|---------|---------|-------|
| `.claude/skills/*/SKILL.md` | ドキュメントパスの参照箇所 | `docs/07_ai_context/CONTEXT.md` → `my-docs/context.md` |
| `.claude/skills/start-feature/SKILL.md` | Step 2 の読み込みドキュメント一覧 | パスを自分のドキュメント構造に合わせる |
| `.claude/skills/check-doc-freshness/SKILL.md` | `tracks:` フィールドの探索対象 | 独自ディレクトリを追加 |
| `.claude/skills/init-project/SKILL.md` | Phase 0/1 の生成ファイルリスト | 不要なドキュメントを除外 |
| `CLAUDE.md` | スキル一覧の説明・プロジェクト固有の規約 | 不要なスキルを削除。固有の規約は追記する（毎セッション読まれるので短く。長い手順は別ファイルにして名指す） |

#### 最小限の変更で DocDD を導入する場合

スキル全体を変更するのが大きい場合、以下の最小セットだけを導入することも可能です。

**必須（コアの仕組み）:**
- `.claude/hooks/spec-gate.py` — 仕様ファーストゲート
- `.claude/hooks/post-tool-notify.py` — コード変更後の通知
- `.claude/settings.json` — フックの設定
- `CLAUDE.md` — Claude への行動規範（毎セッション読む規約。図ルール・スキル一覧を含む）
- `.claude/skills/docdd-reference.md` — 必要なときに開く参照（単一ソースの索引と、stale の扱い・昇格などの手順。`CLAUDE.md` が名指す）
- `.claude/skills/create-exec-plan/` — 実行計画の作成（共通の AC readiness 基準 `ac-readiness.md` を含む）
- `.claude/skills/pre-pr/` — PR 前チェック

**省略可能（あると便利）:**
- `.claude/skills/create-requirements/` — User Story 定義（要件が曖昧な場合に有効）
- `init-project/` — 新規プロジェクト向け（既存ドキュメントがあれば不要）
- `check-doc-freshness/` — `tracks:` フィールドを整備するまで不要
- `gc/` — 週次メンテナンス（初期は不要）

---

## 5. 自動化の仕組み（フック）

`.claude/settings.json` に 2 種類のフックが設定されています。

### フック 1: 仕様ファーストゲート（UserPromptSubmit）

**タイミング**: ユーザーがメッセージを送信した瞬間（Claude が処理する前）

**動作**: 実装の意図（「実装して」「コードを書いて」「fix」など）を検知したとき、以下を確認します。

```
状態                              → Claudeの応答
──────────────────────────────────────────────────
exec-plans/active/ が空           → /create-exec-plan を提案、実装しない
exec-plan に AC-001〜 がない      → AC の追加を求め、実装しない
AC はあるが AC 番号を指定していない → 「どの AC を実装しますか？」と確認、実装しない
AC 番号が指定されている           → 実装を開始する
```

> **例外処理**: ユーザーが「仕様なしで進めることを確認します」と明示的に言った場合のみ、`exec-plans/.spec-override` ファイルが作成されてゲートをスキップできます。

### フック 2: 変更後の通知（PostToolUse）

**タイミング**: Claude がファイルを Write または Edit した後

| 変更対象 | 通知内容 |
|---------|---------|
| `exec-plans/completed/` | `update-context` の実行を促す |
| `exec-plans/active/` | CONTEXT.md の優先タスク更新を確認する |
| テストファイル (`*.Test.cs`, `*.test.ts` 等) | 変更が AC-ID に基づいているか確認する |
| コードファイル（上記以外） | `check-doc-freshness` の実行と仕様照合ゲートを促す |

> **注意**: これらのフックは **警告通知のみ** で実行をブロックしません。確認を促すメッセージが Claude に渡されます。

### フックが動かない場合

| 症状 | 確認箇所 |
|------|---------|
| フックがまったく反応しない | `python3` が PATH に存在するか確認 |
| Windows で動作しない | `python3` ではなく `python` が必要な場合、`settings.json` の `command` を修正 |
| 仕様ゲートが誤検知する | `spec-gate.py` の `IMPL_PATTERNS` / `DOC_ONLY_PATTERNS` を調整 |

---

## 6. 日常の開発フロー

### 6-0. 人が何をするか（責任分担）

DocDD では **「決定」は人、「実行」は AI** に分ける。人の主な仕事は **ドキュメントの整備とレビュー**で、実装を進めるための指示は最小化される。

#### A. 人が直接使うスキル / AI が内部で回すスキル

下表は日常の実装フローで使う主要スキル。これ以外に `init-project`（導入時に一度）・`doc-review`（任意の独立レビュー）・`docode-review`（表の直後の注記のとおり、経路によって両方の段にまたがる）があり、スキルは全部で 17 個。日常的に意識するのは下表だけでよい。

| 層 | スキル | 人の関わり方 |
|----|--------|------------|
| 人が直接使う（統治・判断） | `create-requirements` / `create-spec` / `create-exec-plan` / `start-feature` / `run-exec-plan` / `pre-pr` / `complete-exec-plan`<br>周期: `promote-spec` / `gc` | 人が起動し、判断する |
| AI が内部で回す（実行・検証） | `run-tests` / `check-invariants` / `check-doc-freshness` / `check-doc-invariants` / `update-context` | 人は直接呼ばない（上位スキルが自動で回す） |

> 人が起動するのは上段（**7 ＋ 周期 2**）。`create-spec` は承認済み要件からアプリ仕様を起草し、人間承認後に `create-exec-plan` へハンドオフする（任意・小さな変更ならスキップ）。自走の経路では `run-exec-plan` の起動1回が準備（`start-feature` 相当）・ループ・レビュー・`pre-pr` を担い、起動時に「PR まで」と指示すればドラフト PR まで作る。`start-feature` と `pre-pr` は手動の経路で人が起動する。下段の検証スキルは、上段スキルがそれぞれ必要な範囲で内部呼び出しする（例: `run-tests` は `start-feature` / `run-exec-plan` / `pre-pr` / `complete-exec-plan`、`check-*` は `run-exec-plan` / `pre-pr` / `gc`）。`update-context` は `gc` から呼ばれる（`complete-exec-plan` は CONTEXT.md を直接更新し、`update-context` は呼ばない）。
>
> `docode-review` は経路によって両方の段にまたがる。`run-exec-plan`（Step 4a）はプランの全 AC が
> `- [x]` になった時点でこれを**内部から必須呼び出し**する。❌ のうちレビュー側が「人の判断が要る」と分類した指摘があれば
> `pre-pr`（Step 4b）へ進まず HALT し、それ以外の指摘は driver が直して新しいレビューを受ける（最大2回）。
> 一方、手動実装（`start-feature`）経路では従来どおり人が直接起動する任意スキルのままである
> （`doc-review` と同じ扱い）。

#### B. 人間視点のフロー

```mermaid
flowchart TD
    A["① ドキュメント整備<br/>create-requirements / create-spec / docs（何を作るか）"] --> B
    B["② AC を凍結<br/>create-exec-plan — ①② を1つの PR で一括承認"] --> C
    C["③ 自走を起動（1回）<br/>run-exec-plan（準備も自分で行う。「PR まで」でドラフト PR まで）"]
    C --> D{AI が HALT?}
    D -->|停止条件 a〜f| E["④ 人が判断<br/>決定依頼に答える — 文書の修正は AI が起草し人が承認"]
    E --> C
    D -->|全 AC 完了・レビューと pre-pr 済み| F["⑤ 確認シートで全 AC を確認<br/>[E2E] は実演で・機能 AC はシートで<br/>＋思っていたものと違う点を答える（記録のみ・完了は止めない）"]
    F --> G["⑥ 完了 & マージ<br/>complete-exec-plan（ブランチに complete コミット）→ マージ"]
```

上図のボックス ①②③④⑤⑥ はいずれも人の操作（③ は `run-exec-plan` の起動1回。準備を自分で行い、ループの後に `docode-review` と `pre-pr` まで回す。手動の経路では `start-feature` と `pre-pr` を人が起動する）。ただし ③ で起動した後の「起点を読む→テストを先に赤で置く→実装→テスト→修正→spec 該当節へ再アンカー→次 AC」のループ（C↔D）は AI が自走し、人は AI が停止条件（CLAUDE.md「自律実装ループ」の a〜f）で HALT したとき（④）だけ戻ればよい。人の実装指示は基本「AC 番号を渡す」だけ。

#### C. 責任分担表

| フェーズ | 人の責任 | AI の責任 |
|---------|---------|----------|
| 要件・仕様 | User Story / AC を定義・凍結する。readiness 検査で NOT READY となった AC を書き直す。起点と AC 行が食い違うときにどちらが正かを決める | 対話で引き出し、ドラフトを書き、各 AC の起点を記録し、readiness 検査を実行する。承認済みの US からはプランを起草し、展開ビューで見せて決めてほしいことだけを問う（AC を独断で書き換えたり、食い違う2つの凍結文書のどちらかを独断で選んだりはしない） |
| 実装・検証 | （指示は AC 番号のみ） | 起点を読む→テストを先に赤で置く→実装→テスト→修正→spec 該当節へ再アンカー→次 AC を自走、`run-tests` / `check-*` を内部実行 |
| 仕様変更・テスト期待値 | 変更可否を判断する（外側ゲート） | 変更が必要だと検知したら停止・提示する |
| レビュー・PR | plan の全 AC を確認し（コミットを見て、または PR レビューで。ドキュメントだけのプランは AC の照合を AI に委ねてもよい）、complete コミットがブランチに積まれてからマージする | `pre-pr` で総合チェックを実行する。人の確認（発言または PR approve）を根拠に `complete-exec-plan` で complete コミットを作る（自分の判断では作らない） |
| 昇格・GC | `promote-spec` / `gc` の実行可否を判断する | 差分解析・後処理を支援する |

> スキルの依存関係を含む全体の詳細フローは [`SKILL_FLOW.md`](SKILL_FLOW.md) を参照。

### 全体の流れ

```
0. /create-requirements → User Story・ゴール像・AC 条件を定義（任意・推奨）
                          ゴール像＝完成時にできること／主要ユーザージャーニー／非ゴール（必須）
0.5 /create-spec        → 承認済み要件からアプリ仕様（docs/02_spec/）と E2E シナリオ（docs/01-02_e2e/）を起草
                          （任意・小さな変更ならスキップ。標準は同じブランチで 0〜1 を続け、要件・仕様・シナリオ・
                           プランを1つの PR で承認する＝一括承認。US・spec を先に個別に承認する段階的な流れも選べる）
1. /create-exec-plan    → 実装計画・受け入れ基準（AC）を定義
                          承認済み（または同じ PR で一括承認する）US からは AI がプランを起草し、展開ビュー（.claude/views/・コミットしない）を
                          書き出す。人は挙げられた「決めてほしいこと」にだけ答える
                          機能 AC に加えて最低1本の [E2E] AC を置く
                          （documentation-only プランは置かず E2E: n/a を記録）
                          AC readiness 検査（R1〜R5）＝テストで判定できない AC はここで書き直す
                          ## Sources ＝ 各 AC がどの US bullet・どの spec 節を凝縮したかを記録
                          DocDD のプロセス（ループ・ゲート・再開・他が参照する規約）を変えるプランは
                          周回を辿る検証 AC を置く（記述の突き合わせだけでは足りない）
                          前向き6周に加え、変更を参照する既存地点を辿る「依存の逆流」1周
                          （状態遷移を変えず、他が読むものだけを変える変更は「依存の逆流」だけ）
2. /start-feature       → 手動の経路のみ: ドキュメント確認（## Sources が指す US / spec を含む）・
                          AC readiness の再検査・ブランチ作成（run-exec-plan は Step 0 で自分で行う）
3. /run-exec-plan       → 準備（プラン・専用ブランチ・baseline・開始記録）の後、まず AC readiness ゲート（NOT READY があればコードを書く前に HALT）
                          次に [E2E] のテストを実装前に赤で配置（red-first / INV-T02）
                          通過後、AC を 1 つずつ自走実装
                          （起点を読む→テストを先に赤で置く→実装→テスト→修正→
                           その AC の spec 該当節へ再アンカー→次 AC）
                          内部で /run-tests・/check-invariants・/check-doc-freshness を自動実行
                          停止条件（a〜f）に当たったときだけ人に確認（選択肢・推奨・選んだ場合の差分つきの決定依頼。
                          文書の修正は AI が起草し人が承認）
                          全 AC 完了後は docode-review → /pre-pr（報告のみ）。「PR まで」で起動すれば
                          push してドラフト PR も作る
4. /pre-pr              → 手動の経路: PR 前の総合チェック（run-exec-plan は自分で回し済み）
5. 全 AC を確認         → /pre-pr が書く確認シート（.claude/views/、または PR）で確認する。
                          [E2E] AC は通しの流れの実演で、機能 AC はシートで（PR はこの前でも後でもよい）。
                          あわせて「思っていたものと違う点はあるか」も尋ねられる（AC を満たしていても
                          構わない。違和感としてプランに記録され、完了は止めない。「なし」も答え）
6. /complete-exec-plan  → 確認を記録し、計画を completed/ へ移動して同じブランチに
                          complete コミット（境界）を積む → マージ
                          実装と完了を 1 PR で運ぶ。plan は 1 ブランチ・1 回の確認で
                          全 AC を賄える大きさで組む（create-exec-plan Q3f）
```

> `/run-exec-plan` は opt-in。1 つずつ手動で進めたい場合は、Step 3 を「その AC の起点を読む →
> テストを書いて
> 赤を確認する → コードを書く → `/check-doc-freshness` → `/check-invariants` → `/run-tests` →
> 出来上がりを spec 該当節と照合する」の
> 手動ループに置き換えてもよい。red-first は自走の仕組みではなく規約（INV-T02）なので、
> 手動パスでも同じ順序で行う。起点を読むことも同様で、`start-feature` がそのために
> `## Sources` の指す文書を読み込む。

### `/create-requirements` と `/create-exec-plan` の使い分け

| スキル | 目的 | 生成物 |
|-------|------|-------|
| `/create-requirements` | **何を作るか**と**完成したらどうなるか**を定義する（User Story + ゴール像 + AC 条件） | `docs/01_requirements/user_stories/US-XXX_{name}.md` |
| `/create-spec` | **アプリが何をするか**（目的・機能・振る舞い・スコープ）と**通しで何ができるか**（E2E シナリオ）を承認済み要件から起草する | `docs/02_spec/app_spec.md`、`docs/01-02_e2e/E2E-NNN_*.md`（`status: draft`） |
| `/create-exec-plan` | **どう作るか**を計画する（タスク分解 + 進捗管理） | `exec-plans/active/YYYY-MM-{name}.md` |

`/create-requirements` は任意ですが、チームで開発する場合や「何を作るか」が曖昧なときに先に実行しておくと、`/create-exec-plan` の AC 定義がより明確になります。`/create-requirements` が完了すると、「次のステップ: `/create-exec-plan` を実行してください。推奨 AC: AC-001, AC-002, ...」と案内されます。

### red-first: テストは実装より先に書く（重要）

AC ごとに、**まずテストを書きます**。実装がまだ存在しない状態で **AC 行とその起点**だけを見て起草し、
実行して
「正しい理由で赤になる」ことを確認します。その観測を exec-plan の Decision Log に記録した時点で、
期待値は凍結されます（`INV-T02`）。

```
AC と ## Sources が指す US bullet / spec 該当節を読む
   → テストを起草（実装コードは見ない） → 実行して赤を確認
   → 赤の理由を Decision Log に記録（ここで期待値が凍結） → 実装して緑にする
```

順序が重要な理由: 実装と同時に書かれたテストは「**コードがどう動くか**」を写したものになり、
AC を満たしていなくても緑になります。一度も赤になっていないテストは、何も測っていません。
`INV-T01`（下記）が「コードに合わせてテストを曲げること」を禁じるのに対し、`INV-T02` は
同じ穴を時間軸で塞ぎます。

赤が証拠になるのは、テストが実際に走った場合だけです。`expected 401, actual 500` は妥当な赤ですが、
「コンパイルが通らない」は何も測っていないため無効な赤です。手順と適用外
（documentation-only プラン、既に緑のテストで保証される preservation AC）は
[`.claude/skills/run-tests/red-first.md`](.claude/skills/run-tests/red-first.md) を参照してください。

### AC の起点: 1行の AC は「指し示すもの」

exec-plan の AC が1行なのは、`spec-gate.py` が `AC-(\d{3}):` で拾うからです。検証可能な 2〜5 個の
bullet は User Story に、振る舞いは spec の「satisfies AC-NNN」節に残ります。そこで各プランは、
AC ごとにその詳細がどこにあるかを書いた `## Sources` 表を持ちます。

```markdown
## Sources

| AC | US（検証可能な bullet） | spec（振る舞いの節） |
|----|------------------------|---------------------|
| AC-001 | `docs/01_requirements/user_stories/US-003_tagging.md` § AC-001 | `docs/02_spec/app_spec.md` §「タグの付与」 |
```

この表は2回読まれます。**テストを起草する前**（凝縮された1行ではなく目標そのものを転記するため）と、
**AC を `- [x]` にする前**（*spec 再アンカー*。出来上がった振る舞いを spec 該当節ともう一度
突き合わせる）です。テストが緑でも、それは転記された分しか証明していません。

覚えておくべき規則は2つ。起点の無い AC は空欄ではなく `n/a（理由）` と書くこと。起点は凍結された
仕様文書だけで、代わりに実装コードや設計文書（`docs/03_design/` 以下）を読むと red-first が閉じた
穴が開くこと（調査ノートや ADR などの背景資料は「なぜ」を知るために読んでよいが、起点にはしない）。
詳細（起点が AC 行と食い違うときの扱いを含む）は
[`.claude/skills/create-exec-plan/ac-sources.md`](.claude/skills/create-exec-plan/ac-sources.md)
を参照してください。

### テスト失敗時の判断ゲート（重要）

**実装が存在する状態で**テストが失敗したとき、**すぐにテストを修正しない**でください。

```
A) テストは仕様を正しく表現している
   → 実装にバグがある → 実装を修正する

B) 仕様が変更された・テストが古い
   → 仕様（AC-ID）に基づいてテストを修正する
   ⚠️ 実装の挙動に合わせたテスト修正は禁止（INV-T01）
```

### AC-ID によるトレーサビリティ

テストコードには対応する AC-ID を記載します。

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

---

## 7. ドキュメント作成ルール

CLAUDE.md に定義されている図・ダイアグラムの規則です。DocDD のすべてのスキルとドキュメントに適用されます。

| 状況 | ルール |
|------|--------|
| フロー・シーケンス・クラス図など | **Mermaid を優先して使用する** |
| Mermaid で表現できない図（UI スケッチ・2D レイアウト等） | AA（アスキーアート）を使用し、**直後に必ず図の説明文を添える** |

**AA の記載例:**

```
┌──────────┬──────────┐
│ ファイル名 │ タグ     │
└──────────┴──────────┘
```

上図はファイル一覧画面のレイアウト。左列にファイル名、右列に付与済みタグを表示する。
行を選択するとタグ編集パネルが右側にスライドインする。

> **なぜこのルールが必要か**: AA のみだと図の意図が伝わらずドキュメントが形骸化します。説明文を必ず添えることで、コードを読まない人（AI を含む）でも意図を理解できます。

---

## 8. トラブルシューティング

### Q: 仕様ゲートが誤検知して、ドキュメント操作もブロックされる

**原因**: `spec-gate.py` の正規表現がドキュメント編集の指示にマッチしている。

**対処**: `spec-gate.py` の `DOC_ONLY_PATTERNS` に除外パターンを追加するか、CLAUDE.md の例外処理を使って `exec-plans/.spec-override` を作成します。

```bash
# 一時的に仕様ゲートをスキップ
touch exec-plans/.spec-override
# 作業完了後に削除
rm exec-plans/.spec-override
```

---

### Q: `/start-feature` が「`invariants.md` が存在しません」と言う

**原因**: Phase 1 のドキュメント生成が完了していない。

**対処**:
- 新規プロジェクトなら `/init-project` を先に実行する
- 既存プロジェクトなら `docs/04_implementation/invariants.md` を手動作成する

```markdown
---
status: active
tracks:
  - src/**
---

# 不変条件

## INV-T01: テスト修正ルール
テストを修正する場合は、対応する AC-ID を必ず確認すること。
実装の挙動に合わせたテスト修正は禁止。

## INV-T02: red-first ルール
テストの期待値は、それを満たす実装より先に AC（およびプランの `## Sources` が指す起点）から
起草し、赤を観測してから凍結すること。
赤の観測は exec-plan の Decision Log に記録する。
```

---

### Q: `check-doc-freshness` が何も検出しない

**原因**: ドキュメントに `tracks:` フィールドが設定されていない。

**対処**: 各ドキュメントのフロントマターに `tracks:` を追加します。

---

### Q: 既存の `exec-plans/` がなくて `/pre-pr` がエラーになる

**原因**: `exec-plans/active/` ディレクトリが存在しない。

**対処**: `/create-exec-plan` を実行するとディレクトリが自動作成されます。手動で作成しても構いません。

```bash
mkdir -p exec-plans/active exec-plans/completed
```

---

### Q: チームで導入する場合、誰が何をすればよいか

| 作業 | 担当 | タイミング |
|------|------|-----------|
| `.claude/` と `CLAUDE.md` のコピー | リポジトリ管理者 | 導入時（1 回） |
| `/init-project` の実行とドキュメント生成 | リポジトリ管理者 | 導入時（1 回） |
| `python3` が使えることの確認 | 各開発者 | 初回セットアップ時 |
| 日常の `/create-requirements` → `/create-exec-plan` → `/pre-pr` フロー | 各開発者 | 機能実装のたびに |

---

## まとめ

| ケース | 手順 |
|--------|------|
| 新規プロジェクト | `.claude/` コピー → `CLAUDE.md` コピー → `/init-project` |
| 既存プロジェクト（ドキュメント少） | `.claude/` コピー → `CLAUDE.md` コピー → `CONTEXT.md` と `invariants.md` を手動作成 → スキルを使い始める |
| 既存プロジェクト（独自構造が確立） | `.claude/` コピー → スキルのパスを独自構造に合わせて編集 → 最小限のスキルから始める |

迷ったら **最小限セット**（`spec-gate.py` + `CLAUDE.md` + `create-exec-plan` + `pre-pr`）から始めて、必要に応じてスキルを追加していくのが安全です。`create-requirements` は要件が曖昧になりがちなチーム開発で特に効果的です。
