# Engineering Portfolio — Cloud / SRE

作って終わりにしない。  
AI 機能を持つアプリの開発から、テストの品質ゲート、課金暴走の防御、スマホ 1 タップの緊急止血まで。  
**1 人でも安心して回し続けられる仕組み**を、個人プロダクト同士をつなぎながら設計・検証しています。

> 気になる深さに合わせて読める **3 階層構成** です（公開前プロダクト保護のため、ソースコードや実環境識別子は非掲載です）。  
> **① トップ（このページ）** 全体像と目次（1 分） ／ **② `projects/`** 設計判断・構成図・30 秒デモ ／ **③ `deep-dive/`** 実測データ・障害注入・ADR 抜粋

---

## まず 35 秒で観る

https://github.com/user-attachments/assets/76ca9e72-497c-4034-9b07-0d92cdc142cc

> 全体像・実アプリのハイライト・設計の 3 つの軸・今後の方向性を 35 秒にまとめています（音声あり／無音でも字幕だけで完結）。

<details>
<summary><strong>個別プロダクトの 30 秒デモを観る</strong>（Moodlay / ミーティングコパイロット）</summary>

#### Moodlay（30 秒）
https://github.com/user-attachments/assets/2f2b1759-0e39-4f07-891c-b473a6c48853

> 4 世界観のライブ見本・AI 3 案同時提案・実機プレビュー調整・OBS 出力から、コスト防御と緊急停止の全体像まで。  
> → [設計解説（projects/moodlay.md）](./projects/moodlay.md) ／ [技術詳細（deep-dive/moodlay-ops.md）](./deep-dive/moodlay-ops.md)

#### ミーティングコパイロット（30 秒）
https://github.com/user-attachments/assets/c5c2f792-3440-43f4-9a68-c8978d10273b

> PC 内完結の録音・文字起こし・話者推定リネームから、明示操作時のみ外部 AI へ送る要約／チャット、LLM 4 択設定まで。  
> → [設計解説（projects/meeting-copilot.md）](./projects/meeting-copilot.md) ／ [実測・障害注入（deep-dive/meeting-copilot-benchmarks.md）](./deep-dive/meeting-copilot-benchmarks.md)

</details>

---

## 全体像：本番アプリを、自作の品質ゲートと別クラウド止血基盤で守る

単発のアプリではなく、**「出す前にテスト弱化を止め、本番で異常が起きても AI だけ止めて Web 本体は生き続ける」** 運用フローを個人プロジェクト間でつないでいます。

```mermaid
flowchart LR
  Dev["開発 / PR"] --> Gate["iac-e2e-cli\nテストを自動で回し\nテストの弱化も防ぐ"]
  Gate -->|"テスト合格後に\n人の承認で本番へ"| Prod["Moodlay\n本番Webアプリ\n(Google Cloud)"]
  Prod -->|"予算を超えたら\nAIだけ自動停止"| Budget["コスト上限の守り\n(サイト本体は継続)"]
  Prod -->|"異常を検知して通知"| SRE["sre-agent-pack\n緊急停止の承認基盤\n(別クラウドで分離)"]
  SRE -->|"承認カードを送信"| Human["運用者\n(Discordで承認)"]
  Human -->|"確認後にAIだけ停止"| Prod
```

- **出す前に止める（`iac-e2e-cli`）** — 仕様から生成した中間データの差分でテスト弱化を機械検出し、合格版だけを人のタグ承認で本番へ昇格。
- **課金暴走を止める（`Moodlay`）** — アプリ上限・Spend Cap・Billing Budget の 3 層で守り、異常時は Vertex AI だけを停止（手動調整や OBS 出力は継続）。
- **別クラウドから止血する（`sre-agent-pack`）** — 本番障害に巻き込まれない Cloudflare Workers から自由文なしの Discord 承認カードを送り、押し間違いや偽通知を防ぎながら 1 タップで止血。

---

## プロジェクト

まずは **主軸の 4 つ** からご覧いただくと、リリース基盤・止血・品質ゲート・実測検証の全体像がつかみやすいです。

### 主軸プロジェクト（本番運用・止血基盤・品質ゲート・実測検証）

