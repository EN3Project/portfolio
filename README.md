# Engineering Portfolio（Cloud / SRE）

将来的には SRE・クラウドエンジニアを目指しています。  
このリポジトリでは、非公開で開発・運用している個人プロジェクトについて、ソースコードではなく **「なぜそう設計したか」「どうやって安全に運用するか」** をまとめています。

> **Note**: 公開前プロダクトおよび非公開リポジトリの保護のため、ソースコードや実環境の識別子は掲載していません。  
> このリポジトリは **3 階層構成**（①このトップページ → ②各プロジェクトの設計解説 `projects/` → ③実測データ・ADR 抜粋 `deep-dive/`）になっているため、気になる箇所だけ深掘りして読めます。

---

## 全体像：自分の本番アプリを、自作の品質ゲートと運用基盤で守る

単発のアプリを作って終わりにするのではなく、**「テストで壊れにくさを確かめ、本番で異常があればすぐ止血できる」** 一連の仕組みを個人プロジェクト同士でつないで運用しています。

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

## 設計・開発で大切にしていること

### 1. 前提と課題から「作らないもの」まで見極める
何でも機能を増やすのではなく、端末の性能や安全に保証できる範囲を確かめたうえで、やらないことをはっきり決めるようにしています。
- 8GB メモリの PC で処理速度を実測し、大きい AI モデルではなく実用速度の出る軽量モデルを選択（[ミーティングコパイロット](./projects/meeting-copilot.md)）
- 予算超過時もサイト全体を止めず、課金が膨らみやすい AI 部分だけを切り離して止める設計（[Moodlay](./projects/moodlay.md)）
- 既存ツールの再発明を避け、「GitHub を置き換えない」「脆弱性スキャナを自作しない」など境界を明文化（[cite-vault](./projects/cite-vault.md) / [sre-agent-pack](./projects/sre-agent-pack.md)）

### 2. AI と人の役割を切り分け、仕組みで安全に使う
AI に実装や調査を手伝ってもらいつつ、「気をつけて使う」ではなく **間違えようとしても仕組み側が止める設計** を意識しています。
- 外部へデータを送る経路を 1 箇所に集約し、明示操作まで通信ゼロ・最終シークレットスキャン・CI での迂回禁止を強制（[ミーティングコパイロット](./projects/meeting-copilot.md)）
- 本番の緊急停止やリリース承認、コスト上限は AI 自身が書き換えられない位置に分離（[Moodlay](./projects/moodlay.md) / [sre-agent-pack](./projects/sre-agent-pack.md)）
- テストをこっそり弱める変更を自動で検出し、理由のない変更を CI で止める（[iac-e2e-cli](./projects/iac-e2e-cli.md)）

### 3. 運用・保守まで最初から設計する
「作って動かす」だけでなく、壊れたときの復旧・コスト暴走の防止・データの保全まで最初に組み込むことを心がけています。
- 予算超過時の自動停止、デプロイ不要の緊急停止、OneFlow ベースのリリースフローと鍵を持たない認証、手順書と訓練（[Moodlay](./projects/moodlay.md) / [sre-agent-pack](./projects/sre-agent-pack.md)）
- わざと障害を起こして「文字起こしが落ちても録音が止まらない」ことを実測検証（[ミーティングコパイロット](./projects/meeting-copilot.md)）
- 稼働中バックアップと復元リハーサル、データ破損を自動検出して直す仕組み（[思考ボード](./projects/thinking-board.md) / [cite-vault](./projects/cite-vault.md)）

---

## プロジェクト一覧

時間がない場合は、**★マークの 4 プロジェクト**（クラウド運用・品質ゲート・緊急止血の 3 つ＋AI 駆動開発と実測検証の代表作 1 つ）からご覧いただくと全体像がつかみやすいです。  
各ページ末尾から `deep-dive/` の技術詳細・実測データへ進めます。

### 主軸プロジェクト（本番運用・品質ゲート・止血基盤・AI 駆動開発）

