# iac-e2e-cli（宣言的・冪等 E2E テスト CLI）

[← トップに戻る](../README.md)

- **期間**: 2026年12月〜
- **何を作ったか**: E2E テストを「仕様どおりに宣言して書く」ことで、テスト環境の準備から検証・後片付けまでを毎回同じ状態で実行できる CLI ツール（TypeScript / Vitest / Playwright / OpenAPI）
- **一番工夫したこと**: **「前回のテストのゴミが残って不安定になる」「AI や人がテストをこっそり弱めて通してしまう」** という E2E 特有の 2 大課題を、インフラ管理（IaC）の考え方を取り入れて仕組みで解決しました。

---

## 全体の流れ（仕様からテストを作り、準備〜後片付けまで一貫管理）

Terraform のような IaC ツールと同じ **`plan`（確認）→ `apply`（準備）→ `test`（検証）→ `destroy`（後片付け）** の流れを E2E テストに持ち込んでいます。

```mermaid
flowchart LR
  Spec["仕様と環境定義\n(.feature + YAML)"] --> Compile["検証・変換\n(共通の中間データ化)"]
  Compile --> Plan["plan\n何を作って検証し消すか確認"]
  Compile --> Run["apply → test → destroy\n準備・検証・必ず後片付け"]
  Compile --> Gate["変更チェック\nテストの弱化を自動検出"]
```

---

## 主な設計判断と理由

### 1. 「テストをこっそり弱める変更」を機械的に見つける
コードで自由に E2E テストを書くと、通らないテストのアサーションを消したり待ち時間を延ばしたりしてもレビューで見落としがちです。  
そこで、仕様書（`.feature`）と操作辞書（YAML）を**決まった形式の中間データ（IR）に変換**し、変更前後の差分を比べることで「テストの削除・条件の緩和・タイムアウト延長」を自動で検出できるようにしました。E2E を変えるときは PR に理由を書くことを必須にし、理由がなければ CI で止めます。

### 2. 途中で失敗しても「後片付け漏れ」を見逃さない
E2E テストが不安定になる最大の原因は、前回のテストデータや使い捨てサーバーが消し残ることです。  
そのため、リソースを作る**直前**に記録を残し、テストが落ちても強制終了されても必ず逆順に後片付けを走らせます。さらに、**テスト自体が通っていても後片付けに失敗したら専用のエラーコードで落とす**ことで、ゴミの放置を確実に気づけるようにしました。

### 3. 既存のインフラ技術の「定番パターン」をそのまま活かす
「使い捨ての環境を作って検証し、消す」仕組みはクラウドインフラの世界で既に解かれている問題が多いため、Terraform や Kubernetes の定番パターンを取り込んでいます。

<details>
<summary>技術的な詳細を見る（YAML 定義サンプル・インフラ技術の流用・セキュリティ対策）</summary>

#### 宣言的テスト環境（`resources.yaml`）のサンプル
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

  dev_app:                             # クラウドの使い捨て非公開dev（Cloud Run）
    type: gcp.cloudrun.service
    with:
      project: ${{ vars.gcpProject }}
      region: asia-northeast1
      image: ${{ vars.image }}
```

#### インフラ技術から流用した設計パターン
| 元にした考え方 | `iac-e2e-cli` での実装・設計 |
|---|---|
| **Terraform `plan -out`** | 中間データ（IR）のハッシュをレポートに出し、実行時に `--expect-hash` で照合（承認後のテスト改ざんを防止） |
| **K8s Egress / NetworkPolicy** | ブラウザ・HTTP の接続先を `allowedOrigins` に制限（リダイレクトの 2 段目以降や WebSocket もプロキシ層で遮断） |
| **state 先書き ＋ 逆順 destroy** | 作成直前に `status: creating` を state へ記録。失敗や `SIGINT`/`SIGTERM` でも作成済みリソースを逆順に削除 |
| **独立した終了コード** | テスト失敗=`1`、入力誤り=`2`、**後片付け失敗=`3`**（テスト成功より優先）、関門違反=`4`、環境作成失敗=`5` |
| **鍵レスのクラウド検証（WIF）** | Cloud Run Admin API v2 を `fetch` で直接呼び、WIF 経由の ID トークンを `X-Serverless-Authorization` に付与 |

#### サプライチェーン・秘密情報対策
- `pnpm` の幽霊依存防止・`onlyBuiltDependencies`・`minimumReleaseAge`（公開直後のパッケージ拒否）を適用。
- `secrets` は入力欄や HTTP ヘッダー/本文のみに許可し、ログ・JSON 結果では伏せ字化。秘密情報を含むシナリオの失敗時はトレースを取らず、入力欄を塗りつぶしたスクリーンショットのみ保存。

</details>

---

## あえてやらなかったこと

- **本番や常設インフラの管理はしない**: テスト用の使い捨て環境だけを担当し、長く使う環境は Terraform に任せます。
- **E2E ですべてを確かめようとしない**: 決定的な変換は単体テスト、API 契約は OpenAPI と役割分担しています。
- **固定時間の `sleep` を語彙に入れない**: 状態が揃うまで自動で待ち直す仕組みだけを提供し、不安定なテストを防ぎます。
