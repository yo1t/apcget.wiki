# Getting Started

## Requirements

- Python 3.6+
- APC PowerChute Serial Shutdown for Business (port 6547)

No external Python packages are required.

## Installation

```bash
git clone https://github.com/yo1t/apcget.git
cd apcget
```

Or simply download `apcget.py` directly.

## Quick Start

### 1. Get UPS load (default)

```bash
python3 apcget.py 192.168.1.100 administrator password
# Output: 19.0
```

### 2. Get specific items

```bash
python3 apcget.py 192.168.1.100 administrator password --battery
# Output: 100.0

python3 apcget.py 192.168.1.100 administrator password --load --runtime --voltage
# Output: 19.0 29 102.0
```

### 3. Use a config file (recommended)

Create `~/.apcget.conf`:

```ini
[powerchute]
ip = 192.168.1.100
username = administrator
password = your_password
```

```bash
chmod 600 ~/.apcget.conf
python3 apcget.py --battery
```

See [Credential Management](Credential-Management) for more details.

## Next Steps

- [Available Items](Available-Items) — see all retrievable items
- [Zabbix Integration](Zabbix-Integration) — send data to Zabbix automatically
