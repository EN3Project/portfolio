# sre-agent-pack（安全境界ファーストな緊急止血・SRE 運用基盤）

[← トップに戻る](../README.md)

- **期間**: 2026年12月〜（Phase 1 緊急止血 Bot を設計・実装し、Moodlay へ実接続するドッグフーディング構成）
- **概要**: 専任 SRE 不在の少人数チームや 1 人運用でも本番運用保守（Day 2 Ops）を安全に回すための、軽量 SRE 運用・緊急止血基盤（TypeScript / Hono / Cloudflare Workers / Durable Objects / GitHub Actions + WIF）
- **設計思想**: 「全自動修復」をしない。AI は Read-Only の調査・提案に留め、本番の状態変更は**可逆性基準＋人間の承認境界（HITL）＋固定操作**に限定します。

---

## 1. 本番 3 層防御と非常停止の 4 分類

役割を混ぜないため、本番防御を 3 層に分け、非常停止の手段も破壊範囲と可逆性で 4 分類しています。

| 層 | 役割 | 具体的な仕組み |
|---|---|---|
| **① 常時防御** | サービスとクラウド自身が守る | WAF・レート制限、最小権限 SA、Secret Manager、支出上限。Billing 通知の遅延を踏まえ、リアルタイム指標（インスタンス数・429 率等）で発火 |
| **② デプロイ前防御** | 危険な変更をマージ前に止める | 0円の静的 SRE ルール（Read-Only・LLM なし・Fail-Closed）＋既存スキャナ（Trivy / `npm audit`）結果の到達性トリアージ |
| **③ 本番対応（止血）** | 障害・自動攻撃・課金スパイクを止める | 人間が承認し、`workflow_dispatch` の固定操作のみを実行 |

- **非常停止の 4 分類**: ① AI 機能停止（最優先の縮退・通常ページ維持） / ② エッジ遮断（WAF / Rate Limit） / ③ サービス無効化（最終手段） / ④ ロールバック（既知の安定リビジョンへ戻す）。初回スコープは最も可逆性の高い **① AI 機能停止（`disable_ai`）** に絞っています。

---

## 2. 緊急止血の承認境界（ADR-008 ハイライト）

「スマホの Discord から 1 タップで本番を止血する」操作は、**押し間違い・二重押し・古いカード・偽の通知・応答消失**のいずれでも意図しない本番変更が起きてはなりません。敵対的レビュー（High 7 / Medium 9 / Low 3）を経て、以下の Fail-Closed 境界を設計しました。

```mermaid
flowchart LR
  subgraph Target["監視対象 (GCP)"]
    Alert["Cloud Monitoring"] --> WF["Cloud Workflows\n(HMAC-SHA256 署名付き Push)"]
  end

  subgraph Control["sre-agent-pack (Cloudflare Workers / 障害ドメイン分離)"]
    WF --> VerifyIn["入口: HMAC検証\n(自由文フィールドなし)"]
    VerifyIn --> DO["Durable Object\n(SQLite transactionSync\n単回消費・世代管理)"]
    DO --> Discord["Discord 承認カード\n(custom_id に SHA-256 束縛)"]
    Discord -->|"1タップ承認"| DO
  end

  subgraph Exec["実行側 (GitHub Actions + 緊急専用WIF)"]
    DO -->|"GitHub App (Actions:writeのみ)"| GHA["emergency-stop ワークフロー"]
    GHA -->|"権限行使直前に逆照会\n(verify専用鍵)"| DO
    GHA -->|"200 verified のみ実行"| Flag["対象アプリの停止フラグ更新"]
  end
```

### 主な設計判断と理由

1. **障害ドメイン分離と鍵レス連携**
   - 監視対象（GCP）と監視基盤（Cloudflare Workers）でクラウド自体を分離。GCP 側から HMAC-SHA256 署名付き Push で通知する構成とし、**監視基盤側に本番 Write 権限や GCP の長期秘密鍵を持たせません**。
2. **外部自由文を持たないスキーマ設計（Lethal Trifecta 回避）**
   - 受信イベント・承認カード・監査ログのスキーマから自由文フィールドを排除。受信イベントにはリポ名やアクション名も含めず、対象と操作は受信側の信頼済み設定だけが決めます（ログ経由の間接プロンプトインジェクション経路を構造的に遮断）。
3. **承認の暗号的束縛と Durable Object による単回消費**
   - 対象・版・設定世代を含む正規化 JSON の SHA-256 を承認ボタンの `custom_id` に束縛し、**発行 → 承認消費 → 起動直前 → ワークフロー権限行使直前の逆照会**の 4 段階で照合します。
   - 対象ごとの Durable Object（SQLite `transactionSync`）で直列実行し、二重押しや古いカードによる再実行を防止します。
4. **応答消失は「照合不能（`unknown`）」で止め、推測・自動再送を禁止**
   - GitHub API の応答消失や追跡期限切れなど、実行結果が確定できない状態はすべて `unknown` として保留し、**自動再送や他 run からの推測を禁止**します。
   - `unknown` の間は同じ対象へ次のカードを出さず、発行された専用の解除 ID と固定根拠コード（`verified_applied` / `verified_not_applied`）を記録して手動解除する契約にしています。
5. **鍵の用途分離と Worker / DO 間の設定世代チェック**
   - ワークフローが逆照会に使う鍵（`verify`）と、手動解除 API に使う鍵（`resolve`）を用途分離し、ワークフロー側の鍵では手動解除できないようにしています。
   - デプロイ中の Worker と旧版 Durable Object の設定食い違いを防ぐため、呼び出しごとに設定世代（`configGeneration`）を照合し、不一致の間はカード発行と実行を止めます。

---

## あえてやらなかったこと・保証しない範囲（線引き）

- **脆弱性スキャナ本体の自作をしない** → Trivy / `npm audit` 等の既存出力を受け取って到達性トリアージする層に徹する
- **AI による無承認の自動修復をしない** → 破壊的 Write 権限を AI に渡さず、人間の承認と固定操作に限定する
- **応答不明時の自動再送・run 一覧からの推測をしない** → 二重実行と誤報を防ぐため `unknown` で止める
- **「`succeeded` はサービス停止の証明ではない」と明記** → ワークフローの成功と実サービスの停止確認を区別し、Bot 障害時でも止められる Bot 非依存の手動停止手順を常備する
