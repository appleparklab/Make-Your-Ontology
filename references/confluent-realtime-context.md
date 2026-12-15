# Confluent Real-Time Context Engine Playbook (Static Schema × Live State)

Confluent の Real-Time Context Engine（Streamhouse / Lightning Tables + MCP）の公開アーキテクチャから蒸留した、**「古いデータによる誤判断（Context Gap）を防ぐためのリアルタイム状態設計」**。
`make-your-ontology` で `live_signals.yaml` と外部MCP／ツール連携を設計する際に参照する。

---

## 1. Context Gap（文脈の鮮度ギャップ）とは何か

従来のバッチ型RAGや夜間更新DWHだけのオントロジーでは、AIエージェントが**「昨日のデータ」を見て「今この瞬間のアクション」を実行してしまう**致命的なリスクがある（例：すでに支払い済みの顧客に督促メールを送る、復旧済みの障害で再起動を掛ける）。

これを防ぐため、オントロジーを必ず次の2つに分ける：
- **Static / Slow-Changing Ontology（構造・定義）**: エンティティ定義、関係性、KPI計算式、承認ルール（YAML/Markdownで管理）。
- **Live Operational State（ライブ状態・シグナル）**: 業務イベント（注文、決済、在庫変動、障害アラート、チケット更新等）によって刻々と変わる現在値（`Customer360`, `Order360`, `IncidentState`）。

---

## 2. `live_signals.yaml` の設計ルール

アクション（特に `auto` や `review`）の判断材料になる状態項目は、必ず `certified/live_signals.yaml` に以下を定義する：

1. **`target_object`**: どのオブジェクトの最新状態か（例：`invoice`, `service`, `inventory`）。
2. **`event_sources`**: 何のイベントで状態が変わるか（例：Stripe決済Webhook、Sentryアラート、GitHubデプロイ、Slack通知）。
3. **`fetch_via`（MCP優先）**: エージェントが最新状態を取りに行く標準接続先（MCPサーバー、REST API、ライブDBクエリ等）。
4. **`freshness_sla`（鮮度許容限界）**: その状態が何分／何秒以内のデータでなければならないか（例：`5 minutes`, `real-time / < 10s`, `1 hour`）。
5. **`fallback_if_stale`（鮮度切れ時のフェイルセーフ）**: 最新状態を取得できない、または鮮度SLAを超過していた場合の安全動作（例：「自動アクションを停止し、人間確認へ切り替える」）。

---

## 3. ガバナンスと監査（Stream Governance 原則）

- ライブ状態の取得口（MCP等）には必ず **RBAC・データマスキング（個人情報保護）・監査ログ** を前提とする。
- エージェントがライブ状態を参照して判断・アクションを行った場合は、「**いつ・どのソースから・どの値を見て判断したか**」の証跡（Provenance / Lineage）を残す。
