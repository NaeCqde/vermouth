# vermouth 仕様

VeraCrypt で暗号化したコンテナのパスワードを、自宅のサーバーから配り、パソコンの起動後に自動でマウントするための仕組み。
3 つの Rust プログラムからなる。仕様を変えたときは、このファイルも必ず更新する。

| ディレクトリ | 役割 |
|---|---|
| `server/` | パスワードを配る HTTP サーバー(`vermouth-server`、ntex) |
| `shared/` | 3 つに共通のクレート `vermouth_common`。ハンドシェイクと暗号化(`ClientHandshake`、`ServerAnswer`)、サーバーからの取得(`fetch_container`、feature `client`) |
| `client/` | パスワードを取得して VeraCrypt を動かすクライアント(`linux.sh` / `windows.bat` を呼ぶ) |
| `nanokvm/` | NanoKVM(RISC-V の KVM 機器)の上で動き、パソコンの電源オンを検知して、パスワードを USB キーボードとして入力する |

`nanokvm/directory/` は NanoKVM に置くファイルの一式(`/data/vermouth/` の実行ファイルと `.env`、`/etc/init.d/S99vermouth.sh`、`/etc/kvm/scripts/input-password.sh`)。実行ファイル `vermouth-nanokvm` は RISC-V 向けにビルドしたものをリポジトリに入れている。

## サーバー(`vermouth-server [HOST PORT]`)

待ち受けるアドレスは、次の順で最初に見つかったものになる。サーバーは環境変数を読まない。
1. 引数 `<ホスト> <ポート>`(これまでどおり)
2. `config.json` の `"listen"`(`host:port`。IPv6 は `[::]:9810`)

どれもなければエラーで終了する。引数の数が 0 でも 2 でもなければ使い方を出して終了する。ワーカーは 1。

設定 `config.json`(カレントディレクトリ、なければ実行ファイルのディレクトリ。どちらにもなければ起動時にエラーで終了):

```json
{ "server_key": "…", "listen": "0.0.0.0:9810", "devices": { "<端末の名前>": { "key": "…", "ip": "…", "source": "…", "mount": "…", "password": "…" } } }
```

- `server_key`: サーバーの秘密鍵(base64)。`vermouth-server server-key` で作る。config.json は他人に読ませない。
- `listen`: 引数なしで起動したときに待ち受ける `host:port`(省略可)。
- `devices`: 端末ごとの設定。`key` はその端末の**公開鍵**(base64。token から作った一方向の値で、token そのものは保存しない。`vermouth-server token` または `vermouth-server key` で作る)。`ip`(この端末が接続してくる元の IP アドレス。鍵と IP の**両方**が合わないと答えない)、`source`(コンテナのパス)、`mount`(マウント先)、`password`(パスワード)。

補助コマンド(config.json は不要): `vermouth-server token`(端末用の新しい TOKEN と、config.json 用の `key` を出す)、`vermouth-server key`(標準入力の token から `key` を出す)、`vermouth-server server-key`(サーバーの鍵対を出す)。

エンドポイント: **`POST /` だけ**。本文はハンドシェイクの第 1 メッセージ(バイナリ、256 バイトまで)。
- 開けない(このサーバーの鍵あてでない、壊れている、長すぎる)、または `devices` に鍵がなければ 404(本文なし)。
- 開けて、端末が見つかったら、`{source, mount, password}` の JSON を載せた第 2 メッセージを返す(200、`application/octet-stream`)。接続元の IP(`peer_addr`)が端末の `ip` と違えば 404。

### 通信の暗号化

HTTP の上で Noise の `IK` ハンドシェイク(`Noise_IK_25519_ChaChaPoly_BLAKE2s`、`shared/`)を 1 往復で行う。

- 端末ごとに固有の `TOKEN`。端末の鍵対は token から HKDF-SHA256 で作る。サーバーは公開鍵(`key`)だけを持つので、config.json が漏れても token は分からず、端末になりすませない。token は長いランダムな値にする(`vermouth-server token`。32 文字より短いと推測される)。
- クライアントはサーバーの公開鍵(`SERVER_KEY`)を固定(ピン留め)して持つ。秘密鍵を持たない者は答えられないので、経路上の偽サーバーは拒否される。
- 双方が静的鍵で互いを認証し、通信の鍵は双方の一時鍵から作る(前方秘匿性: 後で token やサーバー鍵が漏れても、記録した通信は開けない)。端末の公開鍵は暗号化されて送られ、経路からは見えない。
- 記録したリクエストを経路で再送されても、答えを開けるのはそのリクエストを作った本人だけ。改ざん・差し替えは認証で弾かれる。
- 守れるもの: 盗み見、改ざん、なりすまし(サーバー側も端末側も)、再送、IP の偽装による他の端末へのなりすまし(IP は追加の条件で、鍵が主)。守れないもの: 通信の存在とそのタイミング・大きさ、通信を落とすなどの妨害。端末の token とサーバーの秘密鍵は守ること。
- TLS ではないので、証明書は要らない。
- 端末の名前をログに出す。

