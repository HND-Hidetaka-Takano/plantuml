# PlantUMLサーバー

Docker Compose で PlantUML サーバーを起動するための環境です。
HTTP と HTTPS の両方でアクセスできます。

## 構成

| サービス   | イメージ                          | 役割                                                 |
| ---------- | --------------------------------- | ---------------------------------------------------- |
| `plantuml` | `plantuml/plantuml-server:latest` | PlantUML サーバー本体（HTTP）                        |
| `caddy`    | `caddy:2`                         | HTTPS を受けて `plantuml` に転送するリバースプロキシ |

| プロトコル | URL                                                                 |
| ---------- | ------------------------------------------------------------------- |
| HTTP       | `http://<SERVER_IPADDR>:8080/`                                      |
| HTTPS      | `https://<SERVER_IPADDR>:8443/`（`https://localhost:8443/` でも可） |

### ファイル

| ファイル         | 内容                                                             |
| ---------------- | ---------------------------------------------------------------- |
| `GNUmakefile`    | `make` で操作するための定義                                      |
| `compose.yaml`   | Docker Compose の定義                                            |
| `Caddyfile`      | Caddy の設定（HTTPS 終端、`plantuml:8080` への転送）             |
| `.env`           | アクセスに使うサーバーの IP アドレス（`SERVER_IPADDR`）          |
| `caddy-root.crt` | Caddy の内部 CA のルート証明書（クライアントへのインストール用） |

## 前提

- Docker
- Docker Compose プラグイン
- GNU Make

## 使い方

`make` コマンドで起動、停止、証明書の取得などの操作ができます。

| コマンド              | 内容                                                       |
| --------------------- | ---------------------------------------------------------- |
| `make` / `make help`  | ヘルプを表示                                               |
| `make setup`          | `compose.yaml` に定義された最新イメージを取得              |
| `make launch`         | PlantUML サーバーを起動（HTTP:8080、HTTPS:8443）           |
| `make get-credential` | ルート証明書を `caddy-root.crt` に取得                     |
| `make shutdown`       | PlantUML サーバーを停止                                    |
| `make status`         | コンテナの状態を表示                                       |
| `make logs`           | ログを表示（`plantuml` と `caddy` の両方。`Ctrl+C` で終了） |

`.env` が存在しない場合は、どのターゲットを実行しても自動生成されます。
`GNUmakefile` が `.env` より新しい場合も再生成されます。

### 初回セットアップ

```console
make setup
make launch
make get-credential
```

取得した `caddy-root.crt` をクライアント PC にインストールします（[ブラウザの警告を消す](#ブラウザの警告を消す) を参照）。

### 起動

```console
make launch
```

### 停止

```console
make shutdown
```

### イメージの更新

```console
make setup
make launch
```

`make setup` で最新イメージを取得し、`make launch` で新しいイメージのコンテナに入れ替えます。

### 状態確認

```console
make status
make logs
```

### .env について

`.env` には、アクセスに使うサーバーの IP アドレス（`SERVER_IPADDR`）が記述されます。
`make` は `hostname -I` の先頭のアドレスを自動で設定します。

```console
SERVER_IPADDR=192.0.2.10
```

`SERVER_IPADDR` が設定されていない場合、`docker compose` はエラーで停止します。

### 動作確認

```console
U=SyfFKj2rKt3CoKnELR1Io4ZDoSa70000
curl -s --noproxy '*' -o /dev/null -w '%{http_code}\n' http://<SERVER_IPADDR>:8080/png/$U
curl -s --noproxy '*' --cacert caddy-root.crt -o /dev/null -w '%{http_code}\n' https://<SERVER_IPADDR>:8443/png/$U
```

どちらも `200` が返れば正常です。

## HTTPS の証明書

Caddy の `tls internal` により、Caddy 内部の CA が自己署名証明書を発行します。

- サーバー証明書は Caddy が自動で更新するため、手作業は不要です。
- ルート証明書は約 10 年有効です。
- 証明書と CA は `caddy_data` ボリュームに保存されます。

### ブラウザの警告を消す

ルート証明書を取り出し、PlantUML を使うクライアント PC の「信頼されたルート証明機関」にインストールしてください。

```console
make get-credential
```

> **注意:** `caddy_data` ボリュームを削除すると（`docker compose down -v` など）ルート証明書が作り直されます。
> その場合は、`make get-credential` で取得し直し、クライアントへのインストールをやり直してください。

### IP アドレスでアクセスする場合の設定

IP アドレスで接続すると、クライアントは SNI（ホスト名）を送りません。
そのため `Caddyfile` で `default_sni` を設定し、使用する証明書を明示しています。
この設定がないと、TLS ハンドシェイクが `tlsv1 alert internal error` で失敗します。

## IP アドレスを変更する場合

1. `.env` を削除するか、`SERVER_IPADDR` を書き換えます。
2. 次のコマンドで設定を反映します。新しい IP アドレス用の証明書は Caddy が自動で発行します。

```console
rm .env
make launch
```

ルート証明書は変わらないため、クライアント側の作業は不要です。

## GitLab との連携

GitLab の管理エリア（**Admin Area > Settings > General > PlantUML**）で PlantUML を有効にし、URL を設定します。

- GitLab が `http://` で動いている場合: `http://<SERVER_IPADDR>:8080`
- GitLab が `https://` で動いている場合: `https://<SERVER_IPADDR>:8443`

GitLab を HTTPS で運用している場合、PlantUML を HTTP にすると mixed content になります。
その場合ブラウザが図をブロックするため、HTTPS の URL を設定してください。

## プロキシ環境での注意

`http_proxy` / `https_proxy` が設定されている環境では、PlantUML サーバーへのアクセスがプロキシ経由になることがあります。
`no_proxy` にサーバーの IP アドレスを含めるか、`curl` では `--noproxy '*'` を指定してください。
