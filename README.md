# Make Your Ontology

**あなたの会社の「自社専用オントロジー」を生成・育成・検証するための AI Agent Skill。**

Palantir・Snowflake・Databricks・Confluent・NVIDIA (`auto-ontology`) といった世界トップクラスの企業が公開しているオントロジー設計論をベースとして内蔵し、そこに **御社のコンテキスト（DBスキーマ・社内規程・資料・日々の業務チャット・承認ルール）** を掛け合わせて集約することで、**少人数チーム〜成長企業でも今日から使える最強の自社オントロジー** を生み出します。

![Make Your Ontology — How It Works](./assets/workflow.jpg)

---

## 1. そもそも「オントロジー」とは何か？なぜ今重要なのか？

### オントロジーとは？
AI活用・実務におけるオントロジーとは、一言でいうと **「社内のデータ・用語・関係性・判断ルール・やっていい操作（アクション）を、AIと人間が誤解しない形に翻訳した『会社の共通の地図』」** です。

### なぜ今、これほど重要なのか？
2023〜2024年は「プロンプトを工夫する（Prompt Engineering）」「社内資料を検索して渡す（RAG）」時代でした。
しかし現在、AIは「質問に答えるチャット」から **「自ら調べて判断し、実務アクションを実行するエージェント」** へ進化しています。

エージェントに実務を任せるには、単なるテキスト検索だけでは足りません。**「自社の言葉の正確な定義」「どのデータとどのデータが繋がっているか」「今この瞬間の最新状態」「どこまで自動実行してよくて、どこから人間承認か」** という構造化された文脈（Context Engineering）が不可欠です。その中核こそがオントロジーです。

---

## 2. オントロジーが「ないとどうなるか」vs「あると何が変わるか」

| 観点 | オントロジーが **ない** 状態 | オントロジーが **ある** 状態 |
| :--- | :--- | :--- |
| **数字・用語の正確さ** | 部署や人によって「アクティブ顧客」「売上」の定義がズレ、AIが毎回違う答えを出す。古いテーブルやテストデータを誤集計する | 全社共通の公式定義（`certified/`）と同義語辞書を参照するため、**誰が・どのエージェントに聞いても同じ正確な答え**が出る |
| **実務アクションの安全性** | 承認ルールや禁止事項が曖昧で、AIに「調べて下書き」以上を任せられない（または誤送信・誤操作の事故が起きる） | `auto` / `recommend` / `review` / `forbidden` の4段階と事前条件が明文化され、**事故を防ぎながら自律実行の範囲を広げられる** |
| **情報の鮮度** | 昨日のCSVや古いメモを見て「すでに入金済みの顧客に督促メールを送る」などの誤判断が起きる | 静的ルールとライブ状態（`live_signals`）を分離し、鮮度切れ時は自動停止するため、**今この瞬間の現実に基づいて判断できる** |
| **運用のラクさ・属人化** | 毎回プロンプトに前提を長文で書き直す必要があり、ルール変更のたびに全エージェントを修正する羽目になる | **自社オントロジーを1箇所更新するだけで、全エージェント・全自動化が一斉に最新ルールで動く**。キーマンの暗黙知も資産化される |
| **知ったかぶり防止** | 未定義の社内用語やルールを聞かれても、AIがそれっぽく推測（ハルシネーション）して進めてしまう | Answerability Check により、**未定義の概念は推測せず「未定義なので確認してください」と確実に止められる** |

---

## 3. なぜ今回の「5社融合リファレンス」が良いのか？

世の中には各社から優れたオントロジー基盤やツールが出ていますが、**どれか1社だけの思想では実務の現場で必ず「抜け漏れ」が出ます**。

* **Palantir だけ** → アクションと権限統制は最強だが、そのまま真似ると重厚になりやすく、SQL集計の厳密な型分離やSKOS同義語展開のノウハウが別途必要
* **Snowflake / Databricks だけ** → 「調べる・分析する（読み取り）」と公式定義の統制には強いが、「業務アクションの実行・承認境界」や「リアルタイム鮮度制御」が弱い
* **Confluent だけ** → 「今この瞬間の最新イベント」は取れるが、静的なKPI定義や業務承認ルールそのものは持たない
* **NVIDIA `auto-ontology` だけ** → DBスキーマからの自動生成・ReAct検索・Evalは優秀だが、少人数企業に多い「日々のチャット・議事録・社内規程」からの暗黙知吸収まではカバーしきれない

**`Make Your Ontology` は、これら世界トップ5社の公開一次ドキュメント・GitHub実装から「最も本質的で強い部分だけ」を蒸留し、`references/` にプレイブックとして内蔵・融合しています。**

