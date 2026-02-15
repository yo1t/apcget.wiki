# MQTT 連携

[[English version|MQTT Integration]]

apcget は全 UPS ステータス項目を MQTT ブローカーに送信できます。`mosquitto_pub` または `paho-mqtt` のいずれかが必要です。`mosquitto_pub` が利用可能な場合は優先的に使用し、なければ `paho-mqtt` にフォールバックします。Home Assistant などの MQTT 対応システムとの連携が可能です。

## 前提条件

`mosquitto_pub` または `paho-mqtt` の**いずれか**をインストール:

```bash
# --- 方法 A: mosquitto_pub ---
# RHEL / Amazon Linux
sudo dnf install mosquitto

# Ubuntu / Debian
sudo apt install mosquitto-clients

# macOS (Homebrew)
brew install mosquitto

# --- 方法 B: paho-mqtt（Python パッケージ） ---
pip3 install paho-mqtt
```

## データ送信

```bash
python3 apcget.py 192.168.1.100 your_username your_password \
  --mqtt-send 192.168.1.200 \
  --mqtt-topic apcget/my-ups    # トピック名は任意の文字列を指定可能
```

| オプション | 説明 | デフォルト |
|---|---|---|
| `--mqtt-send` | MQTT ブローカーのアドレス | (なし) |
| `--mqtt-topic` | MQTT トピック（例: `apcget/ups-living`, `apcget/ups-office`） | apcget/ups |
| `--mqtt-port` | MQTT ブローカーのポート | 1883 |
| `--mqtt-user` | MQTT 認証ユーザ名 | (なし) |
| `--mqtt-password` | MQTT 認証パスワード | (なし) |

### 送信ペイロード

全項目が 1 つの JSON メッセージとして送信されます:

```json
{
  "status": "オンライン",
  "load": "19.0",
  "runtime": "29",
  "voltage": "102.0",
  "battery": "100.0",
  "batteryvoltage": "13.7"
}
```

### 認証付き

```bash
python3 apcget.py --config ~/.apcget.conf \
  --mqtt-send 192.168.1.200 \
  --mqtt-topic apcget/my-ups \
  --mqtt-user mqttuser \
  --mqtt-password mqttpass
```

## Home Assistant 連携

### 1. Mosquitto ブローカーの設定

1. Home Assistant: **設定** > **アドオン** > **アドオンストア**
2. 「**Mosquitto broker**」を検索してインストール
3. アドオンを開始
4. **設定** > **ユーザー** で MQTT 用ユーザーを作成

### 2. MQTT センサーの追加

`configuration.yaml` に追加（トピック名は上記で指定したものに合わせてください）:

```yaml
mqtt:
  sensor:
    - name: "UPS負荷"
      state_topic: "apcget/my-ups"       # --mqtt-topic で指定した値に合わせる
      value_template: "{{ value_json.load }}"
      unit_of_measurement: "%"
    - name: "UPSバッテリー"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.battery }}"
      unit_of_measurement: "%"
    - name: "UPSランタイム"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.runtime }}"
      unit_of_measurement: "min"
    - name: "UPSステータス"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.status }}"
    - name: "UPS入力電圧"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.voltage }}"
      unit_of_measurement: "VAC"
    - name: "UPSバッテリー電圧"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.batteryvoltage }}"
      unit_of_measurement: "VDC"
```

### 3. cron で自動実行

```cron
* * * * * /usr/bin/python3 /path/to/apcget.py --config /path/to/.apcget.conf --mqtt-send homeassistant.local --mqtt-topic apcget/my-ups --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
```

### 複数台の UPS

UPS ごとに異なるトピックを使用:

```cron
* * * * * /usr/bin/python3 /path/to/apcget.py --config ~/.apcget-ups1.conf --mqtt-send homeassistant.local --mqtt-topic apcget/ups-living --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
* * * * * /usr/bin/python3 /path/to/apcget.py --config ~/.apcget-ups2.conf --mqtt-send homeassistant.local --mqtt-topic apcget/ups-office --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
```

## 代替方法: JSON + Command Line センサー

MQTT を使わない場合は、`--json` オプションと Home Assistant の `command_line` センサーを組み合わせることもできます:

```yaml
command_line:
  - sensor:
      name: UPS負荷
      command: "python3 /path/to/apcget.py --config /path/to/.apcget.conf --json"
      value_template: "{{ value_json.load }}"
      json_attributes:
        - status
        - runtime
        - voltage
        - battery
        - batteryvoltage
      unit_of_measurement: "%"
      scan_interval: 60
```
