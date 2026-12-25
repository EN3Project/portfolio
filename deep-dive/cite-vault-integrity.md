# cite-vault — 技術詳細・ADR-0001 / ADR-0005 / Runbook（Deep Dive）

[← プロジェクト概要に戻る](../projects/cite-vault.md) | [← トップに戻る](../README.md)

---

## 1. ADR-0001：DB レベルのマルチテナント分離と技術選定

### 2 層のテナント分離
- マイグレーション用管理者ロールとアプリ実行ロールを分離し、Cloud Run からは必ず **`NOSUPERUSER / NOBYPASSRLS`** のアプリロールで接続。
- 全テーブルに `FORCE RLS` を適用し、`withTenant` ヘルパーによるトランザクション内 `SET LOCAL app.current_tenant_id` を強制。`withTenant` を経由しないクエリは Fail-Closed（空結果）になることを常時テストで検証。

### Drizzle ORM + TCP ドライバ vs Prisma / HTTP ドライバ
| 観点 | Drizzle + TCP (`postgres.js`)【採用】 | Prisma / HTTP ドライバ |
|---|---|---|
| RLS セッション変数 | トランザクション内で `SET LOCAL` を素直に発行可能 | HTTP ドライバはステートレス実行で `SET LOCAL` と相性が悪い |
| `pgvector` / `pg_trgm` | `vector` 型・演算子・`similarity()` を SQL 式で透過的に記述可能 | `Unsupported("vector")` となり実質 raw SQL |
| ランタイム | 薄い TS ライブラリでコンテナが軽い | バイナリ／WASM クエリエンジン同梱 |

### Neon + Cloud Run vs Supabase
- 付加機能（Auth / Storage / Realtime）によるロックインを避け、素の PostgreSQL で独自の RLS 設計を厳密に制御するため Neon + Cloud Run を採用。Neon のブランチ機能は PR ごとの RLS 越境テストにも活用。
- **1 コンテナ・単一パッケージの見直し条件**: MCP サーバーや同期ワーカーを独立デプロイする必要が生じた時点でモノレポ化を再検討する。

---

## 2. ADR-0005：Git blob SHA 照合と DDL なし自己修復

Node 24 の `fetch` が途中切れの gzip 応答を例外にせず短い本文として返す問題に対し、受理経路を含む取得直後の 1 箇所で整合性を保証しています。

### 自己修復のロジック（DDL・バックフィルなし）
- 途中切れは本文を必ず短くする性質を利用し、既存の unchanged 判定へサイズ条件を追加：
  `unchanged ⇔ contentHash あり ∧ metadata.blobSha = tree.sha ∧ metadata.size >= tree.size`
- 比較つき削除・更新の条件にも `metadata.size` を含め、修復前に読み込んだ古い並行同期が修復済みの行を上書き・削除しないようガード。

### 検討した代替案と採否
| 案 | 採否と理由 |
|---|---|
| **サイズ比較で通常同期の中で再取得（採用）** | DDL・バックフィルなしで途中切れ文書のみ自動修復できる |
| 全件メモリ保持して最後に一括書込み | **不採用**。10,000 ファイル上限時にメモリ枯渇（最大 5 GiB）・長大トランザクション・段階同期の停止を招く |
| `verified_at` 列を追加してバックフィル | **不採用**。DDL・マイグレーション不要で同じ目的を達成できる |
| 保存済みチャンクから再ハッシュ | **不可能**。正規化済みチャンクから元のバイト列は復元できない |

### 実測コストと保証しない範囲
- **追加ハッシュ計算コストの実測**: Node 24 で SHA-1 / SHA-256 とも **約 2.2 GiB/s**（512 KiB × 400 件で約 88ms、4 KiB × 10,000 件で約 25ms）。通信・Embedding コストに対して無視できる水準。
- **保証しない範囲（受容済み）**: トランザクション内の最終停止確認を通過してから COMMIT 完了までの間に別ワーカーが失敗した場合、最大並列数（4 件）分だけ照合済みの部分進捗が確定し得る（2 相コミットの過剰な複雑さを避ける判断）。

---

## 3. 運用ランブック（RUNBOOK）の構成

- **自動検収（`doctor`）**: 全テーブルの `FORCE RLS` 適用・ロール権限・設定整合を一括検証。
- **トークン漏洩時の即時対応**: UI / API から失効した瞬間に全 REST / MCP リクエストを `401` 遮断し、監査ログ（`actorTokenId` 指定）で直近操作を追跡。
- **月次点検チェックリスト**: 外形監視（`/api/health`）、不要・期限切れトークン確認、GitHub Fine-grained PAT ローテーション、月間コスト確認、Webhook 連続 4xx/5xx 確認。
- **HTTP ステータス別切り分け表**: `401`（失効・署名不一致）/ `403`（テナント不一致・Origin 制限）/ `429`（Upstash レート制限）/ `502`（上流 API タイムアウト）/ `503`（必須環境変数欠落による Fail-Closed）。
