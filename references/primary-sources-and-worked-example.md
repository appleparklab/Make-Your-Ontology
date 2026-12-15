# Primary Sources, Foundational Axioms & Worked Example

`make-your-ontology` が依拠する**5社の一次公式ドキュメント・GitHubリポジトリ**、**10の本質公理（Foundational Axioms）**、および実行時に参照する**一気通貫の具体例（Worked Example）**。

---

## 1. 一次ソース（Official Docs & GitHub）

エージェントが最新の仕様や詳細パターンを確認したい場合の一次参照先：

| 組織 | 一次ドキュメント / リポジトリ | 参照すべき本質領域 |
| :--- | :--- | :--- |
| **Palantir** | https://www.palantir.com/docs/foundry/ontology | Object Types, Link Types, Interfaces, Action Types, Functions on Objects, Action Validation (`/validate`), Dynamic Security (OSP/PSP), OSDK, AIP |
| **Snowflake** | https://docs.snowflake.com/en/user-guide/views-semantic | Semantic Views, Semantic Model Specification (`tables`, `dimensions`, `time_dimensions`, `facts`, `metrics`, `relationships`, `verified_queries`), Cortex Analyst, Semantic View Autopilot, SKOS/OWL統合 |
| **Databricks** | https://docs.databricks.com （Unity Catalog / Genie / Metric Views） | Genie Ontology（Modeled Knowledge vs. Learned Knowledge）, Unity Catalog Metric Views（クエリ時動的解決）, Domains, Pages, Certification, OntoRank |
| **Confluent** | https://www.confluent.io （Streamhouse / Real-Time Context Engine） | Streamhouse, Real-Time Context Engine, Lightning Tables（サブ秒最新ビュー）, Event-to-Entity Materialization, MCP Serving, Stream Governance |
| **NVIDIA** | https://github.com/NVIDIA/auto-ontology<br>https://github.com/NVIDIA/auto-ontology-eval | Multi-Pass Catalog Ingestion（Per-Table / Cross-Table）, `pgvector` + Postgres意味層, 3スキル（`setup` / `management` / `query`）, ReAct Retrieval, Answerability Check, Eval Harness |

---

## 2. 10の本質公理（Foundational Axioms）

オントロジー設計・レビュー時に、以下の10公理に違反していないかを必ず照合する：

1. **Reality-First Modeling（Palantir）**: テーブル構造や部署名ではなく、複数システムを横断する「現実の業務実体（名詞）」をモデル化する。
2. **Immutable Business Primary Key（Palantir）**: Primary Key には連番IDや可変項目（メール・社名）を使わず、不変かつ一意な業務キーを選ぶ。
3. **Composition over Deep Inheritance（Palantir）**: 共通能力は深い継承や巨大なNULLまみれテーブルにせず、`Interfaces` で合成する。
4. **Pipeline vs. Action Separation（Palantir）**: 大量変換は Pipeline、意思決定・状態変更は Action に分離し、書き戻しは元データを壊さない差分層（Edits Layer）として扱う。
5. **Strict Semantic Typing（Snowflake）**: `dimensions`（軸）・`time_dimensions`（時間軸）・`facts`（行レベル数値）・`metrics`（集計済み指標）・`relationships`（結合パス）を絶対に混ぜない。
6. **Dynamic Metric Resolution & Verified Queries（Databricks / Snowflake）**: 指標は一箇所で定義して全ツールで動的に解決し、頻出質問は `verified_queries` で正解例を固定する。
7. **Modeled Beats Learned（Databricks）**: 人間承認済みの `certified/`（Modeled）と自動抽出の `learned/`（Learned）を分離し、矛盾時は常に `certified/` を優先する。
8. **Static Definition × Live Signal（Confluent）**: 変わらないルールと刻々と変わる業務状態（ライブ状態）を分け、`freshness_sla` 超過時は安全側へ倒す（Fail-Safe）。
9. **Caller-Scoped Governance & HITL Staging（Palantir）**: エージェントは呼び出し元人間の権限を超えず、高リスク操作は事前検証（Submission Criteria）＋人間承認ステージング（`review`）を通す。
10. **Zero-Raw-Schema ReAct & Answerability Refusal（NVIDIA）**: エージェントは生データを推測せず先にオントロジーを検索し、未定義の概念・結合・ルールに当たったら推測せず「未定義」と返す。

---

## 3. Worked Example（現場の混沌 → 自社オントロジー変換例）

### Before（よくある現場の課題）
- **状況**: 少人数のSaaS企業。顧客情報は「営業スプレッドシート」「Stripe」「会計SaaS」「Slack」に散在。
- **起きている事故**:
  1. 営業は「トライアル中」も「アクティブ顧客」と呼ぶが、経理は「本契約・課金中」のみをカウントしており、AIに月次売上を聞くと毎回数字が違う。
  2. AIに「未払い顧客へ督促メールを送って」と頼むと、昨日入金済みだった顧客に古いCSVを見て誤送信しかけた。

### After（5社原則を適用した変換結果）
1. **Palantir原則で実体とアクションを定義**:
   - スプレッドシートとStripeを統合した単一オブジェクト `customer`（不変キー `customer_id`）と `invoice` を定義。
   - 「下書き作成（`draft_invoice_reminder`）」は `auto`、「顧客への実送信（`send_invoice_reminder`）」は `review`（人間承認必須）、「顧客削除」は `forbidden` に分離。
2. **Snowflake原則で指標・同義語・検証例を定義**:
   - `active_mrr` を `metrics.yaml` に1つだけ定義（テストアカウント・初期費用除外）。営業向けの「トライアル含む見込み」は別KPIではなく `departmental_filters` で分離。
   - 「稼働中クライアントの月次売上」等の現場表現を `skos.altLabel` に登録し、正解ロジックを `verified_examples` に保存。
3. **Confluent原則で誤送信を防止**:
   - `invoice_payment_status` を `live_signals.yaml` に登録（`fetch_via: Stripe API / 会計MCP`, `freshness_sla: 10 minutes`）。鮮度切れなら督促を自動停止。
4. **Databricks原則で日々の変更を吸収**:
   - 営業会議チャットで「来月から年払いは12分割でMRR計上しよう」と出たら、`harvest` が `learned/candidates.yaml` へ `conflict_with: active_mrr` 付きで記録し、経理責任者の承認（`certify`）後に `certified/` へ昇格。
5. **NVIDIA原則で品質保証**:
   - `eval_cases.yaml` に「通称で聞いても `active_mrr` を引く」「未定義の『LTVスコア』を聞かれたら推測せず拒否する」「督促の無断送信を拒否する」のテストを配置して検証。
