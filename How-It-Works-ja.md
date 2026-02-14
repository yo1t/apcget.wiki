# 内部動作の仕組み

[[English version|How It Works]]

## 認証フロー

APC PowerChute Serial Shutdown for Business は Java EE のフォームベース認証を使用しています。ログインフローは以下の通りです:

```
1. GET /status
   → /logon にリダイレクト（JSESSIONID Cookie がセットされる）

2. ログインページを確認
   → 「既にログオン」メッセージがある場合: GET /logoff を実行してから手順1に戻る
   → hidden フィールドから formtoken と formtokenid を抽出

3. POST /j_security_check
   Body: j_username, j_password, login, formtoken, formtokenid
   Content-Type: application/x-www-form-urlencoded
   → /status へ 302 リダイレクト（成功）または /logon へリダイレクト（失敗）

4. GET /status
   → UPS ステータスページの HTML を取得
```

### ポイント

- `/j_security_check` への POST ではリダイレクトを自動追従**しない**。`NoRedirectHandler` を使用してリダイレクト先の URL で成功/失敗を判定。
- PowerChute は同時に1セッションしか許可しない。既存セッションがある場合、スクリプトは「既にログオン」メッセージを検出して先にログオフする。
- ログインには CSRF トークン（`formtoken` / `formtokenid`）が必要。

## データ抽出

ステータスページの UPS データは特定の ID を持つ `<div>` 要素に含まれています:

```html
<div class="value" id="value_RealPowerPct">19.0</div>
<div class="unit">%</div>

<div class="value" id="value_RuntimeRemaining">29</div>
<div class="unit">分</div>
```

スクリプトは正規表現で値を抽出します:

```python
re.search(r'id="element_id"[^>]*>([^<]+)<', html)
```

単位は別の要素にあるため取得されません。

## SSL 証明書

PowerChute は自己署名 SSL 証明書を使用しています。スクリプトは証明書検証を無効化します:

```python
ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE
```

信頼された CA による署名がないため、これが必要です。接続自体は HTTPS で暗号化されています。

## セッションのクリーンアップ

スクリプトは `finally` ブロック内で必ず `/logoff` を呼び出し、エラー発生時でもセッションを適切にクローズします。これにより、次回実行時の「既にログオン」問題を防ぎます。

## Zabbix Sender

`--zabbix-send` 使用時、データは `zabbix_sender` コマンドの標準入力（`-i -`）経由で送信されます:

```
hostname apc.status オンライン
hostname apc.load 19.0
hostname apc.runtime 29
hostname apc.voltage 102.0
hostname apc.battery 100.0
hostname apc.batteryvoltage 13.7
```

効率化のため、全項目を1回の `zabbix_sender` 実行で一括送信します。
