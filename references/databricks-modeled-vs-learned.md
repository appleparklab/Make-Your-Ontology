# Databricks Genie Ontology Playbook (Modeled vs. Learned & OntoRank)

Databricks Genie Ontology（Unity Catalog基盤）の公開設計論から蒸留した、**「人間の公式定義と現場の暗黙知を衝突させずに共存・自動成長させる仕組み」**。
`make-your-ontology` の `harvest`（チャット・資料からの吸収）と `certify`（公式化）の運用ルールとして参照する。

---

## 1. 二層知識モデル（Modeled Knowledge × Learned Knowledge）

オントロジーを「1枚の完璧な静的ファイル」として作ろうとすると必ず保守で破綻する。必ず**2つの層**に分けて管理する。

### A. Modeled Knowledge（`certified/` — 人間が統制する真実の源）
- **Metric Views**: 全社で統一されたKPIの計算式・ディメンション・除外条件。
- **Domains**: 部門・業務境界（例：Finance, Sales, SRE）。同じ単語でもドメインごとに意味が異なる場合の文脈境界。
- **Pages**: 業務ルール・ポリシー・用語の背景を人間が明文化した公式定義ページ。
- **Certification**: 信頼できる正規アセットに付与する公式認定メタデータ（`certified_by`, `certified_at`）。

### B. Learned Knowledge（`learned/` — 現場の活動から自動抽出する学習層）
- **Ontology Snippets**: 日々のSQL履歴（dbt含む）、ダッシュボード、Notebook、議事録、業務チャットから自動抽出された計算ロジック・例外ルール・暗黙の結合条件・通称。
- 現場の変化に追従して自動更新されるが、**あくまで「候補（Candidate）」扱い**。

---

## 2. 簡易 OntoRank（信頼度・権威スコアリング）

`learned/candidates.yaml` にスニペットを蓄積する際、単なるメモの羅列にせず、以下の4軸で優先度（`confidence` / 権威スコア）を評価する：

1. **Source Pedigree（出処の信頼性）**: 本番クエリ・公式規程・決裁記録 ＞ 議事録 ＞ 雑談チャット
2. **Frequency（出現頻度）**: 複数の会議・複数のファイル・複数回繰り返し登場するルールほど高スコア
3. **Freshness（鮮度）**: 古い議論より直近の決定を優先（古い候補は棚卸し対象）
4. **Creator Expertise（発言者・作成者の専門性）**: 該当ドメインの責任者（例：経理責任者の売上定義）の発言を高評価

---

## 3. 絶対ルール：矛盾解決の優先順位（Authority Precedence）

1. **Modeled Knowledge (`certified/`) は常に Learned Knowledge (`learned/`) に勝つ。**
2. `harvest` 中に既存の `certified/` と矛盾する発言・資料を発見した場合：
   - **絶対に `certified/` を自動上書きしない。**
   - `learned/candidates.yaml` に `conflict_with: <certified_id>` を付けて記録し、「公式定義と矛盾する新しい運用が見つかりました。公式定義を更新しますか？」と人間にエスカレーションする。
3. 同じドメイン内で用語が衝突する場合は、`Domains`（業務領域タグ）を付与してスコープを明示的に分離する。
