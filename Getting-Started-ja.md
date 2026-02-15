# はじめに

[[English version|Getting Started]]

## 動作要件

- Python 3.6+
- APC PowerChute Serial Shutdown for Business（ポート 6547）

外部 Python パッケージは不要です。

## インストール

```bash
git clone https://github.com/yo1t/apcget.git
cd apcget
```

または `apcget.py` を直接ダウンロードしてください。

## クイックスタート

> `your_username` と `your_password` は PowerChute で設定した認証情報です（OS のユーザではありません）。

### 1. UPS負荷を取得（デフォルト）

```bash
python3 apcget.py 192.168.1.100 your_username your_password
# 出力: 19.0
```

### 2. 項目を指定して取得

```bash
python3 apcget.py 192.168.1.100 your_username your_password --battery
# 出力: 100.0

python3 apcget.py 192.168.1.100 your_username your_password --load --runtime --voltage
# 出力: 19.0 29 102.0
```

### 3. 設定ファイルを使用（推奨）

`~/.apcget.conf` を作成:

```ini
[powerchute]
ip = 192.168.1.100
username = your_username
password = your_password
```

```bash
chmod 600 ~/.apcget.conf
python3 apcget.py --battery
```

詳細は [認証情報の管理](Credential-Management-ja) を参照してください。

## 次のステップ

- [取得可能な項目](Available-Items-ja) — 全項目の一覧
- [Zabbix 連携](Zabbix-Integration-ja) — Zabbix へのデータ自動送信
