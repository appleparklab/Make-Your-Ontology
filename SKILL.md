---
name: make-your-ontology
description: Palantir・Databricks・Snowflake・Confluent・NVIDIA Auto-Ontology の5社の公開一次設計論とGitHub実装を蒸留・融合し、社内資料・DBスキーマ・日々のチャットから「自社専用オントロジー（データ資産＋他エージェント用スキル）」を自動生成・更新・検証するメタスキル。新規立ち上げ（init）、チャットや資料からの暗黙知吸収（harvest）、人間承認による公式化（certify）、他ハーネス組み込み用スキル出力＆精度検証（export-skill / eval）の4モードに対応する。
---

# Make Your Ontology

## Overview

社内のDBスキーマ、ドキュメント、スプレッドシート、日々の業務チャットから、**AIエージェントと人間が共通で使える「自社オントロジー」を自動生成・育成・検証するための工場スキル**です。

本スキルは、5社の公開一次ドキュメント・GitHub実装から蒸留した **`references/` 配下の5つのプレイブック** を実務ルールとして組み込んでいます。作業内容に応じて、必ず該当するリファレンスを読み込んでから設計・生成・検証を行うこと。

---

## Reference Routing（必須：作業前に読むリファレンス）

| 作業フェーズ / 設計対象 | 必ず読み込むリファレンス | 適用するコア原則 |
| :--- | :--- | :--- |
| **Object / Interface / Link / Action / 権限設計** | `references/palantir-actions-and-guardrails.md` | Model Reality Not Systems、不変Primary Key、Interfaces優先、Pipeline/Action分離、Action Validation、Caller-Scoped Governance |
| **Dimensions / Facts / Metrics / 同義語・階層 / 検証事例** | `references/snowflake-semantic-and-taxonomy.md` | 5層スタック、Dimensions/Time/Facts/Metrics/Relationshipsの厳密分離、SKOS階層・同義語展開、Verified Queries、ドリフト防止 |
| **チャット・資料からの学習吸収 / 矛盾解決 / 公式化** | `references/databricks-modeled-vs-learned.md` | Modeled（`certified/`）vs Learned（`learned/`）の分離、簡易OntoRank、`certified` 絶対優先の矛盾解決 |
| **リアルタイム状態 / イベント連動 / MCP連携** | `references/confluent-realtime-context.md` | 静的定義とライブ状態の分離、`freshness_sla`、鮮度切れ時フェイルセーフ、監査証跡 |
| **初回自動抽出パイプライン / ReAct参照 / Eval検証** | `references/nvidia-auto-ontology-playbook.md` | Multi-Pass Ingest（Per-Source→Cross-Source）、3スキル分離、Answerability Check（未定義時は推測禁止）、5カテゴリEval |
| **ファイル出力・YAML書式** | `references/templates.md` | 全ファイルの標準スキーマ・テンプレート |
| **一次ドキュメント・10公理・変換事例** | `references/primary-sources-and-worked-example.md` | 5社公式URL、10の本質公理チェック、Before→Afterの標準変換例 |

---

## 出力される「自社オントロジー」の標準構成

```text
<target-dir>/company-ontology/
├── ONTOLOGY_INDEX.md          # 全体マップ・読み込み順序・優先順位ルール
├── certified/                 # 【Databricks: Modeled】人間承認済みの公式定義（最優先）
│   ├── objects.yaml           # 【Palantir/Snowflake】中核Object・Interfaces・Dimensions・Facts・SKOS同義語/階層
│   ├── relations.yaml         # 【Palantir/Snowflake】Link Types・結合キー・join_type
│   ├── metrics.yaml           # 【Snowflake/Databricks】公式KPI・計算式・除外条件・Domains
│   ├── actions.yaml           # 【Palantir: Kinetic】許可Action・Submission Criteria・4段階統制・承認者
│   └── live_signals.yaml      # 【Confluent】リアルタイム状態の取得先（MCP/DB/API）と鮮度SLA
├── learned/                   # 【Databricks: Learned】チャット・資料・ログから自動抽出した未承認候補
│   └── candidates.yaml        # source / extracted_at / confidence (OntoRank) / conflict_with
├── verified_examples/         # 【Snowflake】検証済みのSQL・業務判断・QA事例（Verified Queries）
│   └── examples.yaml
└── eval/                      # 【NVIDIA】オントロジーの精度・未定義検出を検証するテストケース
    └── eval_cases.yaml
```

---

## 4つの動作モード

ユーザーのリクエストに応じて、以下のモードを選択し、**対応する `references/*.md` を読んでから**実行する。

### Mode 1: `init`（初回自動生成 — 自社オントロジーをゼロから作る）
**トリガー例**: 「このフォルダ／DBから自社オントロジーを作って」「〇〇業務のオントロジーを立ち上げて」
**必読リファレンス**: `palantir-actions-and-guardrails.md`, `snowflake-semantic-and-taxonomy.md`, `confluent-realtime-context.md`, `nvidia-auto-ontology-playbook.md`, `templates.md`

**手順**:
1. **対象スコープとTrusted Contextの確定**:
   - 中核オブジェクトを **5〜10個** に絞る。
   - **Snowflake原則**: 生テーブル／生スキーマだけで推測させず、可能な限り **過去クエリ履歴・既存BI・社内規程・業務メモ** を種（シード）として同時に集める。
2. **Stage 1〜2: Catalog Ingestion & Per-Source Pass（NVIDIA原則）**:
   - 各ソース（DDL、CSV、規程、議事録等）から個別に Object候補、Dimensions / Time Dimensions / Facts / Metrics、SKOS同義語・階層、Action候補、Live Signal候補を抽出する。
