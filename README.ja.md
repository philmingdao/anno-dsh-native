![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno for DeepSeek Harness（ネイティブ）

`@philmingdao/anno-dsh-native` は、[Anno](https://github.com/philmingdao/anno) の DeepSeek Harness 向けネイティブ実装を独立して保守するリポジトリです。Anno 本体は共有 MCP、ホスト非依存 Skill、複数エージェント向け配布を担当し、本リポジトリは DeepSeek 固有の実装、互換性、リリース、サポートを担当します。

ローカルレビューサーバー、永続セッション、6 個の `html_review_*` ツールは Harness プロセス内で動作します。MCP レイヤー、子 `npx` プロセス、別サーバーは不要です。

## DeepSeek Harness で開発

このプラグイン自体が DeepSeek Harness を使って開発・検証されています。DSH の Cordis プロファイル構成、ツールレジストリ、システムプロンプト拡張、fiber ライフサイクル、`agent.followup` を直接利用します。[`dsh-plugin`](https://github.com/topics/dsh-plugin) topic により、DSH の検索ツールからも発見できます。

## 主な機能

- `127.0.0.1` のみにバインドされるローカルレビューサーバー
- 元ファイルを上書きせず、バージョン付き出力を生成
- 既定で `~/.anno/sessions` にセッションを永続化
- 6 個の `html_review_*` ツールをネイティブ登録
- 送信したレビューを `agent.followup` で元の会話へ返却

## 要件

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 以降

## インストール

npm の scoped package が公開されるまでは、GitHub から直接インストールします。

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

ソースチェックアウトからインストールする場合：

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## 使い方

Harness に HTML ファイルを開く、またはレビューするよう依頼します。プラグインがローカルレビュー URL を開き、送信後は完全なレビューを元のエージェント会話へ戻します。エージェントは handoff を取得し、検証済みの単一 HTML を生成・登録します。

## 関連プロジェクト

- [Anno](https://github.com/philmingdao/anno)：本体、共有 MCP、Skill、その他エージェント向け統合
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)：本プラグインを開発・実行するネイティブランタイム

## ライセンス

MIT
