# ブラウザ操作 MCP / Chrome 連携セットアップガイド

Cursor からブラウザを操作するための MCP サーバー設定ガイドです。
このリポジトリには `.cursor/mcp.json` に設定済みの構成が含まれています（プロジェクトを Cursor で開くと自動で読み込まれます）。

## 前提条件

- **Node.js v20 以上**（`npx` を使用します）
- **Google Chrome**（chrome-devtools-mcp を使う場合）

## 導入済みの MCP サーバー

### 1. Chrome DevTools MCP（Google 公式）

Chrome DevTools チームが開発。実際の Chrome を操作でき、パフォーマンス分析・ネットワーク監視・コンソールログ取得など DevTools の機能が使えます。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

**主なツール:**

- `navigate_page` — ページ遷移
- `click` / `fill` / `hover` — 要素の操作
- `take_screenshot` / `take_snapshot` — スクリーンショット / アクセシビリティスナップショット
- `list_console_messages` — コンソールログ取得
- `list_network_requests` — ネットワークリクエスト一覧
- `performance_start_trace` — パフォーマンストレース

**便利なオプション（`args` に追加）:**

| オプション | 説明 |
| --- | --- |
| `--headless` | ヘッドレス（GUI なし）で実行 |
| `--isolated` | 一時プロファイルで実行（終了時に削除） |
| `--channel=canary` | Chrome のチャンネル指定（`stable` / `beta` / `dev` / `canary`） |
| `--browser-url=http://127.0.0.1:9222` | 起動済みの Chrome に接続（下記参照） |
| `--viewport=1280x720` | ビューポートサイズ指定 |

### 2. Playwright MCP（Microsoft 公式）

マルチブラウザ（Chrome / Firefox / WebKit / Edge）対応。アクセシビリティツリーベースで操作するため軽量・高精度。E2E テストコード生成にも向いています。

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--browser=chrome"]
    }
  }
}
```

**便利なオプション:**

| オプション | 説明 |
| --- | --- |
| `--browser=chrome` | ブラウザ指定（`chrome` / `firefox` / `webkit` / `msedge`） |
| `--headless` | ヘッドレスで実行 |
| `--isolated` | 分離プロファイルで実行 |
| `--caps=vision,pdf` | 追加機能（vision, pdf, testing など） |

## 普段使いの Chrome（ログイン済みセッション）に接続する

ログイン状態や拡張機能をそのまま使いたい場合は、デバッグポートを開けて Chrome を起動し、`--browser-url` で接続します。

1. Chrome を一度すべて終了する
2. デバッグポート付きで起動する

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Windows (PowerShell)
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

3. `.cursor/mcp.json` の chrome-devtools の `args` に `--browser-url=http://127.0.0.1:9222` を追加する

> **注意:** デバッグポートを開いた Chrome は同一マシン上の他プロセスから操作可能になります。信頼できる環境でのみ使用してください。

## 有効化と動作確認

1. Cursor でこのプロジェクトを開く（または再起動する）
2. `Cursor Settings` → `MCP` で `chrome-devtools` / `playwright` が緑色（有効）になっていることを確認
3. チャットで試す。例:

   - 「https://example.com を開いてスクリーンショットを撮って」
   - 「このページのコンソールエラーを確認して」
   - 「フォームにテストデータを入力して送信して」

## グローバル設定にしたい場合

すべてのプロジェクトで使いたい場合は、この設定を `~/.cursor/mcp.json` にコピーしてください（プロジェクトの `.cursor/mcp.json` と同じ形式です）。

## どちらを使うべきか

| 用途 | おすすめ |
| --- | --- |
| Chrome での動作確認・デバッグ・パフォーマンス分析 | chrome-devtools |
| マルチブラウザ対応・E2E テスト・テストコード生成 | playwright |

両方有効にしても問題ありませんが、ツール数が増えるので不要な方は `Cursor Settings` → `MCP` から個別に無効化できます。

## トラブルシューティング

- **サーバーが起動しない:** Node.js v20 以上か確認（`node -v`）。nvm 利用時はデフォルトバージョンに注意。
- **設定変更が反映されない:** Cursor を完全に再起動（macOS: Cmd+Q / Windows: Ctrl+Q）。
- **Chrome が見つからない:** chrome-devtools-mcp は Chrome 本体が必要です。インストールするか `--executable-path` でパス指定。Playwright 側は初回に `npx playwright install chrome` が必要な場合があります。
- **ヘッドレスサーバー（GUI なし環境）で使う:** `--headless` を追加してください。
