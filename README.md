# Engineering Portfolio（Cloud / SRE）

将来的には SRE・クラウドエンジニアを目指しています。  
このリポジトリでは、非公開で開発・運用している個人プロジェクトについて、**コードではなく「アーキテクチャ・設計の考え方・運用の仕組み・実測データ・判断の理由」**をまとめています。

> **Note**: 公開前のプロダクトおよび非公開リポジトリの保護、ならびにセキュリティ上の観点から、ソースコードや実環境固有の識別子・設定値は掲載していません。各ページに記載している数値・構成は、実リポジトリの設計書・ADR・実測レポート・運用手順書から安全な範囲を抜粋・抽象化したものです。

---

## エコシステム全体像（自分の本番環境を SRE として守る構成）

単発のアプリ開発ではなく、**本番アプリ（Moodlay）を自作の品質ゲート（iac-e2e-cli）と自作の緊急止血・SRE 運用基盤（sre-agent-pack）で守る**構成で設計・運用しています。

```mermaid
flowchart LR
  Dev["開発 / PR"] --> Gate["iac-e2e-cli\n(品質ゲート / 宣言的E2E・弱化検出)"]
  Gate -->|"使い捨て非公開devで検証\nタグ付与時のみ昇格"| Prod["Moodlay\n(本番 Cloud Run / Terraform / WIF)"]
  Prod -->|"予算超過時の自動停止\n(Vertex AI APIのみ)"| Budget["コスト多層防御\n(Spend Cap + Billing Budget)"]
  Prod -->|"HMAC署名付き Push\n(監視側へ長期鍵を渡さない)"| SRE["sre-agent-pack\n(Cloudflare Workers / Durable Objects)"]
  SRE -->|"承認カード (自由文なし)"| Human["運用者 (Discord 1タップ承認)"]
  Human -->|"逆照会・単回消費"| Prod
```

---

## 強み（設計・運用で大事にしていること）

| # | 強み | 具体的な裏付け（各詳細ページへ） |
|---|---|---|
| **1** | **前提と課題から「作らないもの」まで見極める要件定義力** | ・8GB Mac の実測（2ch 同時 p95 9.72s vs 2.61s）で大型モデルを不採用にし軽量 Whisper を採用、敵対的レビュー（計32件）で PDF/OCR・クラウドSTT を MVP から削減（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・「GitHub を置き換えない（常に Read-Only）」「脆弱性スキャナを自作しない」「CRDT / PostgreSQL を初版で不採用」など、スコープと再検討条件を明文化（[cite-vault](./projects/cite-vault.md) / [sre-agent-pack](./projects/sre-agent-pack.md) / [思考ボード](./projects/thinking-board.md)） |
| **2** | **AIと人の役割を切り分け、テスト・CI・レビューを挟んで安全に使う仕組み化** | ・外部自由文をスキーマから排除し、承認を SHA-256 と設定世代に束縛＋応答消失時は `unknown` で止める Fail-Closed 承認境界（[sre-agent-pack](./projects/sre-agent-pack.md)）<br>・外部通信を単一 crate に集約し `cargo-deny` / `clippy` で CI 強制＋ネイティブダイアログ承認でのみ送信（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・`.feature` を中間表現（IR）へコンパイルし、アサーション削除・緩和などの「テスト弱化」を機械検出（[iac-e2e-cli](./projects/iac-e2e-cli.md)）<br>・コスト上限や本番リリース承認（`v*` タグ）を AI の手が届かない位置に配置（[Moodlay](./projects/moodlay.md)） |
| **3** | **運用・保守まで最初から設計する力** | ・`Billing Budget → Pub/Sub → Eventarc → Workflows` の最小権限 API 自動停止、60秒フェイルクローズのキルスイッチ、WIF、訓練済み Runbook（[Moodlay](./projects/moodlay.md)）<br>・PostgreSQL `FORCE RLS`（`NOSUPERUSER / NOBYPASSRLS` 分離）と Git blob SHA 照合による DDL なし自己修復（[cite-vault](./projects/cite-vault.md)）<br>・`plan / apply / destroy`＋state 先書き＋独立終了コードによる冪等 E2E（[iac-e2e-cli](./projects/iac-e2e-cli.md)）<br>・別プロセス推論への6種障害注入（録音ギャップ 0）と `kill -9` 90回復旧検証、`VACUUM INTO` 稼働中バックアップと復元リハーサル（[ミーティングコパイロット](./projects/meeting-copilot.md) / [思考ボード](./projects/thinking-board.md)） |

---

## プロジェクト一覧

