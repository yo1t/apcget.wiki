# Troubleshooting

## Connection Errors

### `Connection refused` or timeout

- Verify that PowerChute is running on the target machine
- Check that port **6547** is accessible: `curl -k https://192.168.1.100:6547/status`
- Check firewall rules

### `SSL: CERTIFICATE_VERIFY_FAILED`

This should not occur because the script disables SSL verification. If you see this error, ensure you are using the latest version of `apcget.py`.

## Login Errors

### `ログインに失敗しました` (Login failed)

- Verify your username and password
- Try logging in via the browser at `https://<IP>:6547/`
- Use the username and password you configured in PowerChute

### `既にログオン` (Already logged on)

The script handles this automatically by logging off the existing session. If the issue persists:

1. Open `https://<IP>:6547/` in a browser
2. Click "ログオフ" (Logoff)
3. Try running the script again

## Data Retrieval Errors

### `Error: <item> の値を取得できませんでした` (Could not retrieve value)

- The PowerChute web interface may have changed its HTML structure
- Verify the status page is accessible in a browser
- Check if the PowerChute version is compatible (tested with v1.4.0.601)

### Values show as `N/A` or empty

- The UPS may be in an abnormal state
- Check the UPS status via the PowerChute web interface directly

## Zabbix Errors

### `zabbix_sender: command not found`

Install zabbix_sender:

```bash
# RHEL / Amazon Linux
sudo dnf install zabbix-sender

# Ubuntu / Debian
sudo apt install zabbix-sender
```

### `zabbix_sender failed`

- Verify the Zabbix server address and port
- Check that the Zabbix server is accepting trapper connections on port 10051
- Ensure the host name (`--zabbix-host`) matches exactly with the host registered in Zabbix
- Check that trapper items are created with the correct keys (see [Zabbix Integration](Zabbix-Integration))

### Data not appearing in Zabbix

- Verify items are created as **Zabbix trapper** type (not agent)
- Check item keys match exactly: `apc.status`, `apc.load`, etc.
- Check the data type matches (Text for status, Numeric for others)
- Look at Zabbix server logs: `/var/log/zabbix/zabbix_server.log`

## Config File Issues

### Config file is ignored

- Check the file path: default is `~/.apcget.conf`
- Ensure the `[powerchute]` section header exists
- Key names must be lowercase: `ip`, `username`, `password`

### Permission denied

```bash
chmod 600 ~/.apcget.conf
```

## General Tips

- Use `--config` to specify a custom config file path
- Add `2>&1` to cron entries to capture error output
- Test manually before setting up cron
