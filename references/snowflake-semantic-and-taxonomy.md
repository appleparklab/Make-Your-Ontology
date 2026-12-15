# Snowflake Semantic Views & Formal Ontology Playbook

Snowflake の公式 Semantic Views / Cortex Analyst Semantic Model Specification / Semantic View Autopilot / 形式オントロジー（SKOS・OWL）統合パターンから蒸留した設計基準。
`make-your-ontology` で指標（Metrics）・属性（Dimensions/Facts）・結合（Relationships）・同義語・階層・検証済み事例を設計する際に必ず参照する。

---

## 1. 5層アーキテクチャ（物理データと意味層の分離）

オントロジーと物理テーブルを混ぜず、以下の5層で役割を分離する：

1. **Layer 1: Physical Data** — 生テーブル・DWH・CSV・SaaSマスタ
2. **Layer 2: Ontology Metadata (SKOS / OWL)** — 業界標準や自社固有の階層タクソノミ・同義語・論理制約
3. **Layer 3: Abstract & Dynamic Views** — 物理的な複雑さ（複雑なJOIN・型変換・除外フィルタ）を吸収する中間ビュー
4. **Layer 4: Semantic Views / Models** — 統制された論理テーブル・Dimensions・Facts・Metrics・Relationships・Verified Queries
5. **Layer 5: Agent / Orchestration Layer** — 自然言語の質問を受け、意味層を参照して正確なSQL・判断へルーティングするエージェント

---

## 2. Semantic Model の6大要素（厳密な役割分離）

Snowflake の公式仕様にならい、データ項目を必ず以下の6種類に分類して定義する。これらを混同するとAIが二重集計や誤ったGROUP BYを起こす。

1. **`tables` (`base_table`)**: 物理テーブル／シートに紐づく論理ビジネスエンティティ。
2. **`dimensions`**: フィルタリング・グルーピングに使うカテゴリ属性（例：`customer_segment`, `region`, `status`）。必ず `synonyms`（表記揺れ）と `unique` を明記。
3. **`time_dimensions`**: 時系列分析の軸となる日付・時刻カラム（例：`order_date`, `contract_start_date`）。会計年度やタイムゾーンの基準もここに書く。
4. **`facts`**: **未集計（行レベル）の数値項目**（例：明細金額 `line_amount`、数量 `quantity`）。Metrics の材料になる構成要素。
5. **`metrics`**: **集計済みの公式ビジネス指標**（例：`SUM(line_amount)`, `COUNT(DISTINCT customer_id)`）。除外条件（テストアカウント除外・キャンセル除外等）を必ず式またはフィルタに埋め込む。
6. **`relationships`**: 論理テーブル間の明示的な結合パス（`left_table`, `right_table`, `join_type`, `relationship_columns`）。AIに結合キーを推測させない。

---

## 3. Verified Queries（検証済み事例）による精度ブートストラップ

- 業務で頻出する自然言語の質問と、それに対する**人間が検証・承認済みの正解SQL／判断ロジック**を `verified_queries`（`verified_examples/examples.yaml`）として必ずペアで蓄積する。
- 必須メタデータ：`question`, `sql`（または `expected_logic`）, `verified_by`, `verified_at`。
- 複雑な計算や例外ルールは、抽象的な説明文を長く書くより **Verified Queries を3〜5個置く方がAIの精度が劇的に上がる**。

---

## 4. 階層タクソノミと論理制約（SKOS & OWL の軽量活用）

フラットなテーブル定義だけでは表現できない「親カテゴリ → 子カテゴリの自動展開」や「規制・コンプライアンス上の包含関係」を扱うルール：

- **SKOS パターン（用語集・同義語・階層）**:
  - `prefLabel`（正規名称）：社内標準の呼び方（1つだけ）
  - `altLabel`（同義語・通称）：現場の揺らぎ表現（複数可）
  - `broader` / `narrower`（上位・下位階層）：例「フットウェア（上位）」を聞かれたら「ランニングシューズ」「スニーカー」（下位）を自動展開して集計する。
- **OWL パターン（厳密なクラス制約・業務ルール）**:
  - 規制・法務・会計など厳密な分類が必要な領域は、クラス定義と必須条件を明文化し、エージェントがルックアップできるフラットなテーブル／YAMLに展開しておく。

---

## 5. Autopilot 生成とドリフト防止のベストプラクティス

1. **生テーブルだけで自動生成させない（Trusted Context でシードする）**
   - スキーマだけ読ませるとAIはビジネス意味を推測で捏造する。必ず **過去の検証済みSQL履歴・既存BI定義・社内規程・業務チャット** を種（シード）として同時に読み込ませる。
2. **Human-in-the-Loop Gate を必須にする**
   - 自動生成したドラフトはステージング扱いとし、データスチュワード／責任者の承認を経て初めて本番（`certified/`）に昇格させる。
3. **指標の断片化（Metric Fragmentation）を防ぐ**
   - 部署ごとに別々の「売上」「アクティブ顧客」オントロジーを作らない。全社共通の正規定義を1つ持ち、部署ごとの差分は **フィルタ条件（Filtered View / Segment）** として表現する。
4. **Git / CI 連携でドリフト（陳腐化）を防ぐ**
   - 物理スキーマや業務規程が変わったタイミングで差分を検知し、オントロジーとテストケース（`eval/`）を同時に更新する。