各プロジェクトの詳細はリンク先をご覧ください（構成図・ADR/設計判断・実測データ・あえてやらなかったことを掲載しています）。

| プロジェクト | 期間 | 主な見どころ | 主な技術・領域 | 詳細 |
|---|---|---|---|---|
| **Moodlay** | 2026/11〜<br>（12/31公開予定） | **クラウド運用・配信パイプライン設計**<br>予算超過での API 自動停止（最小権限カスタムロール）、60秒フェイルクローズのキルスイッチ、OneFlow×WIF、dev 訓練済み Runbook | TypeScript, Cloud Run, Terraform, Vertex AI, Workflows, Eventarc, Secret Manager, WIF | [詳細を見る](./projects/moodlay.md) |
| **sre-agent-pack** | 2026/12〜<br>（段階開発中） | **安全境界ファーストな緊急止血・AI SRE 基盤**<br>障害ドメイン分離（Cloudflare Workers）、自由文排除スキーマ、Durable Object 単回消費、`unknown` 保留＋鍵用途分離、本番3層防御 | TypeScript, Hono, Cloudflare Workers, Durable Objects, GitHub Actions, WIF, HMAC-SHA256 | [詳細を見る](./projects/sre-agent-pack.md) |
| **iac-e2e-cli** | 2026/12〜 | **IaC 思想の宣言的・冪等 E2E テスト CLI**<br>Gherkin→IR コンパイルによるテスト弱化の機械検出、`plan/apply/destroy`、Cloud Run 使い捨て dev＋WIF、K8s/Terraform パターン応用 | TypeScript, Vitest, Playwright, Gherkin, OpenAPI, Cloud Run, WIF, GitHub Actions | [詳細を見る](./projects/iac-e2e-cli.md) |
| **cite-vault** | 2026/12〜 | **マルチテナント分離・データ整合性・運用ランブック**<br>PostgreSQL `FORCE RLS`＋ロール分離、Git blob SHA 照合による Fail-Closed 自己修復（2.2 GiB/s 実測）、トークン即時失効・Runbook | TypeScript, Next.js, Hono, Drizzle, Neon PostgreSQL (pgvector / RLS), Cloud Run, Upstash Redis, MCP | [詳細を見る](./projects/cite-vault.md) |
| **ミーティングコパイロット** | 2026/12〜<br>（開発中・デモあり） | **要件定義・Fail-Closed 境界・実測と障害注入**<br>32件の敵対的レビュー反映、不変スナップショット＋ネイティブ承認、8GB Mac 実測ベンチマーク、6種障害注入＋`kill -9` 90回復旧検証 | Tauri v2, Rust, React, Whisper (Metal), SQLite (WAL), cargo-deny | [詳細を見る](./projects/meeting-copilot.md) |
| **思考ボード** | 2026/10〜 | **人×CLI エージェント協調・ローカル運用設計**<br>画面/MCP 共通コア＋Zod 検証、256bit 鍵ハッシュによる期限付きロック、`VACUUM INTO` 稼働中バックアップと復元リハーサル | TypeScript, React, Express, SQLite (WAL / FTS5), MCP, Zod | [詳細を見る](./projects/thinking-board.md) |

---

## 興味のある分野

- **AI エージェント時代の安全境界・ガバナンス設計**: プロンプトや注意力に頼らず、権限分離・型・状態遷移・インフラ境界で被害を局所化する Fail-Closed 設計
- **少人数運用でも破綻しないクラウド運用設計（Day 2 Ops）**: コスト天井、縮退・非常停止、鍵レス認証、訓練可能な Runbook 設計
- **データ整合性・状態遷移の信頼性設計**: マルチテナント RLS、SHA 照合による自己修復、障害注入・クラッシュ復旧検証
- **品質保証と開発者体験の仕組み化**: IaC 思想の E2E 品質ゲート、PR の静的 Pre-Flight チェックなど、人が頑張らなくて済む仕組みづくり
- **インフラ・運用ツール開発（Go 言語）**: クラウドネイティブ基盤や運用 CLI 開発への関心から、Go 言語の習得にも興味あり

---

## 学習方針・今後の計画（トップダウン方式）

個人開発でクラウド運用や検証の仕組みに手を動かしながら、体系的な基礎知識を**トップダウン方式（クラウド → ネットワーク・OS）**で固めています。

1. **現在**: AWS Solutions Architect - Associate（AWS SAA）取得に向けて学習中
2. **今後**: CCNA・LPIC 等へ進み、ネットワーク・Linux / OS の下位層まで知識を深掘り予定
