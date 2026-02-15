# MQTT Integration

apcget supports publishing all UPS status items to an MQTT broker. Either `mosquitto_pub` or `paho-mqtt` is required (install one). `mosquitto_pub` is used if available; otherwise it falls back to `paho-mqtt`. This enables integration with Home Assistant and other MQTT-based systems.

## Prerequisites

Install **either** `mosquitto_pub` or `paho-mqtt`:

```bash
# --- Option A: mosquitto_pub ---
# RHEL / Amazon Linux
sudo dnf install mosquitto

# Ubuntu / Debian
sudo apt install mosquitto-clients

# macOS (Homebrew)
brew install mosquitto

# --- Option B: paho-mqtt (Python package) ---
pip3 install paho-mqtt
```

## Sending Data

```bash
python3 apcget.py 192.168.1.100 your_username your_password \
  --mqtt-send 192.168.1.200 \
  --mqtt-topic apcget/my-ups    # topic name can be any string you like
```

| Option | Description | Default |
|---|---|---|
| `--mqtt-send` | MQTT broker address | (none) |
| `--mqtt-topic` | MQTT topic (e.g. `apcget/ups-living`, `apcget/ups-office`) | apcget/ups |
| `--mqtt-port` | MQTT broker port | 1883 |
| `--mqtt-user` | MQTT username | (none) |
| `--mqtt-password` | MQTT password | (none) |

### Published Payload

All items are published as a single JSON message:

```json
{
  "status": "Online",
  "load": "19.0",
  "runtime": "29",
  "voltage": "102.0",
  "battery": "100.0",
  "batteryvoltage": "13.7"
}
```

### With Authentication

```bash
python3 apcget.py --config ~/.apcget.conf \
  --mqtt-send 192.168.1.200 \
  --mqtt-topic apcget/my-ups \
  --mqtt-user mqttuser \
  --mqtt-password mqttpass
```

## Home Assistant Integration

### 1. Set Up Mosquitto Broker

1. In Home Assistant: **Settings** > **Add-ons** > **Add-on Store**
2. Search for "**Mosquitto broker**" and install it
3. Start the add-on
4. Create an MQTT user under **Settings** > **People & zones** > **Users**

### 2. Add MQTT Sensors

Add to `configuration.yaml` (replace the topic with the one you chose above):

```yaml
mqtt:
  sensor:
    - name: "UPS Load"
      state_topic: "apcget/my-ups"       # match your --mqtt-topic
      value_template: "{{ value_json.load }}"
      unit_of_measurement: "%"
    - name: "UPS Battery"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.battery }}"
      unit_of_measurement: "%"
    - name: "UPS Runtime"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.runtime }}"
      unit_of_measurement: "min"
    - name: "UPS Status"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.status }}"
    - name: "UPS Voltage"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.voltage }}"
      unit_of_measurement: "VAC"
    - name: "UPS Battery Voltage"
      state_topic: "apcget/my-ups"
      value_template: "{{ value_json.batteryvoltage }}"
      unit_of_measurement: "VDC"
```

### 3. Automate with cron

```cron
* * * * * /usr/bin/python3 /path/to/apcget.py --config /path/to/.apcget.conf --mqtt-send homeassistant.local --mqtt-topic apcget/my-ups --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
```

### Multiple UPS Units

Use different topics for each UPS:

```cron
* * * * * /usr/bin/python3 /path/to/apcget.py --config ~/.apcget-ups1.conf --mqtt-send homeassistant.local --mqtt-topic apcget/ups-living --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
* * * * * /usr/bin/python3 /path/to/apcget.py --config ~/.apcget-ups2.conf --mqtt-send homeassistant.local --mqtt-topic apcget/ups-office --mqtt-user mqtt --mqtt-password mqttpass >/dev/null 2>&1
```

## Alternative: JSON + Command Line Sensor

If you prefer not to use MQTT, you can use the `--json` option with Home Assistant's `command_line` sensor:

```yaml
command_line:
  - sensor:
      name: UPS Load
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
