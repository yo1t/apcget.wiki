# トラブルシューティング

[[English version|Troubleshooting]]

## 接続エラー

### `Connection refused` またはタイムアウト

- 対象マシンで PowerChute が実行中か確認
- ポート **6547** にアクセス可能か確認: `curl -k https://192.168.1.100:6547/status`
- ファイアウォールの設定を確認

### `SSL: CERTIFICATE_VERIFY_FAILED`

スクリプトは SSL 検証を無効化しているため、通常は発生しません。このエラーが出る場合は、最新版の `apcget.py` を使用しているか確認してください。

## ログインエラー

### `ログインに失敗しました`

- ユーザ名とパスワードを確認
- ブラウザで `https://<IP>:6547/` にログインできるか確認
- PowerChute で設定したユーザ名とパスワードを使用してください

### `既にログオン`（Already logged on）

スクリプトはこの状況を自動的に処理します（既存セッションをログオフしてからリトライ）。問題が続く場合:

1. ブラウザで `https://<IP>:6547/` を開く
2. 「ログオフ」をクリック
3. スクリプトを再実行

## データ取得エラー

### `Error: <item> の値を取得できませんでした`

- PowerChute の Web インターフェースの HTML 構造が変更された可能性
- ブラウザでステータスページにアクセスできるか確認
- PowerChute のバージョンが対応しているか確認（動作確認済み: v1.4.0.601）

### 値が `N/A` または空で表示される

- UPS が異常状態の可能性
- PowerChute の Web インターフェースで直接 UPS の状態を確認

## Zabbix エラー

### `zabbix_sender: command not found`

zabbix_sender をインストール:

```bash
# RHEL / Amazon Linux
sudo dnf install zabbix-sender

# Ubuntu / Debian
sudo apt install zabbix-sender
```

### `zabbix_sender failed`

- Zabbix サーバーのアドレスとポートを確認
- Zabbix サーバーがポート 10051 でトラッパー接続を受け付けているか確認
- ホスト名（`--zabbix-host`）が Zabbix に登録されたホスト名と完全に一致するか確認
- トラッパーアイテムが正しいキーで作成されているか確認（[Zabbix 連携](Zabbix-Integration-ja) 参照）

### Zabbix にデータが表示されない

- アイテムのタイプが **Zabbix トラッパー**（エージェントではなく）であることを確認
- アイテムキーが正確に一致するか確認: `apc.status`, `apc.load` 等
- データ型が一致するか確認（status は文字列、その他は数値）
- Zabbix サーバーのログを確認: `/var/log/zabbix/zabbix_server.log`

## 設定ファイルの問題

### 設定ファイルが読み込まれない

- ファイルパスを確認: デフォルトは `~/.apcget.conf`
- `[powerchute]` セクションヘッダーが存在するか確認
- キー名は小文字: `ip`, `username`, `password`

### Permission denied

```bash
chmod 600 ~/.apcget.conf
```

## 一般的なヒント

- `--config` でカスタム設定ファイルパスを指定可能
- cron エントリには `2>&1` を追加してエラー出力もキャプチャ
- cron 設定前に手動で動作確認を実施
