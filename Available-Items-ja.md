# 取得可能な項目

[[English version|Available Items]]

## 項目一覧

| オプション | 説明 | HTML要素ID | 出力例 |
|---|---|---|---|
| `--status` | デバイスステータス | `value_DeviceStatus` | オンライン |
| `--load` | UPS負荷 (%) | `value_RealPowerPct` | 19.0 |
| `--runtime` | ランタイム残り時間 (分) | `value_RuntimeRemaining` | 29 |
| `--voltage` | 入力電圧 (VAC) | `value_InputVoltage` | 102.0 |
| `--battery` | バッテリー充電 (%) | `value_BatteryCharge` | 100.0 |
| `--batteryvoltage` | バッテリー電圧 (VDC) | `value_VoltageDC` | 13.7 |

## デフォルト動作

オプション未指定の場合は `--load` がデフォルトです。

```bash
python3 apcget.py 192.168.1.100 admin password
# 以下と同じ: python3 apcget.py 192.168.1.100 admin password --load
```

## 複数項目の指定

複数のオプションを指定できます。値は上記の表の順にスペース区切りで出力されます。

```bash
python3 apcget.py 192.168.1.100 admin password --load --runtime --voltage
# 出力: 19.0 29 102.0
```

## 出力形式

- 単位（%, VAC, VDC, 分）は出力に**含まれません**
- 数値は PowerChute から取得したそのままの値です（例: `19.0`, `102.0`, `29`）
- `--status` はテキスト文字列を返します（例: "オンライン", "Online"）

## JSON 出力

`--json` オプションで全項目を 1 つの JSON オブジェクトとして出力します:

```bash
python3 apcget.py 192.168.1.100 admin password --json
```

```json
{"status": "オンライン", "load": "19.0", "runtime": "29", "voltage": "102.0", "battery": "100.0", "batteryvoltage": "13.7"}
```

Home Assistant やスクリプトとの連携に便利です。Home Assistant の設定については [MQTT 連携](MQTT-Integration-ja) を参照してください。
