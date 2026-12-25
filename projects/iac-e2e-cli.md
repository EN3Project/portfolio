# iac-e2e-cli

[← トップに戻る](../README.md)

- **期間**: 2026年12月〜
- **概要**: E2Eテストを宣言的に書き、`plan`・`apply`・`destroy` の流れで準備から検証・後片付けまで実行するCLI（TypeScript / Vitest / Playwright）
- **背景**: 実務での課題感から着想を得て、既存のコードは一切使わず、個人でゼロから設計し直して汎用化しました。

---

## 実行フロー

```mermaid
flowchart LR
  Spec["宣言的テスト定義\n(テストデータ・検証内容)"] --> Plan["plan\n実行内容の確認"]
  Plan --> Apply["apply\nデータ準備 → E2E実行"]
  Apply --> Destroy["destroy\n環境・データの後片付け"]
```

---

## 主な設計判断と理由

### 1. `plan` / `apply` / `destroy` による宣言的・冪等なE2E
- E2Eテストが不安定になる大きな要因である「テストデータの前提崩れ」や「後片付け漏れ」をなくすため、IaCと同じライフサイクルでテストデータを用意・検証・破棄する設計にしました。
- 何度実行しても同じ結果になる冪等なテストを目指しています。

### 2. Cloud Run 対象の検証と WIF 対応
- クラウド上の使い捨て環境（Cloud Run）を対象とした検証に対応し、認証には Workload Identity Federation（WIF）を採用して長期鍵を持たない構成にしています。

### 3. CIによる品質チェックの自動化
- GitHub Actions で型検査・lint・テスト・ビルドを自動実行し、CLI自体の品質を維持しています。
