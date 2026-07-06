# Blender MCP 接続セットアップガイド

Cursor から Blender を自然言語で操作するための [BlenderMCP](https://github.com/ahujasid/blender-mcp)（`ahujasid/blender-mcp`）接続ガイドです。
このリポジトリの `.cursor/mcp.json` には `blender` サーバーを設定済みです。

## 仕組み

BlenderMCP は 2 つのコンポーネントで動きます。

1. **Blender アドオン（`addon.py`）** — Blender 内で TCP ポート **9876** を待ち受けるソケットサーバー
2. **MCP サーバー（`uvx blender-mcp`）** — Cursor が子プロセスとして起動し、上記アドオンに接続する

Cursor（MCP サーバー）→ ポート 9876 → Blender アドオン、という流れでコマンドが渡ります。
そのため **Blender を起動してアドオンの「Start MCP Server」を押しておく**ことが接続の前提です。

## 前提条件

- **Blender 3.0 以上**
- **Python 3.10 以上**
- **uv / uvx パッケージマネージャー**（MCP サーバーの起動に使用）

### uv のインストール

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## セットアップ手順

### 1. Blender アドオンを導入する

1. [blender-mcp リポジトリ](https://github.com/ahujasid/blender-mcp) から `addon.py` をダウンロード
2. Blender を開き、`Edit > Preferences > Add-ons` を開く
3. `Install...`（または `Install from Disk...`）から `addon.py` を選択
4. 一覧の「**Interface: Blender MCP**」にチェックを入れて有効化

### 2. Blender 側で MCP サーバーを起動する

1. 3D ビューポートで `N` キーを押してサイドバーを表示
2. 「**BlenderMCP**」タブを開く
3. 必要に応じて `Use assets from Poly Haven` / `Use Hyper3D Rodin` にチェック
4. 「**Start MCP Server**」をクリック（ポート 9876 で待ち受け開始）

### 3. Cursor 側の MCP 設定（このリポジトリでは設定済み）

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"]
    }
  }
}
```

**Windows の場合**は `uvx` を直接呼べないことがあるため、以下のいずれかにします。

```json
{
  "mcpServers": {
    "blender": {
      "command": "cmd",
      "args": ["/c", "uvx", "blender-mcp"]
    }
  }
}
```

`Client Closed` エラーが出る場合は、`uvx.exe` の絶対パスを指定します。

```json
{
  "mcpServers": {
    "blender": {
      "command": "C:\\Users\\<username>\\.local\\bin\\uvx.exe",
      "args": ["blender-mcp"]
    }
  }
}
```

### 4. 接続を確認する

1. Blender で「Start MCP Server」が動いている状態にする
2. Cursor を再起動（または `Cursor Settings → MCP` でリフレッシュ）し、`blender` が緑色になるのを確認
3. チャットで「Blender に立方体を作って」と指示して動作確認

## 注意事項

- **MCP サーバーは同時に 1 つだけ**（Cursor と Claude Desktop の両方で同時に起動しない）
- アドオン更新時は、新しい `addon.py` に差し替えたうえで、Cursor の `blender` サーバーを一度削除して再追加すると確実
- ポート 9876 がファイアウォールや他プロセスで塞がっていないか確認

## トラブルシューティング

| 症状 | 対処 |
| --- | --- |
| `Failed to connect to Blender: Connection refused` | Blender 側で「Start MCP Server」を押していない。アドオンを起動する |
| `Client Closed`（Cursor 側） | `uv` 未インストール、または `command` のパスが不正。絶対パス指定を試す |
| ツールが表示されない | Cursor を完全再起動。`.cursor/mcp.json` の JSON 構文を確認 |
| Poly Haven / Hyper3D が使えない | Blender のアドオンパネルで該当チェックを有効化 |

## この環境（Cloud Agent）での状況

- `uvx blender-mcp` は正常に起動し、Blender への接続待ち（ポート 9876）まで到達することを確認済み
- ただし **Cloud 環境には Blender 本体（GUI）が無いため、実際の 3D 操作までは接続できない**
- 実運用は、Blender をインストールした**ローカル環境の Cursor** で行ってください

## 既存の作業成果物（outputs/）について

このスレッドで進めてきた「高級マンション / リビング内装」制作（V1〜V25）の成果物は、
このリポジトリにはまだ含まれていません。ローカルで作業を継続する場合は、以下を
リポジトリ直下（または任意の作業フォルダ）に配置してください。

```
outputs/
├── blend/quality_upgrade_room_tour_v25_corner_fixed_living.blend   # 最新ファイル
├── preview_room_tour_v25_corner_fixed/                             # プレビュー
├── report/room_tour_v25_corner_fixed_living.md                     # レポート
└── scripts/
    ├── build_v25_corner_fixed_living.py                            # 最新ビルド
    ├── build_v24_ceiling_only_modern_living.py
    ├── build_v23_modern_living_finished_room.py
    └── compare_v23_closed_room_assets.py
```

> 大きな blend / アセットは容量が大きいため、Git 管理する場合は Git LFS の利用を検討してください。
> `.gitignore` で `outputs/` を除外している場合は、必要なファイルだけ `git add -f` で追加します。

### 制作方針メモ（V25 時点の結論）

- 大きな壁や天井を**後付けしない**（V19/V20/V22 系で干渉・崩れ・カットアウェイ化の問題があった）
- 家具や既存壁を**隠さない**
- 追加するなら、**カメラから見える隙間だけを小さく補正**する
- 次の改善は V25 をベースに、**ライティング・質感・カメラ・小物密度**のみを対象にする
- 最新ベース: `outputs/blend/quality_upgrade_room_tour_v25_corner_fixed_living.blend`