| プロジェクト | 何を作り、どう守ったか | 主な技術 | 読む |
|---|---|---|---|
| **Moodlay**<br><sub>2026/11〜（12/31 公開予定）</sub> | 配信者向け CSS 生成 Web アプリ。OneFlow・鍵レス認証（WIF）・3 層コスト防御・60 秒フェイルクローズの緊急停止まで一貫設計 | TypeScript, Hono, React, Cloud Run, Terraform, Vertex AI, WIF | [設計（動画）](./projects/moodlay.md)<br>[詳細](./deep-dive/moodlay-ops.md) |
| **sre-agent-pack**<br><sub>2026/12〜（段階開発中）</sub> | 別クラウド分離の Discord 1 タップ緊急止血基盤。自由文排除・単回消費・逆照会・`unknown` 保留で押し間違いや偽通知を構造防御 | TypeScript, Hono, Cloudflare Workers, Durable Objects, WIF | [設計](./projects/sre-agent-pack.md)<br>[ADR-008](./deep-dive/sre-agent-pack-adr008.md) |
| **iac-e2e-cli**<br><sub>2026/12〜</sub> | 宣言的・冪等な E2E 品質ゲート CLI。IR 差分でテスト弱化を機械検出し、state 先書き＋独立終了コードで後片付け漏れを防ぐ | TypeScript, Vitest, Playwright, Gherkin, Cloud Run, WIF | [設計](./projects/iac-e2e-cli.md)<br>[詳細](./deep-dive/iac-e2e-cli-design.md) |
| **ミーティングコパイロット**<br><sub>2026/12〜（開発中）</sub> | 録音・文字起こし・話者分離が PC 内完結の議事録アプリ。単一送信ゲート・8GB Mac 実測・6 種障害注入・`kill -9` 90 回で検証 | Tauri v2, Rust, React, Whisper, Ollama | [設計（動画）](./projects/meeting-copilot.md)<br>[実測](./deep-dive/meeting-copilot-benchmarks.md) |

### その他のプロジェクト（データ整合性・マルチエージェント協調）

| プロジェクト | 何を作り、どう守ったか | 主な技術 | 読む |
|---|---|---|---|
| **cite-vault**<br><sub>2026/12〜</sub> | 複数リポとメモを横断し出典付きで返す Read-Only 調査基盤。全テーブル `FORCE RLS`・4 重ハルシネーション対策・Git blob SHA 照合による自己修復 | TypeScript, Next.js, Hono, Drizzle, PostgreSQL (RLS), Cloud Run, MCP | [設計](./projects/cite-vault.md)<br>[詳細](./deep-dive/cite-vault-integrity.md) |
| **思考ボード**<br><sub>2026/10〜</sub> | 人と複数 AI エージェントが衝突せず協調編集できるローカル整理ツール。期限付きロック（`work_claims`）・稼働中バックアップ・復元リハーサルまで整備 | TypeScript, React, Express, SQLite, MCP, Zod | [設計](./projects/thinking-board.md)<br>[詳細](./deep-dive/thinking-board-ops.md) |

---

## 設計・検証で大切にしている 3 つのこと

1. **推測せず、実測と前提から「作らないもの」まで決める**  
   端末性能や運用リスクを確かめたうえで、軽量構成や責務の切り分けを選びます（[ミーティングコパイロット](./projects/meeting-copilot.md) / [Moodlay](./projects/moodlay.md)）。
2. **人の注意力に頼らず、仕組みで安全境界を守る**  
   外部送信・本番リリース・緊急停止・テスト改変など、事故につながる境界は CI や権限分離で機械的に止めます（[sre-agent-pack](./projects/sre-agent-pack.md) / [iac-e2e-cli](./projects/iac-e2e-cli.md)）。
3. **障害・復旧・データ保全まで最初に組み込んで確かめる**  
   障害注入・復元リハーサル・欠損の自動修復など、壊れたときの動きまで実機で検証します（[思考ボード](./projects/thinking-board.md) / [cite-vault](./projects/cite-vault.md)）。

---

## 特定のクラウドに閉じない設計パターンと学習方針

GCP・Cloudflare を中心に実装していますが、**鍵レス認証・最小権限・コスト多層防御・IaC** といったクラウド非依存の設計原則を重視しています。

| 設計パターン | 本ポートフォリオでの実装（GCP / Cloudflare） | AWS での対応構成 |
|---|---|---|
| **鍵を持たない CI/CD 認証** | Workload Identity Federation (WIF) | GitHub OIDC + IAM Role |
| **予算超過時の自動停止** | Billing Budget → Pub/Sub → Eventarc | AWS Budgets → SNS → Lambda |
| **コンテナのサーバレス運用** | Cloud Run + 最小権限 SA | ECS Fargate / App Runner + IAM Role |
| **構成のコード化** | Terraform | Terraform |

実践と並行し、クラウドからネットワーク・OS へ掘り下げる **トップダウン方式** で基礎を体系化しています。

- **現在**: AWS Solutions Architect - Associate（AWS SAA）に向けて学習中
- **今後**: CCNA・LPIC による下位層の強化、および運用ツール開発に向けた **Go 言語** の習得を予定