| ベース企業・実装 | 内蔵している本質エッセンス | 御社のコンテキストと掛け合わせたときの効果 |
| :--- | :--- | :--- |
| **Palantir**<br>Foundry / AIP Ontology | Semantic（Object/Link/Interface）＋ **Kinetic（Action / Submission Criteria）**＋ Caller-Scoped 権限・4段階統制 | 単なる用語集で終わらず、御社の承認ルールに沿ってAIに安全に実務アクションを任せられる |
| **Snowflake**<br>Semantic Views / Cortex Analyst | `dimensions` / `time_dimensions` / `facts` / `metrics` / `relationships` の厳密分離、**SKOS同義語・階層**、**Verified Queries** | 集計の二重計上・部署ごとのKPIブレ・現場の通称揺らぎを解消 |
| **Databricks**<br>Genie Ontology / Unity Catalog | **Modeled（`certified/`）× Learned（`learned/`）** の二層構造、簡易 **OntoRank**、矛盾時は必ず `certified/` が勝つ優先ルール | 日々のチャットや議事録から暗黙知を自動吸収しつつ、公式定義の汚染を防ぐ |
| **Confluent**<br>Real-Time Context Engine | 静的定義と **ライブ状態（`live_signals`）** の分離、`freshness_sla`、鮮度切れ時フェイルセーフ、MCP参照 | 「古いCSVを見て督促メールを誤送信する」などの鮮度ギャップ（Context Gap）を防ぐ |
| **NVIDIA**<br>`NVIDIA/auto-ontology` | Multi-Pass Ingest（Per-Source→Cross-Source）、3スキル分離、**ReAct検索 & Answerability Check（未定義時は推測禁止）**、5カテゴリ **Eval** | AIの知ったかぶり（ハルシネーション）を止め、精度をテストケースで定量検証できる |

つまり、**「世界トップ5社の完成された設計思想（ベース）」×「御社固有のコンテキスト（DB・資料・チャット・承認ルール）」** を掛け合わせることで、大企業向けの重厚な基盤を導入しなくても、初日から実務に耐える高品質な自社オントロジーを作れるのが最大の特徴です。

---

## 4. インストール方法

Antigravity / Claude Code / Codex など、ご利用のエージェントのスキルディレクトリへ配置してください。

```bash
# Antigravity / 共通 .agents ディレクトリの場合
git clone https://github.com/appleparklab/Make-Your-Ontology.git ~/.agents/skills/make-your-ontology

# Claude Code の場合
git clone https://github.com/appleparklab/Make-Your-Ontology.git ~/.claude/skills/make-your-ontology
```

---

## 5. 使い方：4つのプロセス（コピペ用プロンプト付き）

`Make Your Ontology` 自体は **導入直後は中身が空の「工場（メタスキル）」** です。以下の4ステップで「自社オントロジー」を生み出し、育てます。

### Step 1: 初回生成する（`init`）
最初から全社を完璧にしようとせず、**まずは一番重要な業務領域（中核オブジェクト5〜10個）** から始めます。

> **プロンプト例**:
> 「`make-your-ontology` を使って、このフォルダ内の資料（またはDBスキーマ）から自社オントロジーの初版を作って。まずは『顧客・契約・請求』の領域に絞って作成して。」

### Step 2: 他エージェントで使える専用スキルに書き出す（`export-skill`）
生成された `company-ontology/` を、他のエージェントや定期自動化（ハーネス）から自動参照できる **自社専用スキル** として出力します。

> **プロンプト例**:
> 「この `company-ontology/` を、他のエージェントや定期自動化から共通参照できる `<自社名>-ontology` スキルとして `export-skill` して。」

### Step 3: 日々の業務から育て続ける（`harvest` → `certify`）
新しいルールや例外が決まったら、**チャットの最後の一言** でオントロジー候補へ吸収し、人間の承認を経て公式化します。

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

## 6. 生成した「自社オントロジー」の今後の活用方法

1回生成して終わりではなく、以下のように **会社の共通コンテキスト基盤（OS）** として使い回します。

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

## 7. ディレクトリ構造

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

## 8. Primary References

- Palantir Foundry Ontology: https://www.palantir.com/docs/foundry/ontology
- Snowflake Semantic Views: https://docs.snowflake.com/en/user-guide/views-semantic
- Databricks Unity Catalog / Genie Ontology / Metric Views: https://docs.databricks.com
- Confluent Streamhouse / Real-Time Context Engine: https://www.confluent.io
- NVIDIA Auto-Ontology: https://github.com/NVIDIA/auto-ontology & https://github.com/NVIDIA/auto-ontology-eval

## License

Apache-2.0
