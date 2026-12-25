# iac-e2e-cli

[← トップに戻る](../README.md)

- **期間**: 2026年12月〜
- **概要**: E2E テストを宣言的に記述し、IaC と同じ `validate` → `plan` → `apply` → `destroy` のライフサイクルで準備・検証・後片付けまでを冪等に実行する CLI（TypeScript / Vitest / Playwright / OpenAPI）
- **背景**: 過去の課題感から着想を得て、個人でゼロから一から設計・実装した汎用ツールです。AI エージェントがアプリを変更・運用する前提で「**品質ゲートを最初に作り込む**」ことを目的に開発しました。

---

## 中核アーキテクチャ：仕様（`.feature`）→ IR（中間表現）

任意のコードで E2E を書くと「テストをこっそり弱める変更」や「後片付け漏れ」を機械的に検出しづらくなります。そこで、**`.feature`（Gherkin 形式の受け入れ条件）を唯一の正本**とし、YAML のステップ辞書・要素カタログと組み合わせて**決定的な IR（中間表現）**へコンパイルする設計にしました。

```mermaid
flowchart LR
  subgraph Input["宣言的定義 (すべてYAML / Gherkin)"]
    Feature["features/*.feature\n(受け入れ条件 / 正本)"]
    Steps["steps/*.yaml\n(操作とアサーション辞書)"]
    Catalog["catalog/*.yaml\n(ロール・ラベル中心の要素定義)"]
    Res["resources.yaml\n(使い捨て環境・モック定義)"]
  end

  Input -->|"validate → compile"| IR["正規化 IR (中間表現)\n同じ入力から常に同じJSON"]
  IR --> Plan["plan\n作る・検証する・消す内容を可視化"]
  IR --> Run["apply → test → destroy\nstate先書き / 必ず後片付け"]
  IR --> Gate["check-change / report\nbaseとheadのIR差分で弱化を検出"]
```

### なぜ IR（中間表現）を挟むのか

- **テスト弱化の機械検出**: `.feature` を変えずにステップ辞書側でアサーションを消す・`equals` を `contains` に緩める・タイムアウトを延ばすといった変更も、展開後の base / head の IR 比較で確実に検出できます。
- **根拠の強制**: E2E の変更（IR・設定・ツール自体の版更新）があれば PR 本文の根拠セクションを必須とし、根拠がなければ終了コード `4` で CI を落とします。
- **語彙の制限による安全性**: ステップ辞書にシェル実行や任意コードを含めず、要素指定も壊れやすい CSS セレクタ／XPath を除外して `role`・`label`・`text`・`testid` に限定しています。

---

## 宣言的定義のイメージ（サンプル）

```yaml
# resources.yaml（使い捨てテスト環境の宣言例）
resources:
  ai_mock:
    type: mock.http
    with:
      routes:
        - method: POST
          path: /generate
          response: { status: 200, bodyFile: mocks/sample-response.json }

  app:
    type: process
    with:
      command: [pnpm, start]           # 配列指定でシェルを介さない
      env:
        AI_ENDPOINT: ${{ resources.ai_mock.url }}
      healthcheck: { url: http://127.0.0.1:3000/healthz, timeoutMs: 30000 }

  dev_app:                             # クラウドの使い捨て非公開dev（Cloud Run）
    type: gcp.cloudrun.service
    with:
      project: ${{ vars.gcpProject }}
      region: asia-northeast1
      image: ${{ vars.image }}
```

- **2つの実行モード**: `resources` を持つ環境では「ツールが環境を作って消す」、`resources` を持たない環境では「既存環境に対してタグで絞った安全なシナリオだけ流す」両方に対応しています。
- **対象外シナリオの可視化**: 環境にないリソースを参照するシナリオやタグ不一致のシナリオは黙ってスキップせず、`plan`・結果 JSON・JUnit・`report` に理由つきで出力します。

---

## インフラ技術から流用した設計パターン

「使い捨てのテスト環境を作って消す」課題はインフラ技術が既に解いている問題と重なるため、Terraform や Kubernetes の設計パターンを取り込んでいます。

| 元にした考え方 | `iac-e2e-cli` での実装・設計 |
|---|---|
| **Terraform `plan -out`** | コンパイル済み IR のハッシュをリリースレポートに出し、実行時に `--expect-hash` で照合（承認後のテスト改ざんを防止） |
| **K8s Egress / NetworkPolicy** | ブラウザ・HTTP の接続先を `allowedOrigins` に制限（リダイレクトの2段目以降や WebSocket もプロキシ層で遮断） |
| **state 先書き ＋ 逆順 destroy** | リソース作成の**直前**に `status: creating` を state へ記録。作成途中の失敗や `SIGINT` / `SIGTERM` でも作成済みリソースを逆順に削除 |
| **独立した終了コード設計** | テスト失敗は `1`、入力誤りは `2`、**後片付け失敗は `3`**（テスト成功より優先して返す）、関門違反は `4`、環境作成失敗は `5` |
| **鍵レスのクラウド検証（WIF）** | Cloud Run Admin API v2 を `fetch` で直接呼び、WIF 経由の ID トークンを `X-Serverless-Authorization` に付与（長期鍵を扱わない） |

---

## 品質担保とサプライチェーン対策

- **CI 自動化**: GitHub Actions で TypeScript (`strict`) の型検査・ESLint・Vitest 単体/結合テスト・ビルドを自動実行。
- **依存管理の防御**: `pnpm` を採用し、幽霊依存の防止・`onlyBuiltDependencies` によるインストールスクリプト制限・`minimumReleaseAge`（公開直後のパッケージ拒否）を適用。
- **秘密情報の漏洩防止**: `secrets` 式は入力欄・HTTP ヘッダー/本文のみに許可し、ログ・JSON 結果では伏せ字化。秘密情報を含むシナリオの失敗時はトレースを取得せず、入力欄を塗りつぶしたスクリーンショットのみ保存する設計にしています。

---

## あえてやらなかったこと（E2E の限界の明文化）

- **常設インフラの管理はしない** → テスト用の使い捨て環境のみ担当し、本番・常設環境は Terraform に任せる
- **E2E ですべての品質を担保しようとしない** → 決定的な変換ロジックは単体テスト、API 契約は OpenAPI、本番変化は監視・定期実行と層で役割分担する
- **固定時間の `sleep` を語彙に入れない** → 状態が成立するまで自動リトライするアサーションのみ提供し、Flaky テストを構造的に減らす
