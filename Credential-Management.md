# Credential Management

Credentials (IP address, username, password) are resolved in the following priority order:

**Command-line arguments > Environment variables > Config file**

This allows you to run the script without exposing passwords on the command line.

## Method 1: Config File (Recommended)

Create `~/.apcget.conf`:

```ini
[powerchute]
ip = 192.168.1.100
username = administrator
password = your_password
```

Set permissions to owner-only:

```bash
chmod 600 ~/.apcget.conf
```

Run without any arguments:

```bash
python3 apcget.py
```

### Custom config path

```bash
python3 apcget.py --config /etc/apcget.conf
```

### Multiple UPS units

Create separate config files for each UPS:

```bash
# ~/.apcget-ups1.conf
[powerchute]
ip = 192.168.1.100
username = administrator
password = password1

# ~/.apcget-ups2.conf
[powerchute]
ip = 192.168.1.101
username = administrator
password = password2
```

```bash
python3 apcget.py --config ~/.apcget-ups1.conf
python3 apcget.py --config ~/.apcget-ups2.conf
```

## Method 2: Environment Variables

| Variable | Description |
|---|---|
| `APCGET_IP` | PowerChute IP address |
| `APCGET_USERNAME` | Login username |
| `APCGET_PASSWORD` | Login password |

```bash
export APCGET_IP=192.168.1.100
export APCGET_USERNAME=administrator
export APCGET_PASSWORD='your_password'
python3 apcget.py
```

## Method 3: Command-line Arguments

```bash
python3 apcget.py 192.168.1.100 administrator password
```

> **Warning:** Passing passwords as command-line arguments exposes them via `ps` command and shell history. Use a config file or environment variables instead.

## Mixing Methods

You can combine methods. For example, set IP and username in a config file, and pass the password via an environment variable:

```ini
# ~/.apcget.conf
[powerchute]
ip = 192.168.1.100
username = administrator
```

```bash
export APCGET_PASSWORD='your_password'
python3 apcget.py
```
