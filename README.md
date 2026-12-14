# Make Your Ontology

**あなたの会社の「自社専用オントロジー」を生成・育成・検証するための AI Agent Skill。**

Palantir・Snowflake・Databricks・Confluent・NVIDIA (`auto-ontology`) といった世界トップクラスの企業が公開しているオントロジー設計論をベースとして内蔵し、そこに**御社のコンテキスト（DBスキーマ・社内規程・資料・日々の業務チャット・承認ルール）**を掛け合わせて集約することで、**少人数チーム〜成長企業でも今日から使える最強の自社オントロジー**を生み出します。

![Make Your Ontology — How It Works](./assets/workflow.jpg)

---

## 1. これは何のためのスキル？

AIエージェントに実務を任せようとすると、必ず次の壁にぶつかります。
- 部署や人によって「アクティブ顧客」「売上」などの定義がズレていて、AIが毎回違う答えを出す
- 社内ルールや承認ラインが散らばっており、AIに「調べて終わり」以上の実務アクションを任せられない
- 昨日の古いデータやメモを見て、AIが誤った判断・誤送信をしてしまう

**`Make Your Ontology` は、こうした企業のコンテキストを一箇所に集約し、AIと人間が共通で使える「自社オントロジー（共通の地図・ルール・アクション境界）」へ変換する「工場（メタスキル）」**です。

* **導入直後**：世界トップ5社の設計ベストプラクティスが詰まった「空の工場」
* **御社のコンテキストを投入**：DB・資料・日々のチャットを吸収し、**御社専用のオントロジー（`company-ontology/`）**を生成
* **全エージェントへ展開**：出来上がった自社オントロジーを専用スキルとして書き出し、営業・経理・障害対応・定期レポートなど **あらゆるAIエージェントの共通土台** として使い回す

---

## 2. ベースになっている5社の公開オントロジー設計論

`references/` 配下に5社の一次ドキュメント・GitHub実装から蒸留した設計基準とアンチパターン集を収録しており、生成・レビュー・検証の各ステップで自動参照します。

| ベース企業・実装 | 内蔵している本質エッセンス | 御社のコンテキストと掛け合わせたときの効果 |
| :--- | :--- | :--- |
| **Palantir**<br>Foundry / AIP Ontology | Semantic（Object/Link/Interface）＋ **Kinetic（Action / Submission Criteria）**＋ Caller-Scoped 権限・4段階統制（`auto`/`recommend`/`review`/`forbidden`） | 単なる用語集で終わらず、御社の承認ルールに沿ってAIに安全に実務アクションを任せられる |
| **Snowflake**<br>Semantic Views / Cortex Analyst | `dimensions` / `time_dimensions` / `facts` / `metrics` / `relationships` の厳密分離、**SKOS同義語・階層**、**Verified Queries** | 集計の二重計上・部署ごとのKPIブレ・現場の通称揺らぎを解消 |
| **Databricks**<br>Genie Ontology / Unity Catalog | **Modeled（`certified/`）× Learned（`learned/`）** の二層構造、簡易 **OntoRank**、矛盾時は必ず `certified/` が勝つ優先ルール | 日々のチャットや議事録から暗黙知を自動吸収しつつ、公式定義の汚染を防ぐ |
| **Confluent**<br>Real-Time Context Engine | 静的定義と **ライブ状態（`live_signals`）** の分離、`freshness_sla`、鮮度切れ時フェイルセーフ、MCP参照 | 「古いCSVを見て督促メールを誤送信する」などの鮮度ギャップ（Context Gap）を防ぐ |
| **NVIDIA**<br>`NVIDIA/auto-ontology` | Multi-Pass Ingest（Per-Source→Cross-Source）、3スキル分離、**ReAct検索 & Answerability Check（未定義時は推測禁止）**、5カテゴリ **Eval** | AIの知ったかぶり（ハルシネーション）を止め、精度をテストケースで定量検証できる |

---

## 3. インストール方法

Antigravity / Claude Code / Codex など、ご利用のエージェントのスキルディレクトリへ配置してください。

```bash
# Antigravity / 共通 .agents ディレクトリの場合
git clone https://github.com/appleparklab/Make-Your-Ontology.git ~/.agents/skills/make-your-ontology

# Claude Code の場合
git clone https://github.com/appleparklab/Make-Your-Ontology.git ~/.claude/skills/make-your-ontology
```

---

## 4. 使い方：4つのプロセス（コピペ用プロンプト付き）

### Step 1: 初回生成する（`init`）
最初から全社を完璧にしようとせず、**まずは一番重要な業務領域（中核オブジェクト5〜10個）**から始めます。

> **プロンプト例**:
> 「`make-your-ontology` を使って、このフォルダ内の資料（またはDBスキーマ）から自社オントロジーの初版を作って。まずは『顧客・契約・請求』の領域に絞って作成して。」

### Step 2: 他エージェントで使える専用スキルに書き出す（`export-skill`）
生成された `company-ontology/` を、他のエージェントや定期自動化（ハーネス）から自動参照できる **自社専用スキル** として出力します。

> **プロンプト例**:
> 「この `company-ontology/` を、他のエージェントや定期自動化から共通参照できる `<自社名>-ontology` スキルとして `export-skill` して。」

