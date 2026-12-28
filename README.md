# Engineering Portfolio（Cloud / SRE）

AI 機能を持つアプリを「作って終わり」にせず、**1 人運用でも破綻しないリリース基盤・コスト防御・緊急止血まで一貫して設計・検証**しています。  
SRE・クラウドエンジニアを目指し、個人プロダクト同士をつなぎながら実践しています。

> **このリポジトリの読み方（3 階層構成）**  
> 気になる深さに合わせて読めるよう、粒度を変えた 3 階層に分けています（公開前プロダクト保護のため、ソースコードや実環境識別子は非掲載です）。
> - **① トップ（このページ）**: 全体像・強み・プロジェクト一覧（1 分で把握）
> - **② 設計解説（`projects/`）**: 各プロジェクトの設計判断・構成図・30 秒デモ動画
> - **③ 技術詳細（`deep-dive/`）**: 実測データ・障害注入結果・ADR 抜粋

---

## まず 35 秒で見る（ポートフォリオ概要）

https://github.com/user-attachments/assets/76ca9e72-497c-4034-9b07-0d92cdc142cc

> 全体像・実アプリのハイライト・設計の 3 つの軸・今後の方向性を 35 秒にまとめています（音声あり／無音でも字幕だけで完結）。

<details>
<summary><strong>🎬 個別プロダクトの 30 秒デモも見る</strong>（Moodlay / ミーティングコパイロット）</summary>

#### Moodlay（30 秒）
https://github.com/user-attachments/assets/2f2b1759-0e39-4f07-891c-b473a6c48853

> ライブ見本・AI 提案・実機プレビュー調整・OBS 出力から、コスト防御と緊急停止の全体像まで。→ [設計解説を読む](./projects/moodlay.md)

#### ミーティングコパイロット（30 秒）
https://github.com/user-attachments/assets/c5c2f792-3440-43f4-9a68-c8978d10273b

> PC 内完結の録音・文字起こし・話者分離から、明示操作時のみ外部 AI へ送る要約／チャットまで。→ [設計解説を読む](./projects/meeting-copilot.md)

</details>

---

## 全体像：自分の本番アプリを、自作の品質ゲートと運用基盤で守る

単発のアプリではなく、**「テストで壊れにくさを確かめ、本番で異常があればすぐ止血する」** 運用の流れを個人プロジェクト間でつないでいます。

```mermaid
flowchart LR
  Dev["開発 / PR"] --> Gate["iac-e2e-cli\nテストを自動で回し\nテストの弱化も防ぐ"]
  Gate -->|"テスト合格後に\n人の承認で本番へ"| Prod["Moodlay\n本番Webアプリ\n(Google Cloud)"]
  Prod -->|"予算を超えたら\nAIだけ自動停止"| Budget["コスト上限の守り\n(サイト本体は継続)"]
  Prod -->|"異常を検知して通知"| SRE["sre-agent-pack\n緊急停止の承認基盤\n(別クラウドで分離)"]
  SRE -->|"承認カードを送信"| Human["運用者\n(Discordで承認)"]
  Human -->|"確認後にAIだけ停止"| Prod
```

---

## プロジェクト一覧

時間がない場合は、**★マークの 4 つ**からご覧いただくと全体像がつかみやすいです。

### 主軸プロジェクト（本番運用・止血基盤・品質ゲート・実測検証）

| プロジェクト | 期間 | 一言でいうと | 主な技術 | 詳細 |
|---|---|---|---|---|
| **★ Moodlay** | 2026/11〜<br>（12/31公開予定） | 安全なリリース運用とコスト暴走・緊急停止まで備えた配信者向け Web アプリ | TypeScript, Cloud Run, Terraform, Vertex AI, OneFlow, WIF | [読む（動画あり）](./projects/moodlay.md) |
| **★ sre-agent-pack** | 2026/12〜<br>（段階開発中） | 押し間違いや偽通知でも誤動作しない、別クラウド分離の Discord 1 タップ緊急止血基盤 | TypeScript, Hono, Cloudflare Workers, Durable Objects, WIF | [読む](./projects/sre-agent-pack.md) |
| **★ iac-e2e-cli** | 2026/12〜 | テスト環境の準備〜後片付けを自動化し、テストの弱化も機械検出する E2E CLI | TypeScript, Vitest, Playwright, Gherkin, Cloud Run, WIF | [読む](./projects/iac-e2e-cli.md) |
| **★ ミーティングコパイロット** | 2026/12〜<br>（開発中） | 設計レビュー・実測・障害注入テストで安全性を固めたローカル完結の議事録アプリ | Tauri v2, Rust, React, Whisper, Ollama | [読む（動画あり）](./projects/meeting-copilot.md) |

### その他のプロジェクト（データ整合性・マルチエージェント協調）

| プロジェクト | 期間 | 一言でいうと | 主な技術 | 詳細 |
|---|---|---|---|---|
| **cite-vault** | 2026/12〜 | 複数リポとメモを横断し、出典付きで返すマルチテナント対応の調査基盤 | TypeScript, Next.js, Hono, Drizzle, PostgreSQL (RLS), Cloud Run, MCP | [読む](./projects/cite-vault.md) |
| **思考ボード** | 2026/10〜 | 人と複数の AI エージェントが衝突せずに同じボードを編集できるローカル思考整理ツール | TypeScript, React, Express, SQLite, MCP, Zod | [読む](./projects/thinking-board.md) |

---

## 設計・検証で大切にしている 3 つのこと

1. **推測せず、実測と前提から「作らないもの」まで決める**  
   端末性能や運用リスクを確かめたうえで、軽量構成や責務の切り分けを選びます（[ミーティングコパイロット](./projects/meeting-copilot.md) / [Moodlay](./projects/moodlay.md)）。
2. **人の注意力に頼らず、仕組みで安全境界を守る**  
   外部送信・本番リリース・緊急停止・テスト改変など、事故につながる境界は CI や権限分離で止めます（[sre-agent-pack](./projects/sre-agent-pack.md) / [iac-e2e-cli](./projects/iac-e2e-cli.md)）。
3. **障害・復旧・データ保全まで最初に組み込んで確かめる**  
   障害注入・復元リハーサル・欠損の自動修復など、壊れたときの動きまで検証します（[思考ボード](./projects/thinking-board.md) / [cite-vault](./projects/cite-vault.md)）。

---

## クラウド非依存の設計パターンと学習方針

GCP・Cloudflare を中心に実装していますが、**特定のクラウドに依存しない設計原則（鍵レス認証・最小権限・コスト多層防御・IaC）** を重視しています。

| 設計パターン | 本ポートフォリオでの実装（GCP / Cloudflare） | AWS での対応構成 |
|---|---|---|
| **鍵を持たない CI/CD 認証** | Workload Identity Federation (WIF) | GitHub OIDC + IAM Role |
| **予算超過時の自動停止** | Billing Budget → Pub/Sub → Eventarc | AWS Budgets → SNS → Lambda |
| **コンテナのサーバレス運用** | Cloud Run + 最小権限 SA | ECS Fargate / App Runner + IAM Role |
| **構成のコード化** | Terraform | Terraform |

実践と並行し、クラウドからネットワーク・OS へ掘り下げる **トップダウン方式** で基礎を体系化しています。
- **現在**: AWS Solutions Architect - Associate（AWS SAA）に向けて学習中
- **今後**: CCNA・LPIC による下位層の強化、および運用ツール開発に向けた **Go 言語** の習得を予定
