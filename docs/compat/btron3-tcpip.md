# BTRON3 OS 仕様編 3.10 TCP/IP マネージャ

> 親Issue: [#42](https://github.com/kitanou/chokanbun/issues/42) / 基準: os_spec/shell/tcpip.html
> 実装: `user/btron/tcpip.mkn`。試験: `描試` の `描試二十八`（9 項目）。

## 概要

ネットワーク装置とスタックが無いので、**行程内のループバックだけ**のソケット層（127.x.y.z と 0.0.0.0 のみ。他の宛先は `EX_HOSTUNREACH`）。28 関数すべてが呼べ、同じ行程のソケット同士で `SOCK_STREAM`（listen / connect / accept）と `SOCK_DGRAM`（bind / sendto / recvfrom）が通る。

## 関数（28/28）

`so_start` `so_finish` `so_socket` `so_bind` `so_listen` `so_accept` `so_connect` `so_close` `so_shutdown` `so_read` `so_write` `so_recv` `so_recvfrom` `so_recvmsg` `so_send` `so_sendto` `so_sendmsg` `so_select` `so_fcntl` `so_ioctl` `so_getsockopt` `so_setsockopt` `so_getsockname` `so_getpeername` `so_gethostbyname` `so_gethostbyaddr` `so_gethostname` `so_sethostname`

誤りコード（原文の `((-n) << 16)`、n = 401〜429）は `tcpip.mkn` で定義した。`EX_FAULT` は `er.mkn` に無いので 0xFFFFFFFFFFFE0022 とした。

## 選んだ設計

- **待たない**: 待つ処理を持たないので、待つはずの `accept`・読み・書きは常に `O_NDELAY` として働き、待つ場面で `EX_WOULDBLOCK` を返す。`O_NDELAY` は保持するが挙動は変わらない。
- ソケット表は行程ごと（0x407F4000、16 個）。行程をまたぐ接続はできない。
- `SOCK_STREAM` は `connect` の時点で `listen` 側の待ち行列（backlog 最大 8）に接続済みソケットを積む。データは 1 本 1024 B の環。`shutdown` と `close` は相手に終わり（読みが 0）を伝え、`close` 後の相手への送信は `EX_CONNABORTED`。
- `SOCK_DGRAM` は bind したポートへ送る。受信待ち行列は 1024 B で `[長さ][送り手のポート][本体]`、1 通 500 B まで（超えると `EX_MSGSIZE`）。宛先ポートが無ければ捨てる（UDP と同じ）。`sendmsg`/`recvmsg` は 1 通にまとめる／分ける。
- `so_gethostbyname` / `so_gethostbyaddr` は `localhost` と自分のホスト名（`so_sethostname`、31 文字まで。長い名は 31 文字に切る。ホスト名はシステムに 1 つで、共有画面の塊 0x63E86000 に置く）、127.x.y.z だけ解決する。
- 値が原文に無い `FIONREAD` は BSD の 0x4004667F。`SIOCATMARK` は常に 0。`SO_KEEPALIVE` は原文どおり未対応（`EX_NOPROTOOPT`）。

## 未対応

実ネットワーク、`SOCK_RAW`・ICMP、MSG_OOB、複数行程の間の接続、`SO_LINGER` などの残りのソケットオプション、`so_select` の待ち時間（常に即時）。

## 原文との照合（2026-11-30、#42）

原文（tcpip.html）を読み直し、読んで見つかった次の不具合を直した。

- `so_connect`: 待ち受け（listen 済み）のソケットだけを探す。以前は同じポートを持つ最初のストリームソケットを探したので、受け付けたソケットが待ち受けより若い番号の槽にあると `EX_CONNREFUSED` になった。
- 受信（`so_recv`・`so_recvfrom`・`so_read`・`so_recvmsg`）の `MSG_OOB` と未定義の旗は `EX_OPNOTSUPP`（送信と同じ）。以前は黙って無視した。
- `so_bind`: 結び付けたアドレスを記録し、`so_getsockname` で返す（以前は常に 127.0.0.1）。
- `so_recvmsg`: ストリームの `MSG_PEEK` を複数の iovec に受けると、先頭から続いたデータを分けて入れる（以前は iovec ごとに先頭を覗いて同じデータを繰り返した）。

**根本の差**: 原文の TCP/IP マネージャは LAN 通信のためのもので、このシステムには網の装置（virtio-net など）も TCP/IP の実装も無い。ソケットは同じプロセスの中のループバック（127.x）だけで、遠隔のアドレスは `EX_HOSTUNREACH`。そのため台帳で確認済みにしたのは、遠隔のホストに関わらない `so_start`・`so_read`・`so_write`・`so_shutdown`・`so_getpeername`・`so_gethostname`・`so_close`・`so_sethostname` だけ。他は、LAN が無いこと、`so_finish` の `ER_BUSY`、`so_select`・`so_connect` が待たない・時間切れが無いこと、`O_NDELAY` が効かないこと、`SO_DEBUG`・`SO_BROADCAST` などのオプション、`SOCK_RAW`・ICMP などで未確認。

## 記述子の誤りの照合（2026-12-03、#42）

- 原文はどの関数も、記述子の値が不正なら `EX_PAR`、ソケットが無効なら `EX_BADF` とする。以前は両方とも `EX_BADF` だったので、負や範囲外（16 以上）の値は `EX_PAR`、範囲内で開いていない記述子は `EX_BADF` に分けた（記述子を受ける 13 の関数すべて）。
- これで `so_close` を確認済みにした（3.10 は 7 関数）。

## ホスト情報の照合（2026-12-07、#42）

- `so_gethostbyaddr`: 原文のエラーは `EX_ADR`・`EX_HOSTUNREACH` だけなので、`type` が `AF_INET` でない・`len` が 4 でないアドレスは `EX_HOSTUNREACH`（ホストが見つからない）にした（以前は原文に無い `EX_PAR`）。
- `so_gethostbyname`・`so_gethostbyaddr`: `h_aliases` は原文のとおり NULL（以前は空のリストを指した）。`so_gethostbyname` の名は NUL まで 1 バイトずつ読めるかを調べる（以前は 32 バイトを決め打ちで調べた）。
- LAN も名前解決のサーバも無いので、他のホストは見つからず（`EX_HOSTUNREACH`）、`EX_TIMEDOUT` の場面は無い。これで 2 関数を確認済みにした（3.10 は 10 関数）。

## ソケットオプション（2026-12-10、#42）

- `so_getsockopt`・`so_setsockopt` に `SO_DEBUG`・`SO_DONTROUTE`・`SO_BROADCAST`・`SO_OOBINLINE`（値を覚えて返す）、`SO_LINGER`（8 B）、`IP_OPTIONS`（40 B まで）を足した。
- 短い optlen は、原文の一覧に無い `EX_PAR` でなく `EX_FAULT`（不正なオプション指定）にした。
- 網が無いので、オプションは送受信の動きを変えない。この差は台帳で認めた（△）。

## 帯域外データ（2026-12-10、#42）

- ストリームの `MSG_OOB` の送信は、最後の 1 バイトを帯域外データにする（BSD と同じ）。以前は原文の `so_send` のエラーに無い `EX_OPNOTSUPP` を返していた。
- 受け手は印の位置を覚え、普通の受信は印の手前で止まる。印に着くと `so_ioctl` の `SIOCATMARK` が 1 を返す（以前は常に 0）。
- `MSG_OOB` の受信は覚えた 1 バイトを返し、無ければ `EX_WOULDBLOCK`。`SO_OOBINLINE` なら帯域外の 1 バイトも印の位置に入る。
- データグラムには帯域外データが無いので、送信の `MSG_OOB` は普通に送り、受信の `MSG_OOB` は `EX_OPNOTSUPP`。
- `so_ioctl` を確認済みにした（3.10 は 11 関数）。

## so_select の待ちと so_finish（2026-12-10、#42）

- `so_select` は、準備のできたものが無く tmout があれば、その時間だけ待ってからもう一度調べる（0 なら時間切れ）。efds は、まだ取り出していない帯域外の 1 バイトのあるソケット（`SO_OOBINLINE` なら印をまだ越えていないもの）。
- tmout = NULL（無限に待つ）は、行程の中のループバックでは待っても状態が変わらないので、直ちに 0 を返す。この差は台帳で認めた（△）。
- `so_finish` の `ER_BUSY`（TCP/IP のロック中）は、他の行程と共有する TCP/IP マネージャもロックも無いので起きない。この差も台帳で認めた（△）。
- `so_accept`・`so_fcntl` の O_NDELAY（非ブロック）: どのソケットも待たないので、O_NDELAY の有無で振る舞いは変わらない。待つと終わらないため。この差も台帳で認めた（△）。これで 3.10 の 28 関数に未確認は無くなった（後の見直しで確認済 10・差を認めて確認済 18）。

## 見直し（2026-12-10、#42）

- `SIOCATMARK`: 原文は「帯域外データを受信しているとき 1」とだけ言う。BSD の「印に着いているとき」でなく字義どおりに読み、取り出していない帯域外データがある間（`SO_OOBINLINE` では印を越えるまで）1 にした。`so_select` の efds と同じ条件。読み方が原文から決まらないので (d) で差を認めた（△）。これで 3.10 は確認済 10・差を認めて確認済 18。
- `so_sendmsg` の `MSG_OOB`（ストリーム）は、全部の iovec を集めて一度に送る（以前は iovec ごとに送り、各 iovec の最後の 1 バイトが帯域外になっていた）。受信環（1024 B）に入らなければ `EX_WOULDBLOCK`。
- `so_recvmsg`（ストリーム）は、iovec に満たない受信で止まる。帯域外データの印を越えて次の iovec へ読まない。
- `so_select` の負の時間は待たない（原文のエラーは `EX_ADR` だけなので `EX_PAR` を返さない）。
