# Engineering Portfolio（Cloud / SRE）

クラウドエンジニア・SRE を志望しています。  
このリポジトリでは、非公開で開発・運用している個人プロジェクトについて、**コードではなく「アーキテクチャ・設計の考え方・運用の仕組み・判断の理由」**をまとめています。

> **Note**: 公開前のプロダクトおよび非公開リポジトリの保護、ならびに守秘義務の観点から、ソースコードや環境固有の設定値は掲載していません。

---

## 強み（設計・運用で大事にしていること）

| # | 強み | 主な裏付け |
|---|---|---|
| **1** | **前提と課題から「作らないもの」まで見極める要件定義力** | 端末スペックの実測に基づくモデル選定や、障害・コスト上限時の影響範囲を絞る設計（[ミーティングコパイロット](./projects/meeting-copilot.md) / [Moodlay](./projects/moodlay.md)） |
| **2** | **AIと人の役割を切り分け、テスト・CI・レビューを挟んで安全に使う仕組み化** | RFC・レビューは人が担い実装はAIを活用。外部通信の集約＋CI検査、人の承認を必須にしたキルスイッチ、画面とMCPの検証共有（[ミーティングコパイロット](./projects/meeting-copilot.md) / [Moodlay](./projects/moodlay.md) / [思考ボード](./projects/thinking-board.md)） |
| **3** | **運用・保守まで最初から設計する力** | 費用上限によるAPI自動停止、WIFによる鍵レス認証、冪等なE2E、手順書・SLO・稼働中バックアップを初期から組み込む（[Moodlay](./projects/moodlay.md) / [iac-e2e-cli](./projects/iac-e2e-cli.md) / [思考ボード](./projects/thinking-board.md)） |

---

## プロジェクト一覧

各プロジェクトの詳細はリンク先（構成図・設計判断・運用設計）をご覧ください。

| プロジェクト | 期間 | 概要・見どころ | 主な技術・領域 | 詳細 |
|---|---|---|---|---|
| **Moodlay** | 2026/11〜<br>（12/31公開予定） | 配信者向けCSS生成Webアプリの**運用・配信設計**（予算連動API停止、キルスイッチ、WIF、使い捨てdev、SLO） | TypeScript, Cloud Run, Terraform, Vertex AI, WIF | [詳細を見る](./projects/moodlay.md) |
| **iac-e2e-cli** | 2026/12〜 | `plan` / `apply` / `destroy` で準備から後片付けまで実行する宣言的・冪等E2EテストCLI | TypeScript, Vitest, Playwright, Cloud Run, WIF, GitHub Actions | [詳細を見る](./projects/iac-e2e-cli.md) |
| **ミーティングコパイロット** | 2026/12〜<br>（開発中・デモあり） | ローカル完結の録音・文字起こし＆承認制AI連携の議事録アプリ（RFC/レビュー主導、8GB Mac実測、障害注入テスト） | Tauri, Rust, React, Whisper, Ollama | [詳細を見る](./projects/meeting-copilot.md) |
| **思考ボード** | 2026/10〜 | 人とCLIエージェントが同じボードを読み書きするローカル思考整理ツール（排他制御、検証共有、稼働中バックアップ） | TypeScript, React, Express, SQLite, MCP | [詳細を見る](./projects/thinking-board.md) |