| プロジェクト | 期間 | 一言でいうと | 主な技術 | 詳細 |
|---|---|---|---|---|
| **★ Moodlay** | 2026/11〜<br>（12/31公開予定） | OneFlow リリース運用とコスト暴走・緊急停止まで備えた配信者向け Web アプリの運用基盤 | TypeScript, Cloud Run, Terraform, Vertex AI, OneFlow, WIF | [読む（デモ動画）](./projects/moodlay.md) |
| **★ sre-agent-pack** | 2026/12〜<br>（段階開発中） | 押し間違いや偽通知でも誤動作しない、Discord 1タップ承認の緊急止血基盤 | TypeScript, Hono, Cloudflare Workers, Durable Objects, WIF | [読む](./projects/sre-agent-pack.md) |
| **★ iac-e2e-cli** | 2026/12〜 | テスト環境の準備から後片付けまでを冪等にこなし、テストの弱化も防ぐ E2E CLI | TypeScript, Vitest, Playwright, Gherkin, Cloud Run, WIF | [読む](./projects/iac-e2e-cli.md) |
| **★ ミーティングコパイロット** | 2026/12〜<br>（開発中） | 設計・レビュー主導の AI 駆動開発で作り、実測と障害注入で固めたローカル完結の議事録アプリ | Tauri v2, Rust, React, Whisper, Ollama | [読む（デモ動画）](./projects/meeting-copilot.md) |

### その他のプロジェクト（データ整合性・マルチエージェント協調）

| プロジェクト | 期間 | 一言でいうと | 主な技術 | 詳細 |
|---|---|---|---|---|
| **cite-vault** | 2026/12〜 | 作業エージェントの隣で複数リポ＋社外メモを横断調査し、AI を一段挟んで出典付きで返すマルチテナント対応ナレッジ基盤 | TypeScript, Next.js, Hono, Drizzle, PostgreSQL (RLS), Cloud Run, MCP | [読む](./projects/cite-vault.md) |
| **思考ボード** | 2026/10〜 | 人と複数の AI エージェントが衝突せずに同じボードを編集できるローカル思考整理ツール | TypeScript, React, Express, SQLite, MCP, Zod | [読む](./projects/thinking-board.md) |

---

## 興味のある分野

- **AI 時代の安全境界づくり**: 人の注意力に頼らず、権限分離や自動チェックで事故を未然に防ぐ仕組み
- **少人数でも破綻しないクラウド運用**: コスト上限、緊急停止、鍵レス認証、手順書と訓練の設計
- **データ整合性と信頼性**: マルチテナント分離、バックアップ・復旧、障害注入による検証
- **品質保証の仕組み化**: E2E テストやレビューの自動化など、人が頑張らなくて済む基盤づくり
- **インフラ・運用ツール開発（Go 言語）**: クラウド基盤や運用 CLI 開発への関心から、Go 言語の習得にも興味あり

---

## 学習方針・マルチクラウドへの応用（トップダウン方式）

個人開発では GCP・Cloudflare を中心に構築していますが、**特定のクラウドに依存しない設計原則（鍵レス認証・最小権限・コスト多層防御・Terraform による IaC）** を重視しています。

| 設計パターン | 本ポートフォリオでの実装（GCP / Cloudflare） | AWS での対応構成 |
|---|---|---|
| **鍵を持たない CI/CD 認証** | Workload Identity Federation (WIF) | GitHub OIDC + IAM Role |
| **予算超過時の自動停止** | Billing Budget → Pub/Sub → Eventarc | AWS Budgets → SNS → Lambda |
| **コンテナのサーバレス運用** | Cloud Run + 最小権限 SA | ECS Fargate / App Runner + IAM Role |
| **構成のコード化** | Terraform | Terraform |

現在は実践と並行して、体系的な基礎知識を **トップダウン方式（クラウド → ネットワーク・OS）** で固めています。

1. **現在**: AWS Solutions Architect - Associate（AWS SAA）取得に向けて学習中
2. **今後**: CCNA・LPIC 等へ進み、ネットワーク・Linux / OS の下位層まで知識を深掘り予定
