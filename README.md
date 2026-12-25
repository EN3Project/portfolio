# Engineering Portfolio（Cloud / SRE）

将来的には SRE・クラウドエンジニアを目指しています。  
このリポジトリでは、非公開で開発・運用している個人プロジェクトについて、**コードではなく「アーキテクチャ・設計の考え方・運用の仕組み・実測データ・判断の理由」**をまとめています。

> **Note**: 公開前のプロダクトおよび非公開リポジトリの保護、ならびにセキュリティ上の観点から、ソースコードや実環境固有の識別子・設定値は掲載していません。各ページに記載している数値・構成は、実リポジトリの設計書・実測レポート・運用手順書から安全な範囲を抜粋・抽象化したものです。

---

## 強み（設計・運用で大事にしていること）

| # | 強み | 具体的な裏付け（各詳細ページへ） |
|---|---|---|
| **1** | **前提と課題から「作らないもの」まで見極める要件定義力** | ・8GB Mac の実測（2ch 同時 p95 9.72s vs 2.61s）で大型モデルを不採用にし、軽量 Whisper を採用（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・敵対的設計レビュー（計32件の指摘）を経て、PDF/OCR・クラウドSTT・map-reduce を MVP から削減（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・予算超過時もサイト本体は止めず Vertex AI API のみ停止、PR ごとにクラウド環境を立てない線引き（[Moodlay](./projects/moodlay.md)）<br>・CRDT / PostgreSQL / Electron 等を初版で不採用とし、再検討条件を明文化（[思考ボード](./projects/thinking-board.md)） |
| **2** | **AIと人の役割を切り分け、テスト・CI・レビューを挟んで安全に使う仕組み化** | ・外部通信を単一 crate に集約し `cargo-deny` / `clippy` で CI 強制＋ネイティブダイアログ承認でのみ送信（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・`.feature` を中間表現（IR）へコンパイルし、アサーション削除・緩和などの「テスト弱化」を機械検出（[iac-e2e-cli](./projects/iac-e2e-cli.md)）<br>・コスト上限や本番リリース承認（`v*` タグ）を、AI エージェント自身が操作できない位置に配置（[Moodlay](./projects/moodlay.md)）<br>・画面と MCP で共通コア・入力検証を共有し、期限付きロックで複数エージェントの衝突を防止（[思考ボード](./projects/thinking-board.md)） |
| **3** | **運用・保守まで最初から設計する力** | ・`Billing Budget → Pub/Sub → Eventarc → Workflows` による最小権限 API 自動停止、60秒フェイルクローズのキルスイッチ、WIF、訓練済み Runbook（[Moodlay](./projects/moodlay.md)）<br>・`plan / apply / destroy`＋state 先書き＋独立終了コードによる冪等 E2E（[iac-e2e-cli](./projects/iac-e2e-cli.md)）<br>・別プロセス推論に対する6種の障害注入（録音ギャップ 0）と `kill -9` 90回クラッシュ復旧検証（[ミーティングコパイロット](./projects/meeting-copilot.md)）<br>・`VACUUM INTO`＋`PRAGMA integrity_check`＋原子ロックによる稼働中バックアップと復元リハーサル（[思考ボード](./projects/thinking-board.md)） |

---

## プロジェクト一覧

各プロジェクトの詳細はリンク先をご覧ください（構成図・設計判断・実測データ・あえてやらなかったことを掲載しています）。

| プロジェクト | 期間 | 主な見どころ | 主な技術・領域 | 詳細 |
|---|---|---|---|---|
| **Moodlay** | 2026/11〜<br>（12/31公開予定） | **クラウド運用・配信パイプライン設計**<br>予算超過での API 自動停止（最小権限カスタムロール）、60秒フェイルクローズのキルスイッチ、OneFlow×WIF、dev 訓練済み Runbook | TypeScript, Cloud Run, Terraform, Vertex AI, Workflows, Eventarc, Secret Manager, WIF | [詳細を見る](./projects/moodlay.md) |
| **iac-e2e-cli** | 2026/12〜 | **IaC 思想の宣言的・冪等 E2E テスト CLI**<br>Gherkin→IR コンパイルによるテスト弱化の機械検出、`plan/apply/destroy`、Cloud Run 使い捨て dev＋WIF、K8s/Terraform パターン応用 | TypeScript, Vitest, Playwright, Gherkin, OpenAPI, Cloud Run, WIF, GitHub Actions | [詳細を見る](./projects/iac-e2e-cli.md) |
| **ミーティングコパイロット** | 2026/12〜<br>（開発中・デモあり） | **要件定義・Fail-Closed 境界・実測と障害注入**<br>32件の敵対的レビュー反映、不変スナップショット＋ネイティブ承認、8GB Mac 実測ベンチマーク、6種障害注入＋`kill -9` 90回復旧検証 | Tauri v2, Rust, React, Whisper (Metal), SQLite (WAL), cargo-deny | [詳細を見る](./projects/meeting-copilot.md) |
| **思考ボード** | 2026/10〜 | **人×CLI エージェント協調・ローカル運用設計**<br>画面/MCP 共通コア＋Zod 検証、256bit 鍵ハッシュによる期限付きロック、`VACUUM INTO` 稼働中バックアップと整合性検査 | TypeScript, React, Express, SQLite (WAL / FTS5), MCP, Zod | [詳細を見る](./projects/thinking-board.md) |

---

## 学習方針・今後の計画（トップダウン方式）

個人開発でクラウド運用や検証の仕組みに手を動かしながら、体系的な基礎知識を**トップダウン方式（クラウド → ネットワーク・OS）**で固めています。

1. **現在**: AWS Solutions Architect - Associate（AWS SAA）取得に向けて学習中
2. **今後**: CCNA・LPIC 等へ進み、ネットワーク・Linux / OS の下位層まで知識を深掘り予定
