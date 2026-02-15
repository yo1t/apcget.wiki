# 認証情報の管理

[[English version|Credential Management]]

認証情報（IPアドレス、ユーザ名、パスワード）は以下の優先順で解決されます:

**コマンドライン引数 > 環境変数 > 設定ファイル**

これにより、コマンドラインにパスワードを含めずに実行できます。

## 方法1: 設定ファイル（推奨）

`~/.apcget.conf` を作成:

```ini
[powerchute]
ip = 192.168.1.100
username = your_username
password = your_password
```

パーミッションをオーナーのみに設定:

```bash
chmod 600 ~/.apcget.conf
```

引数なしで実行:

```bash
python3 apcget.py
```

### 設定ファイルのパス指定

```bash
python3 apcget.py --config /etc/apcget.conf
```

### 複数台のUPSを管理

UPSごとに設定ファイルを作成:

```ini
# ~/.apcget-ups1.conf
[powerchute]
ip = 192.168.1.100
username = your_username
password = password1
```

```ini
# ~/.apcget-ups2.conf
[powerchute]
ip = 192.168.1.101
username = your_username
password = password2
```

```bash
python3 apcget.py --config ~/.apcget-ups1.conf
python3 apcget.py --config ~/.apcget-ups2.conf
```

## 方法2: 環境変数

| 変数名 | 説明 |
|---|---|
| `APCGET_IP` | PowerChute の IPアドレス |
| `APCGET_USERNAME` | ログインユーザ名 |
| `APCGET_PASSWORD` | ログインパスワード |

```bash
export APCGET_IP=192.168.1.100
export APCGET_USERNAME=your_username
export APCGET_PASSWORD='your_password'
python3 apcget.py
```

## 方法3: コマンドライン引数

```bash
python3 apcget.py 192.168.1.100 your_username your_password
```

> **注意:** コマンドライン引数にパスワードを直接指定すると、`ps` コマンドやシェル履歴から閲覧される可能性があります。設定ファイルまたは環境変数の使用を推奨します。

## 方法の組み合わせ

複数の方法を組み合わせることもできます。例えば、IPとユーザ名は設定ファイルに、パスワードは環境変数で指定:

```ini
# ~/.apcget.conf
[powerchute]
ip = 192.168.1.100
username = your_username
```

```bash
export APCGET_PASSWORD='your_password'
python3 apcget.py
```
