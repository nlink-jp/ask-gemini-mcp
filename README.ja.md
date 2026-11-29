# ask-gemini-mcp

[English version](README.md)

`ask_gemini(prompt)` という単一ツールを公開する Model Context Protocol
(MCP) サーバー。プロンプトを Vertex AI Gemini に転送し、応答を返します。

主用途は AI コーディングエージェント (Claude Code, Claude Desktop, …)
のセカンドオピニオン取得。シェル実行権限のない MCP クライアントから
既存の `gem-*` CLI を直接呼べない場面で有用です。

## ステータス

リリース済み。MCP サーバーは稼働中で、単一ツール `ask_gemini` を公開して
います。現行バージョンは [CHANGELOG.md](CHANGELOG.md)、設計 RFP は
[`docs/ja/ask-gemini-mcp-rfp.ja.md`](docs/ja/ask-gemini-mcp-rfp.ja.md) を参照。

MCP の新旧両方の時代を話します。2026-07-28 版（`server/discover` で探る
クライアント）と、それより前の `initialize` の握手（2025-11-25・2025-06-18・
2024-11-05）を、組織の共通モジュール [nlink-jp/mcp](https://github.com/nlink-jp/mcp)
で話します。クライアントが呼び出しを取り消すと、送っている途中の Gemini への
要求を止めます。パイプで流し込んだ要求には、入力の終わりで終了する前にすべて
答えます。（[ADR-0001](docs/ja/adr/0001-mcp-through-nlink-jp-mcp.ja.md)）

失敗時は構造化エラー `{code, message, details}`（`isError: true`）を返します。
コード: `invalid_arguments` / `missing_argument`（`details.argument` に引数の名前）/
`upstream_error` / `upstream_timeout` / `internal_error`。引数は厳格に読みます。
未知の名前・大文字小文字の違う名前・型の誤りは、無視せず断ります。
（[ADR-0002](docs/ja/adr/0002-tool-conventions-through-mcptool.ja.md)）

## クイックスタート

```sh
# インストール
go install github.com/nlink-jp/ask-gemini-mcp@latest

# Vertex AI 認証 (Application Default Credentials)
gcloud auth application-default login

# 設定
mkdir -p ~/.config/ask-gemini-mcp
cp config.example.toml ~/.config/ask-gemini-mcp/config.toml
$EDITOR ~/.config/ask-gemini-mcp/config.toml  # [gcp].project を設定
```

MCP クライアントに登録します。Claude Desktop の場合は
`~/.config/claude/claude_desktop_config.json` に以下を追記:

```json
{
  "mcpServers": {
    "ask-gemini": {
      "command": "/path/to/ask-gemini-mcp"
    }
  }
}
```

Claude Code の場合:

```sh
claude mcp add ask-gemini /path/to/ask-gemini-mcp
```

## 設定

優先順位: 組み込みデフォルト → TOML ファイル → 環境変数。

- **設定ファイル**: `~/.config/ask-gemini-mcp/config.toml` (`-c` フラグで上書き可)
- **環境変数**: `ASK_GEMINI_*` (ツール固有) > `GOOGLE_CLOUD_*` (汎用フォールバック)

| 変数                       | 必須 | デフォルト           |
|----------------------------|------|----------------------|
| `ASK_GEMINI_PROJECT`       | はい | —                    |
| `ASK_GEMINI_LOCATION`      | いいえ | `us-central1`      |
| `ASK_GEMINI_MODEL`         | いいえ | `gemini-2.5-flash` |

## ビルド

```sh
make build      # → dist/ask-gemini-mcp
make test       # go test ./...
make build-all  # 5 プラットフォーム向けクロスコンパイル
```

## ライセンス

[MIT](LICENSE)
