# Palantir Ontology Design Playbook (Semantic × Kinetic × Dynamic)

Palantir Foundry / AIP Ontology の公開設計論から蒸留した、**「業務を動かすオントロジー」の作り方とアンチパターン回避ルール**。
`make-your-ontology` でオブジェクト・リンク・アクション・承認境界を設計する際に必ず参照する。

---

## 1. 3層アーキテクチャの原則

受動的なデータカタログ（名詞だけ）で終わらせず、必ず3層をセットで設計する。

1. **Semantic Layer（名詞：世界はどうなっているか）**
   - `Object Types`（業務の実体・イベント）、`Properties`（属性）、`Link Types`（関係性）、`Interfaces`（共通の型・能力）
2. **Kinetic Layer（動詞：世界をどう変えるか）**
   - `Action Types`（状態変更・書き戻し・承認付き実行）、`Functions on Objects`（計算・派生プロパティ・複合ロジック）
3. **Dynamic Layer（統制：誰がどこまで見れて変えられるか）**
   - Object / Property レベルのアクセス制御（OSP / PSP）、監査ログ、Caller-Scoped Governance

---

## 2. モデリングの鉄則とアンチパターン

### 鉄則1: システムではなく「現実の業務」をモデル化する（Model Reality, Not Systems）
- **アンチパターン**: DBのテーブル名や部署サイロをそのままオブジェクト化する（例：`SAP_Customer_Table_V2`、`Sales_Customer` と `CS_Customer` が別々に存在する）。
- **ベストプラクティス**: 複数システム（ERP、CRM、請求、Slack等）を横断する**現実の業務名詞**（`Customer`, `Contract`, `Shipment`, `Incident`）を1つの Object Type に統合し、ソースシステムは `backing_datasources` として裏側に隠蔽する。

### 鉄則2: Primary Key の選定は「一生モノ」
- 自動採番の連番IDや、レコード更新で変わり得る値（メールアドレス・会社名など）を Primary Key にしない。
- **不変かつグローバルに一意な業務キー**（法人番号、契約ID、UUID等）を選ぶ。Primary Key の設計ミスはオントロジー全面作り直しの最大原因。

### 鉄則3: 深い継承より「Interfaces（合成）」を使う
- **アンチパターン**: 1つの巨大なオブジェクトに大量のNULLカラムを詰め込む（wide & sparse）、または深い継承ツリーを作る。
- **ベストプラクティス**: 複数オブジェクトに共通する性質・能力は **Interface**（例：`Approvable`, `AuditableAsset`, `BillableEntity`）として切り出す。これにより、異なるオブジェクト型に対しても共通の Action やエージェント処理を再利用できる。

### 鉄則4: 意図的なキュレーション（不要な属性を載せない）
- ソーステーブルの全カラムを盲目的にオントロジーへ載せない。**意思決定やアクションに効く属性だけ**を厳選し、技術的なメタデータ（ETLバッチID等）はエージェントや業務画面から隠す。

### 鉄則5: Pipeline と Action の責務分離（Golden Hammer アンチパターン回避）
- **Data Pipeline の役割**: 大量の定期変換・クレンジング・名寄せ・システム間の定型同期。
- **Action Type の役割**: 人間やAIエージェントによる**意思決定・状態変更・例外処理・ワークフロー起動**。
- バッチ処理を無理やり Action でやらせない。また、Action による編集は元のバッチパイプラインを直接破壊せず、**Edits Layer（差分書き戻し層）** として管理し、読み取り時にベースデータと統合する設計にする。

---

## 3. Action Validation と AIエージェント安全境界（AIP原則）

1. **Action は「エージェントのツール」として原子的に設計する**
   - すべての Object / Property / Link / Action に、**人間にもLLMにも誤解されない明確な Display Name と Description** を書く（AIはこれを読んでどのツールを呼ぶか判断する）。
2. **実行前バリデーション（Submission Criteria & `/validate`）**
   - すべての Action に「実行前提条件（Preconditions / Submission Criteria）」を明文化する（例：「期限切れの承認者では実行不可」「解約済み顧客への請求起票は不可」）。
   - 実行前に必ずパラメータと前提条件を検証し、`VALID` / `INVALID` と理由を返す。
3. **4段階のアクション統制分類**
   - `auto`: 低リスク・可逆。条件を満たせば自動実行OK（例：下書き作成、ラベル付け）。
   - `recommend`: 提案のみ。実行は人間が行う。
   - `review` (**Human-in-the-Loop Staging**): 高リスク・外部影響あり。AIは変更案をステージング（Proposal）として起票し、人間の明示的承認後に実行（例：顧客送信、発注、金額変更）。
   - `forbidden`: エージェントからの自動実行を全面禁止（例：マスタ物理削除、権限昇格）。
4. **Caller-Scoped Governance（権限昇格の禁止）**
   - AIエージェントは、常に「そのエージェントを呼び出した人間（Caller）が持つ権限の範囲内」でのみ閲覧・Action実行を許可する。
