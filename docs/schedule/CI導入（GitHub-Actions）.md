# CI導入（GitHub Actionsでlint・テストを自動実行）

- 日付: 未定
- 分類: ツール設定
- 完了: [ ]

---

## この回でやること

これまで手元で実行していた lint・型チェック・テスト・ビルドを、pushやPull Requestのたびに [GitHub Actions](https://docs.github.com/ja/actions) で自動実行する。「自分のPCでは動いた」をなくし、壊れたコードがmainに入らない状態を作る。

## 手順

### 1. CIとは何かを知る

CI（継続的インテグレーション）は「コードを変更するたびに、機械が自動でチェックする仕組み」。linter（[linter・formatter導入](linter・formatter導入.md)）とテスト（[テスト実装（Vitest）](テスト実装（Vitest）.md)）は、実行し忘れたら意味がない。だから人ではなく機械に毎回やらせる。

### 2. GitHub Actionsの基本用語を押さえる

- **workflow** — `.github/workflows/` に置くYAMLファイル1つ分の自動処理
- **トリガー（`on`）** — いつ動かすか（`push` / `pull_request`）
- **job / step** — 実行する処理のまとまりと、その中の1手順
- **runner** — 処理を実行するGitHub側のマシン（`ubuntu-latest`）

### 3. workflowファイルを書く

`.github/workflows/ci.yml` を作成する。

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check
      - run: npm run typecheck
      - run: npm run test:run
      - run: npm run build
```

`npm install` ではなく `npm ci` を使うのがポイント（`package-lock.json` どおりに正確にインストールする）。

### 4. pushしてActionsタブで結果を確認する

GitHubの「Actions」タブで、各stepのログと緑のチェックマークを確認する。`gh run watch` を使えばターミナルからも見られる（→ [ghコマンド導入](ghコマンド導入.md)）。

### 5. わざと壊したPRを出して、赤くなるのを体験する

ブランチを切ってテストを失敗させる変更をpush → PRを作成 → チェックが赤くなる → ログから原因を読む → 直してpush → 緑に戻る、の流れを体験する（→ [GitHub深掘り](GitHub深掘り.md)）。

### 6. CIが通らないとマージできないようにする

リポジトリの Settings > Rules（ブランチ保護）で、`check` ジョブの成功をマージの必須条件にする。

## 使いこなしのヒント

- CIは「チーム全員の代わりに毎回チェックしてくれる門番」。レビューする人は見た目やロジックに集中できる
- 失敗したら、まずログの赤い行を読む。手元で同じコマンド（`npm run lint` など）を実行すれば再現できる
- publicリポジトリならGitHub Actionsは無料。privateは無料枠（月の実行時間）がある
- Vercelの自動デプロイ（→ [Vercelデプロイ・環境変数](Vercelデプロイ・環境変数.md)）はCD（継続的デリバリー）。CIで確認 → CDで公開、がセットで「CI/CD」と呼ばれる

## AI導入用プロンプト

```text
このVite + React + TypeScriptプロジェクトにGitHub ActionsのCIを導入してください。

要件:
1. .github/workflows/ci.yml を作成する
2. mainへのpushと、すべてのPull Requestで実行する
3. Node.jsのバージョンはプロジェクトの設定に合わせ、npmのキャッシュを有効にする
4. npm ci のあと、package.jsonに登録されている lint / format:check / typecheck / test:run / build を順に実行する（存在しないscriptは飛ばす）
5. 手元で同じコマンドがすべて成功することを確認する

最後に、YAMLの各行が何をしているか初心者向けに説明してください。
```

## 宿題

- 自分のサイトのリポジトリにCIを入れ、READMEにステータスバッジを貼ってくる
