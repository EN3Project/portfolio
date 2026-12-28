<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Engineering Portfolio — Cloud / SRE: Build to Run. Design to Stop." src="./assets/hero-light.svg" width="100%" />
</picture>

<br />

Cloud / SRE を目指し、個人プロダクトを実戦の場として設計と検証を積み上げています。  
気になる深さに合わせて読める **3 階層構成**（トップ → `projects/` 設計解説 → `deep-dive/` 実測・ADR）です。<sub>※公開前プロダクト保護のため、ソースコードや実環境識別子は非掲載です。</sub>

---

## 設計・開発のスタンス

「技術が好きで自作して試すこと」と「本番で無理のない最小構成に落とすこと」の両方を大切にしています。

1. **運用・コスト・復旧まで最初の設計に入れる**  
   機能と同時にコスト上限・緊急停止・稼働中バックアップと復元リハーサルまで組み込み、公開後も破綻しない状態を目指します（[Moodlay](./projects/moodlay.md) / [思考ボード](./projects/thinking-board.md)）。
2. **実測とリスクから「作らないもの」を先に決める**  
   端末実測や敵対的設計レビューに基づき、過剰設計を避けてトレードオフと再検討条件を言語化します（[ミーティングコパイロット](./projects/meeting-copilot.md) / [思考ボード](./projects/thinking-board.md)）。
3. **人の「気をつける」に頼らず、仕組みで安全境界を守る**  
   テスト弱化の機械検出・通信経路の CI 強制・DB 層の `FORCE RLS`・単回消費ガードなど、うっかりが事故にならない構造を先に作ります（[iac-e2e-cli](./projects/iac-e2e-cli.md) / [cite-vault](./projects/cite-vault.md) / [sre-agent-pack](./projects/sre-agent-pack.md)）。
4. **AI に叩き台を出させ、レビューと検証でブラッシュアップする**  
   AI エージェントに複数の設計案や実装の叩き台を作らせたうえで、敵対的レビューや実測・障害注入を通じて削り込み、納得できる状態まで仕上げています（[開発・レビュー体制の詳細](./deep-dive/dev-workflow.md)）。

---

## まず 35 秒で観る

https://github.com/user-attachments/assets/76ca9e72-497c-4034-9b07-0d92cdc142cc

> 全体像・実アプリのハイライト・設計の軸・今後の方向性を 35 秒にまとめています（音声あり／無音でも字幕だけで完結）。

<details>
<summary><strong>個別プロダクトの 30 秒デモを観る</strong>（Moodlay / ミーティングコパイロット）</summary>

#### Moodlay（30 秒）
https://github.com/user-attachments/assets/2f2b1759-0e39-4f07-891c-b473a6c48853

> ライブ見本・AI 3 案提案・実機プレビュー調整・OBS 出力から、コスト防御と緊急停止の全体像まで。→ [設計](./projects/moodlay.md) ／ [詳細](./deep-dive/moodlay-ops.md)

#### ミーティングコパイロット（30 秒）
https://github.com/user-attachments/assets/c5c2f792-3440-43f4-9a68-c8978d10273b

> PC 内完結の録音・文字起こし・話者分離から、明示操作時のみ外部 AI へ送る要約／チャット、LLM 4 択設定まで。→ [設計](./projects/meeting-copilot.md) ／ [詳細](./deep-dive/meeting-copilot-benchmarks.md)

</details>

---

## 全体像：自分の本番アプリを、自作の品質ゲートと止血基盤で守る

単発のアプリではなく、**「出す前にテスト弱化を止め、本番で異常が起きても AI だけ止めて Web 本体は生き続ける」** 運用フローをプロジェクト間でつないでいます。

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

## プロジェクト

まずは **主軸の 4 つ** からご覧いただくと全体像がつかみやすいです。

### 主軸（本番運用・止血基盤・品質ゲート・実測検証）

