# WwTool Web 版デプロイガイド

[简体中文](DEPLOY.md) | 日本語

バックエンドは ASP.NET Core のプログラムで、フロントエンドのビルド成果物はその `wwwroot` に含まれます。デプロイ時はこのプログラム 1 つを動かし、その前に HTTPS を提供するリバースプロキシを置くだけです。

- サイトのデータ（サイトアカウント、UID の紐付け、集音記録とアカウント情報、ログイン Cookie の暗号鍵）は SQLite とデータフォルダに保存されるため、**インスタンスは 1 つしか動かせず**、データが消えないディスクが必要です。
- 背景画像、動画、お知らせのバナー、資料アイコンはすべてブラウザが元のサイトから直接読み込みます。サーバーが返すのはページ本体、UI の小さなアイコン、API のデータだけなので、通信量はごくわずかです。
- サーバーから Kuro Games の API（お知らせ、ランチャー、攻略サイト）と encore.moe にアクセスできる必要があります。

方法は 2 通りあります：

| 方法 | 向いている場合 | 費用 |
| --- | --- | --- |
| [A. 自分の PC + Cloudflare Tunnel](#option-a) | サーバーを借りたくない、データを手元に置きたい | ドメインのみ |
| [B. Linux サーバー + Caddy](#option-b) | 常時稼働させたい | サーバー代（無料で使い続けられる小さなマシンもあります） |

> [!WARNING]
> バックエンドは現在 Windows でしか一通りテストしていません。方法 B で Linux にデプロイした場合は、公開前に全ページを一度確認してください。

## 1. パッケージの作成

[.NET 10 SDK](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) と Node.js 20.19 以降が必要です。リポジトリのルートで：

```powershell
cd web
npm ci
npm run build
cd ..
```

続いて対象の OS に合わせて発行します（ランタイム同梱のため、サーバーに .NET をインストールする必要はありません）：

```powershell
# Windows
dotnet publish src/Web -c Release -r win-x64 --self-contained -o publish/web
# Linux（x64 サーバー）
dotnet publish src/Web -c Release -r linux-x64 --self-contained -o publish/web
# Linux（ARM サーバー。Oracle の無料マシンなど）
dotnet publish src/Web -c Release -r linux-arm64 --self-contained -o publish/web
```

`publish/web` がデプロイするファイル一式です。フロントエンドはすでにその中の `wwwroot` に入っています。

## 2. 設定

プログラムフォルダに `appsettings.Production.json` を作成します（発行したプログラムは既定で Production 環境として動き、このファイルを自動で読み込みます）：

```json
{
  "Urls": "http://127.0.0.1:5180",
  "AllowedHosts": "wwtool.example.com",
  "WwTool": {
    "DataRoot": "data",
    "ReverseProxy": {
      "Enabled": true,
      "KnownNetworks": [],
      "ClientIpHeader": ""
    }
  }
}
```

| キー | 説明 |
| --- | --- |
| `Urls` | バックエンドの待ち受けアドレス。**ローカル（`127.0.0.1`）だけで待ち受け**、外部からのアクセスは必ずリバースプロキシを通します |
| `AllowedHosts` | 自分のドメイン。複数ある場合はセミコロンで区切ります |
| `WwTool:DataRoot` | データフォルダ。相対パスはプログラムフォルダを基準にします。プログラムフォルダの外（`D:\wwtool-data`、`/var/lib/wwtool` など）に置くと、プログラムを更新してもデータに触れずに済みます |
| `WwTool:ReverseProxy:Enabled` | リバースプロキシの後ろに置くときは必ず有効にします。バックエンドがプロキシから転送された訪問者 IP とプロトコルを読むので、レート制限が訪問者ごとに働き、セッション Cookie に `Secure` が付きます。直接インターネットに公開する場合はオフのままにします。転送ヘッダーは無視され、なりすましを防ぎます |
| `WwTool:ReverseProxy:KnownNetworks` | 信頼するプロキシのネットワーク。既定ではローカルだけを信頼します。プロキシが別のマシンや Docker ネットワークにある場合は、そのネットワークを `["172.17.0.0/16"]` のように書きます |
| `WwTool:ReverseProxy:ClientIpHeader` | 訪問者 IP を読むリクエストヘッダー。既定は `X-Forwarded-For`。Cloudflare を使う場合は `CF-Connecting-IP` にします |

その他：

- 開発用のパスワードなしログイン API は、Development 環境で `EnableDevTools` を設定したときにだけ登録されます。本番のデプロイには現れません。
- `appsettings.json` の `ContentSecurityPolicy` は使用する外部の取得元（ゲームログインの本人確認、Kuro Games の API、外部の画像と動画、GitHub と jsDelivr 上の資料）を許可済みなので、通常は変更不要です。
- これらの設定は環境変数でも上書きできます。階層は `WwTool__DataRoot=/var/lib/wwtool` のようにダブルアンダースコアで表します。

<a id="option-a"></a>
## A. 自分の PC + Cloudflare Tunnel

グローバル IP もルーターのポート開放も不要で、HTTPS は Cloudflare が提供します。Cloudflare で管理しているドメインが必要で、PC は常に起動しておく必要があります。

1. **設定**：`appsettings.Production.json` の `ClientIpHeader` を `CF-Connecting-IP` にし、`KnownNetworks` は空のままにします（cloudflared がローカルからバックエンドに接続するため）。
2. **起動時にバックエンドを自動実行**：管理者として PowerShell を開きます（パスは実際の場所に合わせてください）：

   ```powershell
   $action = New-ScheduledTaskAction -Execute 'C:\wwtool\WwTool.Web.exe' -WorkingDirectory 'C:\wwtool'
   $trigger = New-ScheduledTaskTrigger -AtStartup
   $settings = New-ScheduledTaskSettingsSet -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1) -ExecutionTimeLimit 0
   Register-ScheduledTask -TaskName 'WwTool Web' -Action $action -Trigger $trigger -Settings $settings -User 'SYSTEM' -RunLevel Highest
   Start-ScheduledTask -TaskName 'WwTool Web'
   ```

   この PC で `http://127.0.0.1:5180` を開き、サイトが表示されることを確認します。
3. **トンネルの作成**：Cloudflare ダッシュボードの Zero Trust → Networks → Tunnels で Cloudflared トンネルを新規作成し、画面の案内に従って PC に cloudflared をインストールして、表示される `cloudflared service install <トークン>` を実行します（起動時に自動で動くサービスとして登録されます）。
4. **ドメインの割り当て**：そのトンネルの Public Hostname に自分のドメインを追加し、Service は `HTTP`、アドレスは `127.0.0.1:5180` にします。
5. ブラウザで `https://自分のドメイン` を開いて確認します。

<a id="option-b"></a>
## B. Linux サーバー + Caddy

Caddy が HTTPS 証明書の取得と更新を自動で行います。以下は Debian / Ubuntu の例です。

1. **アップロードとフォルダ**：

   ```bash
   sudo useradd --system --home /opt/wwtool --shell /usr/sbin/nologin wwtool
   sudo mkdir -p /opt/wwtool /var/lib/wwtool
   # publish/web 以下のファイルをすべて /opt/wwtool にコピーし、appsettings.Production.json を置く
   sudo chmod +x /opt/wwtool/WwTool.Web
   sudo chown -R wwtool:wwtool /opt/wwtool /var/lib/wwtool
   ```

   `appsettings.Production.json` では `DataRoot` を `/var/lib/wwtool`、`ReverseProxy:Enabled` を `true` にし、それ以外は既定のままにします（Caddy は同じマシン上にあるため）。
2. **systemd サービス**：`/etc/systemd/system/wwtool.service` を作成します：

   ```ini
   [Unit]
   Description=WwTool Web
   After=network-online.target
   Wants=network-online.target

   [Service]
   User=wwtool
   WorkingDirectory=/opt/wwtool
   ExecStart=/opt/wwtool/WwTool.Web
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now wwtool
   curl -I http://127.0.0.1:5180    # 200 が返れば OK
   ```

3. **Caddy**：[Caddy をインストール](https://caddyserver.com/docs/install)し、`/etc/caddy/Caddyfile` を編集します：

   ```
   wwtool.example.com {
       request_body {
           max_size 8MB
       }
       reverse_proxy 127.0.0.1:5180
   }
   ```

   ```bash
   sudo systemctl reload caddy
   ```

   集音記録のアップロードは最大 6 MB なので、リクエストボディの上限は 6 MB より大きくしてください。事前にドメインの DNS をこのサーバーに向け、ファイアウォールで 80 番と 443 番ポートを開けておく必要があります。

Caddy の前にさらに Cloudflare のプロキシ（オレンジの雲）を挟む場合は、`ClientIpHeader` を `CF-Connecting-IP` にします。

## 更新

1. 「パッケージの作成」の手順で発行し直します。
2. バックエンドを停止します（Windows：`Stop-ScheduledTask -TaskName 'WwTool Web'`、Linux：`sudo systemctl stop wwtool`）。
3. **先にデータフォルダをバックアップ**してから、新しいファイルでプログラムフォルダを上書きします（`appsettings.Production.json` は残します）。
4. バックエンドを起動し、サイトを開いて確認します。

## バックアップ

データフォルダ全体を定期的にバックアップしてください。特に重要なのは次のものです：

- `Local/Data/WebSite.db`：サイトアカウントと UID の紐付け
- `Local/Data` 内のその他のデータベース：集音記録、アカウント情報、キャラクターのスナップショット
- `Local/Data/keys/`：ログイン Cookie の暗号鍵。失うと全員が再ログインする必要があります

`Local/Cache` と `Local/Logs` はバックアップ不要です。

## 公開前のチェック

- [ ] `ReverseProxy:Enabled` が有効で、`AllowedHosts` が自分のドメインになっている
- [ ] バックエンドが `127.0.0.1` だけで待ち受けており、外部からプロキシを経由せずに 5180 番ポートへアクセスできない
- [ ] `https://` でサイトを開き、ホームの背景とお知らせ、集音統計、キャラクター詳細、設定ページの資料件数がすべて正常に表示される
- [ ] スマートフォンで一通り開き、下部ナビゲーション、お知らせの詳細、キャラクター詳細が正しく表示・クローズできる
- [ ] サイトアカウントを登録してログインし、ページを再読み込みしてもログインが保たれる
- [ ] データフォルダがバックアップ対象に入っている