## クライアント(`client/`)

`.env`(カレントディレクトリ、なければ実行ファイルのディレクトリ。または環境変数): `SERVER`(サーバーの URL)、`TOKEN`(この端末の token)、`SERVER_KEY`(サーバーの公開鍵)。
1. `POST $SERVER` にハンドシェイクの第 1 メッセージを送り、第 2 メッセージを開いて `{source, mount, password}` を得る。200 以外、または開けなければエラーで終了(終了コード 1)。
2. 環境変数 `SOURCE`、`MOUNT`、`PASSWORD` を渡して、スクリプトを実行し、終わりを待つ。
   - Linux/macOS: `sh run.sh`(`linux.sh` の中身は `printf '%s\n' "$PASSWORD" | veracrypt -t "$SOURCE" "$MOUNT"`)
   - Windows: `cmd /c run.bat`(`windows.bat` は `VeraCrypt.exe /q /v "%SOURCE%" /l %MOUNT% /p "%PASSWORD%"`)

## NanoKVM(`nanokvm/`)

`.env`: `SERVER`、`TOKEN`、`SERVER_KEY`(サーバーの取得用。クライアントと同じ)、`WAIT_TIME`(秒、必須)、`NANOKVM_SERVER`、`NANOKVM_USERNAME`、`NANOKVM_PASSWORD`、`MANUAL`(空でなければ手動)。

- **手動(`MANUAL` あり)**: パスワードを取得して入力し、終了する(`input-password.sh` が `MANUAL=true` で実行する)。
- **自動(既定。`S99vermouth.sh` が起動時に実行)**: 1 秒ごとに `/sys/class/gpio/gpio504/value` を読み、値が `0` で始まればパソコンの電源オンとみなす。電源が入った瞬間(前回は切、今回は入)に、
  1. NanoKVM の `POST /api/hid/reset` で HID をリセットし、
  2. `WAIT_TIME` 秒待ち、
  3. サーバーからパスワードを取得して、`POST /api/hid/paste`(`content` = パスワード + 改行、`langue` = `en`)で入力する。
  
  失敗は終了コード 1 で終了する。電源が切れたときはログに出すだけ。

## セキュリティ上の注意(現状)

- サーバーとの通信は HTTP の上で Noise IK のハンドシェイクを行い、端末ごとの token とサーバーの公開鍵のピン留めで相互に認証し、暗号化している(上の「通信の暗号化」)。経路(ルーター)が乗っ取られても、パスワードは読めず、サーバーにもなりすませない。
- **このバージョンで通信の形式が変わった。** 古いクライアント・古い `vermouth-nanokvm` は新しいサーバーと話せない(サーバーは 404)。全部を同じバージョンにすること。`nanokvm/directory/data/vermouth/vermouth-nanokvm` は、この版のソースから CI と同じ RISC-V 向けツールチェーン(`ghcr.io/rust-cross/rust-musl-cross:riscv64gc-musl`)で作った `vermouth-nanokvm-Linux-riscv64` に差し替え済み(SHA-256 `4f8a45dec547d8d554ee02742a312faea1e4da7e09ffec3ec329304460eed83a`)。ソースを変えたらリリースの同名ファイルで置き換え直すこと。
- 端末の識別は鍵(token から作る)と接続元 IP の両方。IP だけでは通らず、鍵だけでも別の IP からは通らない。
- token は端末ごとに固有で、サーバーには保存されない(公開鍵だけ)。サーバーの秘密鍵は config.json に入る。
- パスワードは環境変数でスクリプトに渡る。Windows 版は VeraCrypt の引数(`/p`)に載るため、プロセス一覧から見える。Linux 版は変数を引用符で囲み `printf` で渡すので、空白や `*`、`-n` などを含むパスワードやパスでも分割・展開されない。
- **メモリ上のパスワード。** クライアントと `vermouth-nanokvm` は、確保したヒープを解放するたびに 0 で上書きする(`shared/src/zero_alloc.rs` の `ZeroOnFree` を `#[global_allocator]` にしている)。復号した応答・JSON・HTTP ライブラリの内部バッファも対象で、パスワードを入力した後も動き続ける `vermouth-nanokvm` に古いコピーが残らない。`Container` は drop 時に `password` を明示的にも消す。対象外: スタック、レジスタ、スワップ、まだ生きているブロック、子プロセスの環境変数(OS が持つ)。`shared/tests/zero_on_free.rs`(Linux)が、解放後のコピーが残らないことを `/proc/self/mem` で確かめる。サーバーは設定にパスワードを持つのが役目なので対象外。
- `config.json` と `.env` には秘密が入る。リポジトリに入れない(`.gitignore` で除外する)。
- NanoKVM の `NANOKVM_USERNAME` / `NANOKVM_PASSWORD` は `.env` にあるが、コードでは使っていない(`/api/hid/*` へ認証なしで送っている)。
