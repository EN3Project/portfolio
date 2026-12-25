# iac-e2e-cli — 技術詳細・IR 設計とインフラ流用パターン（Deep Dive）

[← プロジェクト概要に戻る](../projects/iac-e2e-cli.md) | [← トップに戻る](../README.md)

---

## 1. IR（中間表現）によるテスト弱化の機械検出

`.feature`（Gherkin）をステップ辞書・要素カタログで展開し、環境に依存しない正規化 JSON（IR）へコンパイルします。

### `check-change` が検出する「弱化」の分類
| 弱化の種類 | 判定基準（base IR vs head IR） |
|---|---|
| シナリオの削除 | base にある受け入れ条件 ID が head にない |
| アサーションの削除 | 同一 ID のシナリオで `kind: 'assertion'` の操作が減った |
| アサーションの緩和 | 引数の変化（例：`equals: 3` → `equals: 1`、`equals` → `contains`） |
| 待ち時間の延長 | `timeoutMs` が増えた |
| 草案への格下げ | `@draft` タグが付いた |
| 重要経路の解除 | `@critical` タグが外れた |

- 弱化かどうかに関わらず、E2E 定義・設定・ツール本体のバージョン変更があれば PR 本文の根拠セクションを必須とし、欠落していれば終了コード `4` で CI を落とします。

---

## 2. 宣言的定義のサンプル（`resources.yaml`）

```yaml
resources:
  ai_mock:                             # 決定的な応答を返すモックサーバー
    type: mock.http
    with:
      routes:
        - method: POST
          path: /generate
          response: { status: 200, bodyFile: mocks/sample-response.json }

  app:                                 # 手元でアプリを起動（配列指定でシェルを介さない）
    type: process
    with:
      command: [pnpm, start]
      env:
        AI_ENDPOINT: ${{ resources.ai_mock.url }}
      healthcheck: { url: http://127.0.0.1:3000/healthz, timeoutMs: 30000 }

  dev_app:                             # クラウドの使い捨て非公開 dev（Cloud Run）
    type: gcp.cloudrun.service
    with:
      project: ${{ vars.gcpProject }}
      region: asia-northeast1
      image: ${{ vars.image }}
```

- **2 つの実行モード**: `resources` を持つ環境はツールが作って消し、`resources` を持たない既存環境は `tags`（例：`@critical and @readonly`）で安全なシナリオのみ実行。
- **対象外シナリオの可視化**: 環境にないリソースを参照するシナリオやタグ不一致のシナリオは黙って飛ばさず、`plan`・JSON・JUnit・`report` に理由つきで出力。

---

## 3. インフラ技術から流用した設計パターン

| 元にしたインフラ技術 | `iac-e2e-cli` での設計・実装 |
|---|---|
| **Terraform `plan -out`** | IR ハッシュをリリースレポートに出し、実行時に `--expect-hash` で照合（承認後の改ざん防止） |
| **K8s Egress / NetworkPolicy** | ブラウザ・HTTP の接続先を `allowedOrigins` に制限（リダイレクトの 2 段目以降や WebSocket もプロキシ層で遮断） |
| **state 先書き ＋ 逆順 destroy** | リソース作成直前に `status: creating` を state へ記録。途中失敗や `SIGINT`/`SIGTERM` でも作成済みリソースを逆順に削除 |
| **鍵レスのクラウド検証（WIF）** | Cloud Run Admin API v2 を `fetch` で直接呼び、WIF 経由の ID トークンを `X-Serverless-Authorization` に付与 |

### 終了コードの設計
| コード | 意味 |
|---|---|
| `0` | すべて成功（`@draft` の失敗は含めない） |
| `1` | シナリオの失敗 |
| `2` | 入力・設定・ステップ照合・ID/タグの誤り |
| `3` | **後片付けの失敗**（`run` ではシナリオ成功より優先して返す） |
| `4` | 関門違反（根拠なし、または `--expect-hash` 不一致） |
| `5` | 環境作成の失敗（作成済みのものを削除してから返却） |

---

## 4. サプライチェーン・秘密情報の防御

- **パッケージ管理（pnpm）**: 幽霊依存の防止、`onlyBuiltDependencies` によるインストールスクリプト制限、`minimumReleaseAge`（公開直後のパッケージ拒否）を適用。
- **秘密情報の扱い**: `secrets` 式は入力欄・HTTP ヘッダー/本文のみに許可し、ログ・JSON 結果では伏せ字化。秘密情報を含むシナリオの失敗時はトレースを取得せず、入力欄を塗りつぶしたスクリーンショットのみ保存。