| プロジェクト | 概要と守りの要点 | 主な技術 | 読む |
|---|---|---|---|
| **Moodlay**<br><sub>2026/11〜（12/31 公開予定）</sub> | 配信者向け CSS 生成 Web アプリ。OneFlow・鍵レス認証・3 層コスト防御・60 秒フェイルクローズ停止まで設計 | TypeScript, Hono, React, Cloud Run, Terraform, Vertex AI, WIF | [設計](./projects/moodlay.md)<br>[詳細](./deep-dive/moodlay-ops.md) |
| **sre-agent-pack**<br><sub>2026/12〜（段階開発中）</sub> | 別クラウド分離の Discord 1 タップ緊急止血基盤。自由文排除・単回消費・逆照会・`unknown` 保留で誤動作を防ぐ | TypeScript, Hono, Cloudflare Workers, Durable Objects, WIF | [設計](./projects/sre-agent-pack.md)<br>[詳細](./deep-dive/sre-agent-pack-adr008.md) |
| **iac-e2e-cli**<br><sub>2026/12〜</sub> | 宣言的・冪等な E2E 品質ゲート CLI。IR 差分でテスト弱化を検出し、state 先書きで後片付け漏れを防ぐ | TypeScript, Vitest, Playwright, Gherkin, Cloud Run, WIF | [設計](./projects/iac-e2e-cli.md)<br>[詳細](./deep-dive/iac-e2e-cli-design.md) |
| **ミーティングコパイロット**<br><sub>2026/12〜（開発中）</sub> | PC 内完結の議事録アプリ。単一送信ゲート・8GB Mac 実測・6 種障害注入・`kill -9` 90 回で安全性を検証 | Tauri v2, Rust, React, Whisper, Ollama | [設計](./projects/meeting-copilot.md)<br>[詳細](./deep-dive/meeting-copilot-benchmarks.md) |

### その他（データ整合性・マルチエージェント協調）

| プロジェクト | 概要と守りの要点 | 主な技術 | 読む |
|---|---|---|---|
| **cite-vault**<br><sub>2026/12〜</sub> | 複数リポとメモを横断する出典付き Read-Only 調査基盤。`FORCE RLS`・4 重ハルシネーション対策・SHA 照合の自己修復 | TypeScript, Next.js, Hono, Drizzle, PostgreSQL (RLS), Cloud Run, MCP | [設計](./projects/cite-vault.md)<br>[詳細](./deep-dive/cite-vault-integrity.md) |
| **思考ボード**<br><sub>2026/10〜</sub> | 人と複数 AI エージェントの協調ボード。期限付きロック（`work_claims`）・稼働中バックアップ・復元リハーサルを整備 | TypeScript, React, Express, SQLite, MCP, Zod | [設計](./projects/thinking-board.md)<br>[詳細](./deep-dive/thinking-board-ops.md) |

---

## クラウド非依存の設計パターンと学習方針

GCP・Cloudflare を中心に実装していますが、**鍵レス認証・最小権限・コスト多層防御・IaC** といった特定のクラウドに閉じない原則を重視しています。

| 設計パターン | 本ポートフォリオでの実装（GCP / Cloudflare） | AWS での対応構成 |
|---|---|---|
| **鍵を持たない CI/CD 認証** | Workload Identity Federation (WIF) | GitHub OIDC + IAM Role |
| **予算超過時の自動停止** | Billing Budget → Pub/Sub → Eventarc | AWS Budgets → SNS → Lambda |
| **コンテナのサーバレス運用** | Cloud Run + 最小権限 SA | ECS Fargate / App Runner + IAM Role |
| **構成のコード化** | Terraform | Terraform |

実践と並行し、クラウドからネットワーク・OS へ掘り下げる **トップダウン方式** で基礎を体系化しています。

- **現在**: AWS Solutions Architect - Associate（AWS SAA）に向けて学習中
- **今後**: CCNA・LPIC による下位層の強化、および運用ツール開発に向けた **Go 言語** の習得を予定
