# Zabbix 連携

[[English version|Zabbix Integration]]

apcget は `zabbix_sender` を使用して、全UPSステータス項目を Zabbix に送信できます（トラッパーアイテム）。

## 前提条件

`zabbix_sender` をインストール:

```bash
# RHEL / Amazon Linux
sudo dnf install zabbix-sender

# Ubuntu / Debian
sudo apt install zabbix-sender

# macOS (Homebrew)
brew install zabbix
```

## Zabbix ホストの設定

Zabbix にホストを作成し（例: `ups-living`）、以下の **トラッパー** アイテムを追加:

| キー | データ型 | 説明 |
|---|---|---|
| `apc.status` | 文字列 | デバイスステータス |
| `apc.load` | 数値（浮動小数） | UPS負荷 (%) |
| `apc.runtime` | 数値（整数） | ランタイム残り時間 (分) |
| `apc.voltage` | 数値（浮動小数） | 入力電圧 (VAC) |
| `apc.battery` | 数値（浮動小数） | バッテリー充電 (%) |
| `apc.batteryvoltage` | 数値（浮動小数） | バッテリー電圧 (VDC) |

### トラッパーアイテムの作成手順

1. **データ収集** > **ホスト** > 対象ホストを選択
2. **アイテム** > **アイテムの作成** をクリック
3. 以下を設定:
   - **名前**: 例: `UPS負荷`
   - **タイプ**: `Zabbixトラッパー`
   - **キー**: 例: `apc.load`
   - **データ型**: 例: `数値（浮動小数点数）`
4. 6項目すべてについて繰り返す

## データ送信

```bash
python3 apcget.py 192.168.1.100 your_username your_password \
  --zabbix-send 10.0.0.1 \
  --zabbix-host ups-living
```

| オプション | 説明 | デフォルト |
|---|---|---|
| `--zabbix-send` | Zabbix サーバーのアドレス | (なし) |
| `--zabbix-host` | Zabbix 上のホスト名 | IPアドレス |
| `--zabbix-port` | Zabbix サーバーのポート | 10051 |

`--zabbix-send` を指定すると、全6項目が取得されて一括送信されます。通常の標準出力は行われません。

## cron による自動実行

```cron
* * * * * /usr/bin/python3 /path/to/apcget.py --config /path/to/.apcget.conf --zabbix-send 127.0.0.1 --zabbix-host ups-living >/dev/null 2>&1
```

### 複数台のUPS

```cron
* * * * * /usr/bin/python3 /home/user/apcget.py --config /home/user/.apcget-ups1.conf --zabbix-send 127.0.0.1 --zabbix-host ups-1 >/dev/null 2>&1
* * * * * /usr/bin/python3 /home/user/apcget.py --config /home/user/.apcget-ups2.conf --zabbix-send 127.0.0.1 --zabbix-host ups-2 >/dev/null 2>&1
```

### Amazon Linux での cron インストール

```bash
sudo dnf install cronie
sudo systemctl enable --now crond
```

## Zabbix でのデータ確認

1. **監視データ** > **最新データ** を開く
2. ホスト名でフィルタ（例: `ups-living`）
3. 6項目すべてに最新の値が入っていることを確認
