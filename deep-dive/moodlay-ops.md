# Moodlay — 技術詳細・運用仕様（Deep Dive）

[← プロジェクト概要に戻る](../projects/moodlay.md) | [← トップに戻る](../README.md)

---

## 1. コスト多層防御のアーキテクチャと検証結果

### 3 層の防御構成
1. **アプリ層**: レート制限・日次上限（日々の天井）
2. **Google Cloud 利用額上限（Spend Cap）**: 見込み課金ベースで Vertex AI の新規呼び出しを速く止める天井（プロジェクト全体の予算より小さく設定）
3. **Billing Budget 連動の自動停止（Terraform モジュール）**: プロジェクト全体の最終防衛線

```mermaid
flowchart LR
  Budget["Billing Budget"] -->|"数時間ごとに通知"| PubSub["Pub/Sub"]
  PubSub --> Eventarc["Eventarc\n(起動専用 SA)"]
  Eventarc --> WF["Cloud Workflows\n(停止専用 SA / コード・ビルドなし)"]
  WF -->|"cost >= budget"| Disable["Service Usage API\nVertex AI API のみ無効化"]
```

### 最小権限 IAM 設計
| サービスアカウント | 許可する権限 | あえて与えない権限と理由 |
|---|---|---|
| 停止用 SA（Workflows） | カスタムロール（`serviceusage.services.disable` のみ）＋ログ出力 | API 再有効化権限・IAM 書換権限（IAM 書換権限は権限昇格の穴になり得るため不採用） |
| 起動用 SA（Eventarc） | Workflows の起動・イベント受信のみ | それ以外の全権限 |

### dev 環境での実検証結果
| 検証手順 | 実測結果 |
|---|---|
| 予算以下の擬似通知 | ワークフロー結果 `below`、Vertex AI は有効のまま |
| 予算超過の擬似通知 | ワークフロー結果 `stopped`、Vertex AI API が無効化・ログに `action: ai-stopped` 記録 |
| `terraform apply` による復旧 | Vertex AI が有効に戻る。ただし **復旧直後の数分〜十数分間は 404 が混ざる** 挙動を確認し、手順書へ明文化 |

---

## 2. キルスイッチのフェイルクローズ設計と訓練項目

### 60 秒フェイルクローズの動作契約
- Cloud Run アプリは 10 秒ごとに Secret Manager の `latest` をポーリング。
- **「60 秒以内に有効と確認できたときだけ AI を呼ぶ」**。読み取り失敗・不正値・起動直後の未確認・前より古い版を検知した場合は安全側（停止）に倒す。
- 要求受付時だけでなく **Vertex AI へ送る直前**にも再確認し、停止時は `503` を返して回数カウントを戻す。
- 停止フラグの値は Secret Manager 上のみで管理し、Terraform state には載せない。
- `terraform apply` 前に `terraform plan` の JSON を検査し、停止中の Vertex AI API を意図せず再有効化する変更がないかチェックする手順を手順書に組み込み済み。

### dev での訓練シナリオ（本番を初回の確認の場にしない）
| 訓練項目 | 期待する挙動 |
|---|---|
| Actions 画面から未承認で手動実行 | Bot への逆照会で失敗、Secret の版は増えない |
| 一覧にない対象 ID を指定して実行 | 最初の手順で失敗 |
| 承認済みの実行を Re-run | 最初の手順で失敗（`run_attempt == 1` のみ許可） |
| 条件不一致のワークフロー／environment から緊急用 WIF を利用 | 認証で失敗 |
| 別ブランチから実行 | environment 保護または最初の手順で失敗 |
| Discord 承認カードで承認 | `Confirmed`、`latest` が `disabled` に更新 |
| 受信用の署名鍵を誤った値にしてアラート発火 | Bot に届かず、独立経路の失敗通知メールが届く |

---

## 3. OneFlow リリースと WIF・API 選定比較

### トリガー別の自動検証と昇格
| 契機 | 自動実行される検証 | 本番への影響 |
|---|---|---|
| **PR** | 型検査・lint・単体テスト・ビルド・ローカル使い捨て dev（モック AI）E2E・E2E 変更根拠チェック | 触らない |
| **main マージ** | 上記 ＋ 1 回ビルド → クラウド使い捨て非公開 dev で E2E | 触らない |
| **タグ `vX.Y.Z`（人のみ）** | 1 回ビルド → dev E2E → 合格した同一イメージを **digest 指定**で本番デプロイ | デプロイ |

- **GCP プロジェクト分離 × WIF**: dev と prod で GCP プロジェクトを分離。本番用 WIF は `v*` タグから起動したワークフローにのみ権限を払い出し、ワークフロー側でも「タグのコミットが `main` から辿れること」を検証。
- **フォーク PR 対策**: `pull_request_target` は使わず、理由を出して明示的に失敗させる安全側設計。

### AI API の選定比較
| 選択肢 | 判定 | 理由 |
|---|---|---|
| **Vertex AI（Global 窓口）＋ Flash-Lite 系** | **採用** | Cloud Run（東京 `asia-northeast1`）と同一 GCP プロジェクト内で鍵なし連携でき、規約上モデルの学習利用対象外（プロンプト本文もログ非出力）。当初は東京窓口を検討したが、最新 Flash 系の従量課金（Standard PayGo）対応と費用対効果を優先して Global 窓口へ改訂 |
| OpenAI / Claude API | 見送り | GCP 外のプロバイダとなり、鍵管理や運用部品が増える |
| Gemini API（AI Studio） | 見送り | データの扱いや企業向け組み込みの規約面で Vertex AI より弱い |
| 中継プロキシ系サービス | 見送り | 第三者を経由する構成になり、データの経路を説明しづらくなる |