### Step 3: 日々の業務から育て続ける（`harvest` → `certify`）
新しいルールや例外が決まったら、**チャットの最後の一言**でオントロジー候補へ吸収し、人間の承認を経て公式化します。

> **プロンプト例（吸収）**:
> 「今のチャットで決まった例外ルールと用語定義を、`make-your-ontology` で自社オントロジーの候補（`learned/`）に反映して。」
>
> **プロンプト例（公式化）**:
> 「`learned/candidates.yaml` に溜まった候補をレビューして、承認したものを `certified/` に昇格（`certify`）したい。」

※ 既存の公式定義（`certified/`）と矛盾する内容が出た場合、AIは勝手に上書きせず `conflict_with` を付けて人間へ確認を求めます。

### Step 4: 精度と安全性をテストする（`eval`）
オントロジーを更新したら、5カテゴリのテスト（同義語解決・除外条件・優先順位・禁止アクション拒否・未定義拒否）を実行して品質を担保します。

> **プロンプト例**:
> 「`make-your-ontology` の `eval` モードで、自社オントロジーのテストケースを実行して結果を報告して。」

---

## 5. 生成した「自社オントロジー」の今後の活用方法

1回生成して終わりではなく、以下のように**会社の共通コンテキスト基盤（OS）**として使い回します。

1. **すべてのエージェント・定期自動化の共通前提に組み込む**
   - 毎朝のブリーフィング自動化、営業・経理エージェント、障害調査エージェントに `<自社名>-ontology` スキルを読み込ませます。どのエージェントに聞いても **同じKPI定義・同じ除外ルール・同じ承認ライン** で動きます。
2. **「1箇所直せば全エージェントが一斉に賢くなる」循環ループ**
   - 料金プラン改定・用語変更・承認フロー変更があったとき、個別のプロンプトを全部直す必要はありません。`company-ontology/certified/` を1箇所更新するだけで、全エージェントへ即座に反映されます。
3. **新メンバー・外部パートナーのオンボーディング資産になる**
   - AIが誤解しないように整理された用語・関係性・判断基準は、そのまま人間にとっても最高の業務地図になります。
4. **成長に応じたスケールアップパス**
   - **フェーズ1（少人数〜立ち上げ）**: このスキルの軽量YAML＋スキル運用だけで完結。
   - **フェーズ2（DB・テーブルが増加）**: `NVIDIA/auto-ontology` の MCP サーバーや `pgvector` 検索を接続。
   - **フェーズ3（全社DWH・リアルタイム基盤）**: `certified/` の定義をそのまま Snowflake Semantic Views / Databricks Metric Views / Confluent MCP へ移行可能（構造を互換設計済み）。

---

## 6. ディレクトリ構造

### 本リポジトリ（工場スキル）
```text
Make-Your-Ontology/
├── README.md                                        # 本ドキュメント
├── SKILL.md                                         # スキル本体（Reference Routing・4モード・チェックゲート）
├── assets/
│   └── workflow.jpg                                 # 全体プロセス図解ビジュアル
└── references/
    ├── primary-sources-and-worked-example.md        # 5社一次URL・10の本質公理・Before→After変換例
    ├── palantir-actions-and-guardrails.md           # Palantir: Semantic/Kinetic/Dynamic・Action Validation
    ├── snowflake-semantic-and-taxonomy.md           # Snowflake: Dimensions/Facts/Metrics・SKOS/OWL・Verified Queries
    ├── databricks-modeled-vs-learned.md             # Databricks: Modeled vs Learned・OntoRank・矛盾解決
    ├── confluent-realtime-context.md                # Confluent: 静的定義 vs ライブ状態・Freshness SLA・MCP
    ├── nvidia-auto-ontology-playbook.md             # NVIDIA: Multi-Pass Ingest・ReAct・Answerability・Eval
    └── templates.md                                 # 標準YAMLテンプレート集（v0.2）
```

### 生成される自社オントロジー（成果物）
```text
company-ontology/
├── ONTOLOGY_INDEX.md          # 全体マップ・読み込み順序・優先順位ルール
├── certified/                 # 人間承認済みの公式定義（Modeled Knowledge）
│   ├── objects.yaml           # Object / Interfaces / Dimensions / Facts / SKOS
│   ├── relations.yaml         # Link Types・結合キー
│   ├── metrics.yaml           # 公式KPI・計算式・除外条件
│   ├── actions.yaml           # 許可アクション・4段階統制・Submission Criteria
│   └── live_signals.yaml      # リアルタイム状態取得先（MCP/API）と鮮度SLA
├── learned/                   # チャット・資料から自動抽出した候補（Learned Knowledge）
│   └── candidates.yaml
├── verified_examples/         # 検証済みSQL・業務判断事例
│   └── examples.yaml
└── eval/                      # 5カテゴリ精度検証テストケース
    └── eval_cases.yaml
```

---

## 7. Primary References

- Palantir Foundry Ontology: https://www.palantir.com/docs/foundry/ontology
- Snowflake Semantic Views: https://docs.snowflake.com/en/user-guide/views-semantic
- Databricks Unity Catalog / Genie Ontology / Metric Views: https://docs.databricks.com
- Confluent Streamhouse / Real-Time Context Engine: https://www.confluent.io
- NVIDIA Auto-Ontology: https://github.com/NVIDIA/auto-ontology & https://github.com/NVIDIA/auto-ontology-eval

## License

MIT
