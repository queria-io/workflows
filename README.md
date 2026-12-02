# workflows

queria-io のリポジトリが共通で使う GitHub Actions です。

## npm-release

pnpm のパッケージを確認し、semantic-release でタグ（`v<version>`）と GitHub Release を作って、npm に stage します。公開はメンテナーが npmjs.com（または `npm stage approve`）で 2FA で承認したときに行われます。

composite action なので呼び出し側のジョブの中で動き、npm の Trusted Publishing は呼び出し側のワークフローで認可されます。npmjs.com には呼び出し側のファイル名（例: `release.yml`）を登録します。

```yaml
name: Release

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write # tags and GitHub releases
      issues: write
      pull-requests: write
      id-token: write # npm trusted publishing
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
      - uses: queria-io/workflows/npm-release@main
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          # working-directory: js
          # check: true
```

パッケージ側には semantic-release の設定（`.releaserc.json` か package.json の `release`）を置き、package.json の version は `0.0.0-semantic-release` にします。

| 入力 | 既定 | 内容 |
| --- | --- | --- |
| `github-token` | （必須） | タグと GitHub Release を作るトークン |
| `working-directory` | `.` | パッケージのディレクトリ |
| `check` | `false` | `true` でテストの前に `pnpm check` を実行する |

## ライセンス

MIT License