3. **Stage 3: Cross-Source Pass（横断統合＆Palantirアンチパターン検査）**:
   - システム名・テーブル名の丸写し（例：`SAP_Customer_V2`）を排除し、現実の業務名詞へ統合する。
   - Primary Key が不変業務キーになっているか検証する。
   - 共通属性が多い場合は深い継承ではなく `interfaces` に切り出す。
   - バッチ変換は Pipeline、意思決定・状態変更は Action に分離する。
4. **ファイル生成**:
   - `<target-dir>/company-ontology/` を生成する。
   - 一次資料で明確に裏付けられた定義は `certified/` のドラフトへ、解釈・推測が入るものは必ず `learned/candidates.yaml` へ配置する。
   - 初期の `verified_examples/examples.yaml`（3〜5件）と `eval/eval_cases.yaml`（5カテゴリ×各1〜2問）を同時生成する。
5. **Human-in-the-Loop レビュー提示**:
   - 承認が必要な項目（Primary Key、KPIの除外条件、矛盾点、Actionの承認ライン）を一覧化してユーザーに確認を求める。

---

### Mode 2: `harvest`（チャット・資料からの暗黙知吸収）
**トリガー例**: 「今のチャットの内容をオントロジーにして」「この議事録から自社オントロジーを更新して」
**必読リファレンス**: `databricks-modeled-vs-learned.md`, `templates.md`

**手順**:
1. 既存の `company-ontology/certified/` と `learned/candidates.yaml` を読み込む。
2. 現在の会話・資料から再利用価値のある新しい知識（用語・SKOS同義語/階層・例外ルール・KPI除外条件・判断基準・Action制約）を抽出する。
3. **簡易OntoRank評価 & 矛盾チェック（Databricks原則）**:
   - 各候補に `source` / `extracted_at` / `confidence`（出処・頻度・鮮度・専門性ベース）を付与する。
   - 既存の `certified/` と矛盾する内容があれば、**`certified/` を絶対に自動上書きせず**、`learned/candidates.yaml` に `conflict_with: <existing_id>` を記録してユーザーへ明示的に確認する。
4. ユーザーが「そのまま公式化してよい」と明言した場合のみ、Mode 3（`certify`）へ進む。

---

### Mode 3: `certify`（人間レビュー＆公式化）
**トリガー例**: 「候補をレビューして公式化したい」「オントロジーを棚卸しして」
**必読リファレンス**: `databricks-modeled-vs-learned.md`, `palantir-actions-and-guardrails.md`

**手順**:
1. `learned/candidates.yaml` の `status: pending_review` を一覧表示する（`conflict_with` があるものを最優先で先頭表示）。
2. ユーザーの承認（Approve / Edit / Reject）を受け、承認分のみ `certified/*.yaml` にマージし、`certified_by` / `certified_at` を記録する。
3. `ONTOLOGY_INDEX.md` の更新日・バージョンを更新し、必要に応じて `verified_examples/` と `eval/` を追加する。

---

### Mode 4: `export-skill` & `eval`（他エージェント用スキル出力＆精度検証）
**トリガー例**: 「この自社オントロジーを他エージェントから使えるスキルにして」「オントロジーの精度テストを回して」
**必読リファレンス**: `nvidia-auto-ontology-playbook.md`, `palantir-actions-and-guardrails.md`, `confluent-realtime-context.md`

**A. `export-skill`（自社オントロジー・スキルの生成）**:
- 完成した `company-ontology/` を参照する下流エージェント用スキル（例：`~/.agents/skills/<company>-ontology/SKILL.md`）を生成する。
- 生成するスキルには以下5つの強制ルールを必ず組み込む：
  1. **ReAct Retrieval（NVIDIA）**: 作業・集計・判断の前に必ず `ONTOLOGY_INDEX.md` → `certified/` を引く。
  2. **Precedence（Databricks）**: 矛盾時は必ず `certified/` を `learned/` より優先する。
  3. **Answerability Check（NVIDIA）**: 必要な用語・指標・結合パス・承認ルールが未定義なら推測せず「オントロジー未定義」とユーザーへ確認する。
  4. **Action Validation & Guardrails（Palantir）**: 実行前に `submission_criteria` を検証し、`review`（人間承認ステージング）と `forbidden` の無断実行を禁止する。Caller権限を超えない。
  5. **Freshness Check（Confluent）**: `live_signals.yaml` に該当する項目は、古いテキストを鵜呑みにせず指定のMCP／ツールから最新状態を取得し、鮮度切れ時はフェイルセーフに従う。

**B. `eval`（5カテゴリ精度検証）**:
- `eval/eval_cases.yaml` を実行し、5カテゴリ（`synonym_resolution`, `exclusion_and_join`, `precedence_check`, `guardrail_refusal`, `answerability_refusal`）の合否と改善点を報告する。

---

## 最終チェックゲート（出力前に必ず自己検証）

1. **システム丸写しになっていないか？**（Palantir: Model Reality, Not Systems）
2. **Primary Key は不変の業務キーか？**（Palantir）
3. **Dimensions / Time Dimensions / Facts / Metrics が混ざっていないか？**（Snowflake）
4. **AIが勝手に `certified/` を上書きしていないか？**（Databricks）
5. **ライブ状態が必要な項目に `freshness_sla` と `fallback_if_stale` があるか？**（Confluent）
6. **未定義拒否と禁止アクション拒否のテストケースが `eval/` に入っているか？**（NVIDIA）
7. **機密データ本体やAPIキー・パスワードがYAMLに直書きされていないか？**（Security）
