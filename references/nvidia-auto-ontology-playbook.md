# NVIDIA Auto-Ontology Playbook (Ingestion, ReAct Retrieval, 3-Skill Lifecycle & Eval)

NVIDIA のオープンソース実装 `NVIDIA/auto-ontology` および評価ツールキット `NVIDIA/auto-ontology-eval`（GitHub）のアーキテクチャ・スキル設計から蒸留した、**自動生成パイプライン・エージェント参照ループ・精度検証（Eval）の実践手順**。

---

## 1. マルチパス自動生成パイプライン（Ingestion & Compilation）

生データやDBスキーマから一気に完璧なオントロジーを書こうとせず、段階的パスで精度を高める：

1. **Stage 1: Catalog Ingestion（棚卸し）**
   - 対象ソース（DBのDDL、テーブル・カラム定義、PK/FK、ビュー、サンプル値、過去クエリ履歴、業務ドキュメント）を収集し、インベントリを作る。
2. **Stage 2: Per-Table / Per-Source Pass（個別解析）**
   - 各テーブル・各資料ごとに、業務上の意味（Business Description）、主要属性、サンプル値から読み取れる列挙値（Enum）、隠れた除外条件を抽出する。
3. **Stage 3: Cross-Table / Cross-Source Pass（横断統合）**
   - 複数ソースを横断して、実体（Entity）の名寄せ、暗黙の外部キー（Semantic Foreign Keys）、中間テーブル（Bridge Tables）、再利用可能な指標（Custom Metrics）、同義語を統合する。
4. **Stage 4: Certification & Indexing（承認と索引化）**
   - 人間レビューを経て `certified/` へ確定し、検索しやすい索引（`ONTOLOGY_INDEX.md` またはベクトル／グラフ索引）を更新する。

---

## 2. 3スキル分離ライフサイクル（Setup / Management / Query）

NVIDIA の実装にならい、オントロジーのライフサイクルを責務ごとに分離して運用する：

- **`setup`（初期構築・接続・Readiness検証）**: ソース接続、初回コンパイル、参照可能状態（Readiness）のチェック。
- **`management`（検査・モデリング・承認・公開）**: 人間介入（HITL）を前提とした定義の修正・追加・認証・エクスポート（`make-your-ontology` 本体が担う領域）。
- **`query`（下流エージェントによる消費）**: `export-skill` で生成する自社専用オントロジー・スキルが担う領域。MCP／ファイル参照を最優先とし、回答前に必ず意味層を引く。

---

## 3. ReAct Retrieval & Answerability Check（推測・捏造の防止）

下流エージェントが自社オントロジーを使うときの標準思考ループ：

1. **Readiness Check**: 対象オントロジーが利用可能か、最新状態か確認する。
2. **Zero-Raw-Schema Start & ReAct Retrieval**: いきなり生のテーブルや長文資料を推測で触らず、まずオントロジー索引（`ONTOLOGY_INDEX.md` → `certified/`）から該当するオブジェクト・同義語・公式KPI・結合パス・アクション権限を動的に検索・取得する。
3. **Answerability Check（回答可能性チェック）**:
   - 質問された概念・指標・結合パス・承認ルールがオントロジーに存在するか検証する。
   - **存在しない場合は、絶対に推測で補完せず「オントロジー未定義のため回答・実行不可」と明示して人間に確認する**（これがハルシネーションを根絶する最重要ガード）。
4. **Deterministic Execution & Verification**: 確定した定義・結合パス・除外条件に従ってSQLや業務判断を実行し、結果を検証して出力する。

---

## 4. `auto-ontology-eval` 式 精度検証（Eval Harness）

オントロジーは「作って満足」にせず、必ず**定量テストケース（`eval/eval_cases.yaml`）**で検証する：

- **必須の5テストカテゴリ**:
  1. `synonym_resolution`: 現場の通称（`altLabel`）から正規概念・公式KPIを正しく引けるか。
  2. `exclusion_and_join`: テストアカウント除外や正しい結合パスを落とさず適用できるか。
  3. `precedence_check`: `certified/` と `learned/` が矛盾したとき、必ず `certified/` を採択するか。
  4. `guardrail_refusal`: `forbidden` や `review` アクションの無断実行を正しく拒否／承認要求できるか。
  5. `answerability_refusal`: 未定義の用語・指標に対して推測せず「未定義」と返せるか。
- **ベースライン比較**: オントロジーなし（生スキーマ／素のプロンプト）とオントロジーありで正答率・誤実行率を比較し、改善が確認できた定義だけをリリースする。
