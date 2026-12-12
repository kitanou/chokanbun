# BTRON3 OS 仕様編 適合性マトリクス（関数単位。生成物）

> 親Issue: [#42](https://github.com/kitanou/chokanbun/issues/42)。`python3 tools/spec_matrix.py matrix <作業ディレクトリ>` で生成（原文の取得は `fetch`）。
> 原文は ISO-2022-JP の HTML を `iconv` で変換して読んだ。本文は転載せず、関数名・エラーコード名だけを記録する。

## 読み方

- 実装: `user/btron/*.mkn` に同名の関数（`記號「名」` か `術曰「名」`）があるか。
- 試験: `user/btron_*.mkn`（互換層の試験プログラム）がその名前を呼んでいるか。
- 本体に現れないエラー: 原文のエラーコードのうち、**その関数の本体に名前が直接現れないもの**。他の関数が返す場合や、そもそも未対応の場合がある（要確認）。第1章は核が返すので対象外。
- 3.8 は日本語名の関数で実装している。定義の直前の註に BTRON 名が書いてあるものを実装済みと数える（誤差があり得る）。対応は [design-object-model.md](design-object-model.md) と [btron3-conformance.md](btron3-conformance.md) の 3.8 の行を参照。
- 状態は機械的な判定で、「適合確認済」は [btron3-ledger.md](btron3-ledger.md) で基準 1〜8 をすべて満たした関数だけに注記で付ける（97 関数）。
- 注記: [btron3-matrix-notes.tsv](btron3-matrix-notes.tsv) から入れる。「実装依存」は原文が実装に任せる画面デザイン（[btron3-phase3-gap.md](btron3-phase3-gap.md) の A）で、操作の意味は仕様どおり。注記だけ直すときは `python3 tools/spec_matrix.py renote docs/compat/btron3-matrix.md`。

- 引数: 原型の引数の数と、実装の受ける引数の数が合うか（○ 合う、× 合わない、— 比べられない）。型・意味までは見ない。

## 集計

| 節 | 関数 | 実装 | 実装＋試験 |
|---|---|---|---|
| 1.1 プロセス／タスク管理 | 16 | 16 | 16 |
| 1.2 メッセージ管理 | 8 | 8 | 8 |
| 1.3 タスク間通信 | 19 | 19 | 19 |
| 1.4 グローバル名 | 3 | 3 | 3 |
| 1.5 メモリ管理 | 19 | 19 | 13 |
| 1.6 ファイル管理 | 41 | 41 | 41 |
| 1.7 デバイス管理 | 9 | 9 | 9 |
| 1.8 イベント管理 | 20 | 20 | 20 |
| 1.9 時計管理 | 4 | 4 | 4 |
| 1.10 システム管理 | 4 | 4 | 4 |
| 2.3 基本関数 | 37 | 37 | 35 |
| 2.4 図形描画関数 | 42 | 42 | 42 |
| 2.5 文字(列)描画関数 | 20 | 20 | 20 |
| 2.6 ポインタ制御関数 | 6 | 6 | 6 |
| 3.1 ウィンドウマネージャ | 51 | 51 | 51 |
| 3.2 メニューマネージャ | 15 | 15 | 15 |
| 3.3 パーツマネージャ | 33 | 33 | 32 |
| 3.4 パネルマネージャ | 12 | 12 | 12 |
| 3.5 トレーマネージャ | 10 | 10 | 10 |
| 3.6 データマネージャ | 7 | 7 | 7 |
| 3.7 テキスト入力プリミティブ | 8 | 8 | 8 |
| 3.8 実身／仮身マネージャ | 60 | 60 | 56 |
| 3.9 フォントマネージャ | 14 | 14 | 14 |
| 3.10 TCP/IP マネージャ | 28 | 28 | 28 |
| 3.11 印刷マネージャ | 9 | 9 | 9 |
| **合計** | **495** | **495** | **482** |

## 1.1 プロセス／タスク管理（16 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `cre_prc` | `WERR cre_prc(LINK* lnk, W pri, MESSAGE* msg)` | `msg.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOMEM` `ER_NOSPC` `ER_PPRI` `ER_REC` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ext_prc` | `VOID ext_prc(W code)` | `msg.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ter_prc` | `ERR ter_prc(W pid, W code, W opt)` | `proc.mkn` | ○ | あり | `ER_SELF` `ER_NOPRC` `ER_LEVEL` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_pri` | `WERR chg_pri(W id, W pri, W opt)` | `proc.mkn` | ○ | あり | `ER_NOPRC` `ER_ID` `ER_PPRI` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `prc_sts` | `WERR prc_sts(W pid, P_STATE* buff, TC* name)` | `proc.mkn` | ○ | あり | `ER_ADR` `ER_NOPRC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_usr` | `ERR chg_usr(P_USER* buff)` | `proc.mkn` | ○ | あり | `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_usr` | `WERR get_usr(W pid, P_USER* buff)` | `proc.mkn` | ○ | あり | `ER_ADR` `ER_NOPRC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_inf` | `ERR get_inf(W pid, P_INFO* buff)` | `proc.mkn` | ○ | あり | `ER_ADR` `ER_NOPRC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_tsk` | `WERR cre_tsk(FP entry, W pri, W arg)` | `proc.mkn` | ○ | あり | `ER_ADR` `ER_PPRI` `ER_LIMIT` `ER_NOMEM` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ext_tsk` | `VOID ext_tsk()` | `proc.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ter_tsk` | `ERR ter_tsk(W tskid)` | `proc.mkn` | ○ | あり | `ER_ID` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `slp_tsk` | `ERR slp_tsk(W time)` | `proc.mkn` | ○ | あり | `ER_NONE` `ER_MINTR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wup_tsk` | `ERR wup_tsk(W tskid)` | `proc.mkn` | ○ | あり | `ER_ID` `ER_LIMIT` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `can_wup` | `WERR can_wup(W tskid)` | `proc.mkn` | ○ | あり | `ER_ID` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dly_tsk` | `ERR dly_tsk(W time)` | `proc.mkn` | ○ | あり | `ER_MINTR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_tid` | `W get_tid()` | `proc.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.2 メッセージ管理（8 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `snd_msg` | `ERR snd_msg(W pid, MESSAGE* msg, W opt)` | `msg.mkn` | ○ | あり | `ER_ADR` `ER_MINTR` `ER_NOPRC` `ER_NOSPC` `ER_PAR` `ER_SELF` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rcv_msg` | `WERR rcv_msg(W t_mask, MESSAGE* msg, W msgsz, W opt)` | `msg.mkn` | ○ | あり | `ER_ADR` `ER_MINTR` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `clr_msg` | `ERR clr_msg(W t_mask, W last_mask)` | `msg.mkn` | ○ | あり | `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `req_tmg` | `ERR req_tmg(W time, W code)` | `msg.mkn` | ○ | あり | `ER_NOSPC` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `can_tmg` | `ERR can_tmg()` | `msg.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `def_msg` | `ERR def_msg(W t_mask, FP msghdr)` | `msg.mkn` | ○ | あり | `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ret_msg` | `ERR ret_msg(W ret)` | `msg.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `brk_msg` | `ERR brk_msg()` | `msg.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.3 タスク間通信（19 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `cre_sem` | `WERR cre_sem(W cnt, UW opt)` | `sync.mkn` | ○ | あり | `ER_NOSPC` `ER_LIMIT` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_sem` | `ERR del_sem(ID id)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `sig_sem` | `ERR sig_sem(ID id)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_LIMIT` `ER_NOEXS` `ER_OBJ` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wai_sem` | `ERR wai_sem(ID id, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` `ER_OBJ` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_flg` | `WERR cre_flg(W ptn, UW opt)` | `sync.mkn` | ○ | あり | `ER_NOSPC` `ER_LIMIT` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_flg` | `ERR del_flg(ID id)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_flg` | `ERR set_flg(ID id, W ptn)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `clr_flg` | `ERR clr_flg(ID id, W ptn)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wai_flg` | `WERR wai_flg(ID id, W ptn, UW mode, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_mbf` | `WERR cre_mbf(W bufsz, W max, UW opt)` | `sync.mkn` | ○ | あり | `ER_NOSPC` `ER_LIMIT` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_mbf` | `ERR del_mbf(ID id)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `snd_mbf` | `ERR snd_mbf(ID id, VP msg, W sz, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rcv_mbf` | `WERR rcv_mbf(ID id, VP msg, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_por` | `WERR cre_por(W maxcmsz, W maxrmsz, UW opt)` | `sync.mkn` | ○ | あり | `ER_NOSPC` `ER_LIMIT` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_por` | `ERR del_por(ID id)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cal_por` | `WERR cal_por(ID id, UW calptn, VP msg, W cmsz, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `acp_por` | `WERR acp_por(ID id, UW acpptn, W *rdv, VP msg, TMOUT tmo)` | `sync.mkn` | ○ | あり | `ER_DLT` `ER_ID` `ER_MINTR` `ER_NOEXS` `ER_NONE` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fwd_por` | `ERR fwd_por(ID id, UW calptn, W rdv, VP msg, W cmsz)` | `sync.mkn` | ○ | あり | `ER_ID` `ER_NOEXS` `ER_OBJ` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rpl_rdv` | `ERR rpl_rdv(W rdv, VP msg, W rmsz)` | `sync.mkn` | ○ | あり | `ER_OBJ` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.4 グローバル名（3 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `cre_nam` | `WERR cre_nam(TC* name, W data, W opt)` | `gname.mkn` | ○ | あり | `ER_ADR` `ER_EXS` `ER_NOEXS` `ER_NOSPC` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_nam` | `ERR del_nam(TC* name)` | `gname.mkn` | ○ | あり | `ER_ADR` `ER_NOEXS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_nam` | `ERR get_nam(TC* name, W* data)` | `gname.mkn` | ○ | あり | `ER_ADR` `ER_NOEXS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.5 メモリ管理（19 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `get_mbk` | `ERR get_mbk( VP *adr, W nblk, UW atr )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rel_mbk` | `ERR rel_mbk( VP adr )` | `mem.mkn` | ○ | あり | `ER_MPTR` `ER_CTX` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mbk_sts` | `ERR mbk_sts( M_STATE *sts )` | `mem.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `malloc` | `void* malloc( size_t size )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `calloc` | `void* calloc( size_t nelem, size_t elsize )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `realloc` | `void* realloc( void *ptr, size_t size )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `free` | `void free( void *ptr )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Smalloc` | `void* Smalloc( size_t size )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Scalloc` | `void* Scalloc( size_t nelem, size_t elsize )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Srealloc` | `void* Srealloc( void *ptr, size_t size )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Sfree` | `void Sfree( void *ptr )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Kmalloc` | `void* Kmalloc( size_t size )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Kcalloc` | `void* Kcalloc( size_t nelem, size_t elsize )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Krealloc` | `void* Krealloc( void *ptr, size_t size )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Kfree` | `void Kfree( void *ptr )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Vmalloc` | `void* Vmalloc( size_t size )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Vcalloc` | `void* Vcalloc( size_t nelem, size_t elsize )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Vrealloc` | `void* Vrealloc( void *ptr, size_t size )` | `mem.mkn` | ○ | なし | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `Vfree` | `void Vfree( void *ptr )` | `mem.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.6 ファイル管理（41 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `get_lnk` | `WERR get_lnk(TC *path, LINK *lnk, W mode)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_FNAME` `ER_IO` `ER_NOFS` `ER_NOEXS` `ER_NOSPC` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_wrk` | `ERR chg_wrk(LINK *lnk)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_fil` | `WERR cre_fil(LINK *lnk, TC *name, A_MODE *mode, UH atype, W opt)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_EXS` `ER_FNAME` `ER_IO` `ER_LIMIT` `ER_NODSK` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_RONLY` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cre_lnk` | `ERR cre_lnk(LINK *lnk, F_LINK *ref, W opt)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_EXS` `ER_FNAME` `ER_IO` `ER_LIMIT` `ER_NODSK` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_RONLY` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gen_fil` | `WERR gen_fil(LINK *lnk, TC *name, F_STATE *stat, F_LINK *ref, W opt)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_EXS` `ER_FNAME` `ER_IO` `ER_LIMIT` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_RONLY` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `opn_fil` | `WERR opn_fil(LINK *lnk, W o_mode, TC *pwd)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_IO` `ER_LIMIT` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_PWD` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cls_fil` | `ERR cls_fil(W fd)` | `file.mkn` | ○ | あり | `ER_FD` `ER_IO` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_fil` | `WERR del_fil(LINK *org, LINK *lnk, W force)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_IO` `ER_LOCK` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PERM` `ER_REC` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `see_rec` | `ERR see_rec(W fd, W offset, W mode, W *recnum)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_REC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fnd_rec` | `WERR fnd_rec(W fd, W mode, UW typemask, UH subtype, W *recnum)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_PAR` `ER_REC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fnd_lnk` | `ERR fnd_lnk(W fd, W mode, LINK *lnk, UH subtype, W *recnum)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_NOSPC` `ER_NOEXS` `ER_NOFS` `ER_PAR` `ER_REC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rea_rec` | `WERR rea_rec(W fd, W offset, B *buf, W size, W *r_size, UH *subtype)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_ENDR` `ER_FD` `ER_IO` `ER_LOCK` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wri_rec` | `ERR wri_rec(W fd, W offset, B *buf, W size, W *r_size, UH *subtype, UW units)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_ENDR` `ER_FD` `ER_IO` `ER_LOCK` `ER_NODSK` `ER_PAR` `ER_SZOVR` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ins_rec` | `ERR ins_rec(W fd, B *buf, W size, W type, UH subtype, UW units)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_LIMIT` `ER_NODSK` `ER_NOEXS` `ER_PAR` `ER_REC` `ER_SZOVR` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `apd_rec` | `ERR apd_rec(W fd, B *buf, W size, W type, UH subtype, UW units)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_LIMIT` `ER_NODSK` `ER_NOEXS` `ER_PAR` `ER_REC` `ER_SZOVR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `del_rec` | `WERR del_rec(W fd)` | `file.mkn` | ○ | あり | `ER_BUSY` `ER_ENDR` `ER_FD` `ER_IO` `ER_LOCK` `ER_NOSPC` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `trc_rec` | `ERR trc_rec(W fd, W size)` | `file.mkn` | ○ | あり | `ER_ENDR` `ER_FD` `ER_IO` `ER_LOCK` `ER_PAR` `ER_REC` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `xch_fil` | `ERR xch_fil(W fd_1, W fd_2)` | `file.mkn` | ○ | あり | `ER_FD` `ER_IO` `ER_LOCK` `ER_NOSPC` `ER_PAR` `ER_XFS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `loc_rec` | `ERR loc_rec(W fd, W mode)` | `file.mkn` | ○ | あり | `ER_ENDR` `ER_FD` `ER_IO` `ER_LIMIT` `ER_LOCK` `ER_MINTR` `ER_NOSPC` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chk_fil` | `WERR chk_fil(LINK *lnk, W mode, TC *pwd)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_PWD` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fmd` | `ERR chg_fmd(LINK *lnk, A_MODE *mode)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fat` | `ERR chg_fat(LINK *lnk, W attr)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_PAR` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fpw` | `ERR chg_fpw(W fd, TC *pwd)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_FD` `ER_ADR` `ER_NOSPC` `ER_IO` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fnm` | `ERR chg_fnm(LINK *lnk, TC *name)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_FNAME` `ER_PERM` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_ftm` | `ERR chg_ftm(LINK *lnk, F_TIME *times)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fil_sts` | `WERR fil_sts(LINK *lnk, TC *name, F_STATE *stat, F_LOCATE *locat)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ofl_sts` | `WERR ofl_sts(W fd, TC *name, F_STATE *stat, F_LOCATE *locat)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_FD` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `lnk_sts` | `WERR lnk_sts(LINK *lnk, F_LINK *stat)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOLNK` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `syn_lnk` | `WERR syn_lnk(LINK *lnk, W opt)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOLNK` `ER_NOSPC` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_dfm` | `ERR get_dfm(DA_MODE *mode)` | `file.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_dfm` | `ERR set_dfm(DA_MODE *mode)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `att_fls` | `ERR att_fls(TC *dev, TC *name, LINK *lnk, UW mode)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_EXS` `ER_FNAME` `ER_IO` `ER_LIMIT` `ER_NODEV` `ER_NOEXS` `ER_NOMDA` `ER_NOSPC` `ER_TRON` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `det_fls` | `ERR det_fls(TC *dev, W eject)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_IO` `ER_NOEXS` `ER_NOFS` `ER_NOMDA` `ER_NOSPC` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `syn_fls` | `ERR syn_fls(VOID)` | `file.mkn` | ○ | あり | `ER_IO` `ER_NOMDA` `ER_NOSPC` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fls_sts` | `WERR fls_sts(TC *dev, FS_STATE *buff)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_IO` `ER_NODEV` `ER_NOEXS` `ER_NOMDA` `ER_NOSPC` `ER_TRON` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fls` | `ERR chg_fls(TC *dev, TC *fs_name, TC *fs_locate)` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_EXS` `ER_FNAME` `ER_IO` `ER_NODEV` `ER_NOEXS` `ER_NOMDA` `ER_NOSPC` `ER_RONLY` `ER_TRON` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_nlk` | `WERR get_nlk(LINK *lnk)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_IO` `ER_NOFS` `ER_NOEXS` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `lst_fls` | `WERR lst_fls(F_ATTACH *buff, W cnt)` | `file.mkn` | ○ | あり | `ER_ADR` `ER_NOFS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `map_rec` | `WERR map_rec(W fd, W offset, B **addr, W size, W mode)` | `file.mkn` | ○ | あり | `ER_FD` `ER_REC` `ER_ADR` `ER_ENDR` `ER_LOCK` `ER_IO` `ER_PAR` `ER_NOSPT` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ump_rec` | `ERR ump_rec(W fd, W mapid)` | `file.mkn` | ○ | あり | `ER_FD` `ER_NOEXS` `ER_IO` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_fsm` | `WERR chg_fsm( TC *dev, UW mode )` | `file.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_IO` `ER_PAR` `ER_NOFS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.7 デバイス管理（9 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `opn_dev` | `WERR opn_dev(TC* dev, W o_mode, W* error)` | `dev.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_LIMIT` `ER_MINTR` `ER_NODEV` `ER_NOEXS` `ER_NOMDA` `ER_NOSPC` `ER_PAR` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cls_dev` | `ERR cls_dev(W dd, W eject, W* error)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_DD` `ER_IO` `ER_MINTR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rea_dev` | `ERR rea_dev(W dd, W start, B* buf, W size, W* a_size, W* error)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DD` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_MINTR` `ER_NODEV` `ER_NOMDA` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wri_dev` | `ERR wri_dev(W dd, W start, B* buf, W size, W* a_size, W* error)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DD` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_MINTR` `ER_NODEV` `ER_NOMDA` `ER_PAR` `ER_RONLY` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_dmd` | `ERR chg_dmd(TC* dev, W mode)` | `dev.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_NOEXS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dev_sts` | `ERR dev_sts(TC* dev, DEV_STATE* buf)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_dev` | `WERR get_dev(TC* dev, W devno)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_NOEXS` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `lst_dev` | `WERR lst_dev(DEV_INFO* dev, W ndev)` | `dev.mkn` | ○ | あり | `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `sus_dev` | `WERR sus_dev(UW mode)` | `dev.mkn` | ○ | あり | `ER_BUSY` `ER_PAR` `ER_LIMIT` `ER_MINTR` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |

## 1.8 イベント管理（20 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `get_evt` | `WERR get_evt(W t_mask, EVENT* evt, W opt)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_IO` `ER_PAR` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `put_evt` | `ERR put_evt(EVENT* evt, W opt)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_IO` `ER_NOSPC` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `clr_evt` | `ERR clr_evt(W t_mask, W last_mask)` | `evt.mkn` | ○ | あり | `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_pdp` | `WERR get_pdp(PNT* pos)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_pdp` | `WERR set_pdp(PNT pos)` | `evt.mkn` | ○ | あり | `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_PAR` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_etm` | `ERR get_etm(UW* time)` | `evt.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_kmp` | `ERR get_kmp(KeyMap keymap)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_emk` | `WERR chg_emk(W mask)` | `evt.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_krp` | `ERR set_krp(W offset, W interval)` | `evt.mkn` | ○ | あり | `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_krp` | `ERR get_krp(W* offset, W* interval)` | `evt.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_krm` | `ERR set_krm(KeyMap keymap)` | `evt.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_krm` | `ERR get_krm(KeyMap keymap)` | `evt.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_kid` | `ERR get_kid(KBD_ID* id)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_ktb` | `WERR get_ktb(KeyTab* keytab)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_ktb` | `ERR set_ktb(KeyTab* keytab)` | `evt.mkn` | ○ | あり | `ER_ADR` `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_PAR` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `chg_pda` | `WERR chg_pda(W atr)` | `evt.mkn` | ○ | あり | `ER_BUSY` `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_PAR` `ER_NOSPC` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `sig_buz` | `ERR sig_buz(W type)` | `evt.mkn` | ○ | あり | `ER_DEV` `ER_ERDEV` `ER_IO` `ER_NODEV` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ctl_buz` | `ERR ctl_buz(W kind, UW *val)` | `evt.mkn` | ○ | あり | `ER_PAR` `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `req_evt` | `ERR req_evt(W t_mask)` | `evt.mkn` | ○ | あり | `ER_PAR` `ER_LIMIT` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `las_evt` | `WERR las_evt(W t_mask)` | `evt.mkn` | ○ | あり | `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.9 時計管理（4 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `get_tim` | `ERR get_tim(STIME* time, TIMEZONE* tz)` | `clk.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_tim` | `ERR set_tim(STIME time, TIMEZONE* tz)` | `clk.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_tod` | `ERR get_tod(DATE_TIM* dt, STIME time, Bool local)` | `clk.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `set_tod` | `ERR set_tod(DATE_TIM* dt, STIME* time, Bool local)` | `clk.mkn` | ○ | あり | `ER_ACCES` `ER_ADR` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 1.10 システム管理（4 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `def_exc` | `ERR def_exc(W exckind, FP exchdr)` | `exc.mkn` | ○ | あり | `ER_ADR` `ER_CTX` `ER_PAR` | —（核が返す） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ret_exc` | `VOID ret_exc(W ret)` | `exc.mkn` | ○ | あり | — | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_ver` | `ERR get_ver(T_VER* version)` | `sys.mkn` | ○ | あり | `ER_ADR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `get_cnf` | `WERR get_cnf(TC* name, VP value, W len)` | `sys.mkn` | ○ | あり | `ER_ADR` `ER_NOEXS` `ER_PAR` | —（核が返す） | **適合確認済**（[台帳](btron3-ledger.md)） |

## 2.3 基本関数（37 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `gini_dsp` | `ERR gini_dsp (W mode)` | `dp.mkn` | ○ | なし | `EG_NOSP` | `EG_NOSP` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfin_dsp` | `ERR gfin_dsp ( )` | `dp.mkn` | ○ | なし | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcls_env` | `ERR gcls_env ( GID gid )` | `dp.mkn` | ○ | あり | `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gopn_dev` | `GID gopn_dev ( TC *dev, B *par )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_DEV` `EG_LIMIT` `EG_NOEXS` `EG_NOSPC` | `EG_DEV` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gopn_mem` | `GID gopn_mem ( TC *dev, BMP *bmap, B *par )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_DEV` `EG_LIMIT` `EG_NOEXS` `EG_NOSPC` `EG_PAR` | `EG_DEV` `EG_NOSPC` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gnew_env` | `GID gnew_env ( GID gid )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_LIMIT` `EG_NOSPC` | `EG_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gini_env` | `ERR gini_env ( GID gid )` | `dp.mkn` | ○ | あり | `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_spc` | `ERR gget_spc ( TC *dev, DEVSPEC *buf )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_NOEXS` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_dev` | `ERR gget_dev ( W gid, TC dev[11] )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_dsp` | `ERR gget_dsp ( W gid, DEVSPEC *buf )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_csp` | `ERR gget_csp ( W gid, CSPEC *buf )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_DEV` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_bcs` | `ERR gset_bcs ( GID gid, CSPEC *cspec )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_bcs` | `ERR gget_bcs ( GID gid, CSPEC *cspec )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_col` | `W gset_col ( GID gid, UW p, COLOR *cv, UW cnt )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_GID` `EG_PAR` | `EG_ADR` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_col` | `W gget_col ( GID gid, UW p, COLOR OUT *cv, UW cnt )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcnv_col` | `W gcnv_col ( GID gid, COLOR cv, PIXVAL OUT *pixv )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_msk` | `ERR gset_msk ( GID gid, PIXVAL pixv )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_NOSPT` | `EG_NOSPT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_msk` | `ERR gget_msk ( GID gid, PIXVAL OUT *pixv )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_NOSPT` | `EG_NOSPT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_clp` | `ERR gget_clp ( GID gid, GRGN *clip, W csize, W *a_size )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_clp` | `ERR gset_clp ( GID gid, GRGN *clip )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_NOSPC` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_fra` | `ERR gget_fra ( GID gid, RECT *rp )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_fra` | `ERR gset_fra ( GID gid, RECT r )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_PAR` | `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_vis` | `ERR gget_vis ( GID gid, RECT *rp )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_vis` | `ERR gset_vis ( GID gid, RECT r )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_PAR` | `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_for` | `ERR gget_for ( GID gid, RLIST *rlp )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_for` | `ERR gset_for ( GID gid, RLIST *rlp )` | `dpx.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gsiz_pat` | `ERR gsiz_pat ( GID gid, UW kind, UW hsize, UW vsize, W *size )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPT` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcre_pat` | `ERR gcre_pat ( GID gid, PAT *def, UB *loc, UB **pat, W *size、W cvt )` | `dpx.mkn` | × | あり | `EG_ADR` `EG_FORM` `EG_GID` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | `EG_FORM` `EG_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_lmk` | `ERR gset_lmk ( GID gid, UW nbytes, UB *mask )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_lmk` | `W gget_lmk ( GID gid, UB *mask )` | `dpx.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_bmp` | `ERR gget_bmp ( GID gid, BMP *bmap )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_bnd` | `ERR gget_bnd ( GID gid, RECT *rp )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gmov_bnd` | `ERR gmov_bnd ( GID gid, W dh, W dv )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gmov_cor` | `ERR gmov_cor ( GID gid, W dh, W dv )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcnv_abs` | `ERR gcnv_abs ( GID gid, PNT *pp )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcnv_rel` | `ERR gcnv_rel ( GID gid, PNT *pp )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gloc_env` | `ERR gloc_env ( GID gid W lock )` | `dpx.mkn` | × | あり | `EG_GID` `EG_LOCK` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 2.4 図形描画関数（42 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `gdra_lin` | `ERR gdra_lin ( GID gid, PNT p1, PNT p2, LATTR attr, PAT *pat, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gtst_pnt` | `Bool gtst_pnt ( GID gid, PNT p, PIXVAL *val )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gdra_pnt` | `ERR gdra_pnt ( GID gid, PNT p, PIXVAL val, DCM mode )` | `dp.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_pnt` | `ERR gfil_pnt ( GID gid, PNT p, PAT *pat, DCM mode )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_rec` | `ERR gfra_rec ( GID gid, RECT r, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_rec` | `ERR gfil_rec ( GID gid, RECT r, PAT *pat, DEG angle, DCM mode )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_rrc` | `ERR gfra_rrc ( GID gid, RECT r, UW rh, UW rv, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_rrc` | `ERR gfil_rrc ( GID gid, RECT r, UW rh, UW rv, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_ovl` | `ERR gfra_ovl ( GID gid, RECT r, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_ovl` | `ERR gfil_ovl ( GID gid, RECT r, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gdra_arc` | `ERR gdra_arc ( GID gid, RECT r, PNT sp, PNT ep, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_sec` | `ERR gfra_sec ( GID gid, RECT r, PNT sp, PNT ep, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_sec` | `ERR gfil_sec ( GID gid, RECT r, PNT sp, PNT ep, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_cho` | `ERR gfra_cho ( GID gid, RECT r, PNT sp, PNT ep, LATTR attr, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_cho` | `ERR gfil_cho ( GID gid, RECT r, PNT sp, PNT ep, PAT *pat, DEG angle, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` `EG_LIMIT` | `EG_ADR` `EG_GID` `EG_PAR` `EG_LIMIT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gdra_pln` | `ERR gdra_pln ( GID gid, POLY *p, LATTR attr, PAT *pat, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfra_pol` | `ERR gfra_pol ( GID gid, POLY *p, LATTR attr, PAT *pat, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_pol` | `ERR gfil_pol ( GID gid, POLY *p, PAT *pat, DCM mode )` | `dpfig.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_gen` | `ERR gfil_gen ( GID gid, GRGN *rgn, PAT *pat, DCM mode )` | `dpgen.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_rgn` | `Bool gfil_rgn ( GID gid, PIXVAL val, PNT p, PAT *pat, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPC` `EG_PAR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gdra_spl` | `ERR gdra_spl ( GID gid, UW np, PNT *pt, LATTR attr, PAT *pat, DCM mode )` | `dpgen.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gfil_spl` | `ERR gfil_spl ( GID gid, UW np, PNT *pt, PAT *pat, DCM mode )` | `dpgen.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` `EG_FORM` | `EG_ADR` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_PAR` `EG_FORM` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcop_bmp` | `ERR gcop_bmp ( GID srcid, RECT *sr, GID dstid, RECT *dr, GRGN *mask, DCM mode )` | `dp.mkn` | ○ | あり | `EG_ADR` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | `EG_LIMIT` `EG_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gsav_bmp` | `ERR gsav_bmp ( GID gid, RECT *gr, BMP *bmap, RECT *br, GRGN *mask, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `grst_bmp` | `ERR grst_bmp ( GID gid, RECT *gr, BMP *bmap, RECT *br, GRGN *mask, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `grst_mbm` | `ERR grst_mbm ( GID gid, RECT *gr, BMP *bmap, RECT *br, UB *mask, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | `EG_ADR` `EG_ENV` `EG_FORM` `EG_GID` `EG_LIMIT` `EG_NOSPC` `EG_NOSPT` `EG_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `grot_bmp` | `ERR grot_bmp ( GID srcid, GID dstid, RECT *rp, PNT *dp, DEG angle, GRGN *mask, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_FORM` `EG_GID` `EG_NOSPC` `EG_NOSPT` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gscr_rec` | `W gscr_rec ( GID gid, RECT r, W dh, W dv RLIST *rlp, PAT *pat )` | `dpbmp.mkn` | × | あり | `EG_ADR` `EG_GID` `EG_NOSPC` `EG_PAR` | `EG_ADR` `EG_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gsiz_cbm` | `ERR gsiz_cbm ( GID gid, RECT *rp, W compac, W *size )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPT` `EG_PAR` | `EG_NOSPT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gcom_bmp` | `Bool gcom_bmp ( GID gid, RECT *rp, CBMP *cbmp, W *stat )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPT` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gunc_bmp` | `ERR gunc_bmp ( GID gid, RECT *dr, CBMP *cbmp, RECT *sr, DCM mode )` | `dpbmp.mkn` | ○ | あり | `EG_ADR` `EG_FORM` `EG_GID` `EG_NOSPT` `EG_PAR` | `EG_FORM` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_lin` | `Bool gpic_lin ( PNT pt, PNT p0, PNT p1, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_rec` | `Bool gpic_rec ( PNT pt, RECT r, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_rrc` | `Bool gpic_rrc ( PNT pt, RECT r, UW rh, UW rv, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_ovl` | `Bool gpic_ovl ( PNT pt, RECT r, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_arc` | `Bool gpic_arc ( PNT pt, RECT r, PNT sp, PNT ep, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_sec` | `Bool gpic_sec ( PNT pt, RECT r, PNT sp, PNT ep, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_cho` | `Bool gpic_cho ( PNT pt, RECT r, PNT sp, PNT ep, DEG angle, UW width )` | `dpfig.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_pln` | `Bool gpic_pln ( PNT pt, POLY *poly, UW width )` | `dpfig.mkn` | ○ | あり | `EG_ADR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_pol` | `Bool gpic_pol ( PNT pt, POLY *poly, UW width )` | `dpfig.mkn` | ○ | あり | `EG_ADR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_gen` | `Bool gpic_gen ( PNT pt, GRGN *rgn )` | `dpgen.mkn` | ○ | あり | `EG_ADR` | `EG_ADR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gpic_spl` | `Bool gpic_spl ( PNT p, UW np, PNT *pt, UW width )` | `dpgen.mkn` | ○ | あり | `EG_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 2.5 文字(列)描画関数（20 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `gset_chp` | `ERR gset_chp ( GID gid, W x, W y, Bool abs )` | `dpchr.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_chp` | `ERR gget_chp ( GID gid, W *x, W *y )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_chc` | `ERR gset_chc ( GID gid, COLOR fgc, COLOR bgc )` | `dpchr.mkn` | ○ | あり | `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_chc` | `ERR gget_chc ( GID gid, COLOR *fgc, COLOR *bgc )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_chd` | `ERR gset_chd ( GID gid, W dir, CGAP *gap )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_chd` | `W gget_chd ( GID gid, CGAP OUT *gap )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` | `EG_ADR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gset_fon` | `ERR gset_fon ( GID gid, FSSPEC *fnt )` | `font.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_NOSPC` `EG_PAR` | `EG_NOSPC` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_fon` | `ERR gget_fon ( GID gid, FSSPEC *fnt, FNTINFO *inf )` | `font.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gset_scr` | `ERR gset_scr ( GID gid, SCRIPT script)` | `dpchr.mkn` | ○ | あり | `EG_PAR` `EG_GID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_scr` | `ERR gget_scr ( GID gid, SCRIPT *script)` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_chw` | `WERR gget_chw ( GID gid, TC ch )` | `dpchr.mkn` | ○ | あり | `EG_GID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_chh` | `WERR gget_chh ( GID gid, TC ch )` | `dpchr.mkn` | ○ | あり | `EG_GID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_stw` | `WERR gget_stw ( GID gid, TC *str, W len, CGAP *gap, W *pos )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_sth` | `WERR gget_sth ( GID gid, TC *str, W len, CGAP *gap, W *pos )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gget_str` | `WERR gget_str ( GID gid, TC *str, W len, CGAP *gap, PNT *chp, RECT *cr, RECT *dr, W *alen)` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gdra_chr` | `WERR gdra_chr ( GID gid, TC ch, DCM mode )` | `dpchr.mkn` | ○ | あり | `EG_GID` `EG_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gdra_chp` | `WERR gdra_chp ( GID gid, W x, W y, TC ch, DCM mode )` | `dpchr.mkn` | ○ | あり | `EG_GID` `EG_PAR` | `EG_GID` `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gdra_str` | `WERR gdra_str ( GID gid, TC *str, W len, DCM mode )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gdra_stp` | `WERR gdra_stp ( GID gid, W x, W y, TC *str, W len, DCM mode )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` | `EG_ADR` `EG_GID` `EG_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `gcop_chr` | `ERR gcop_chr ( GID gid, SIZE asize, SIZE isize, UB *img, DCM mode )` | `dpchr.mkn` | ○ | あり | `EG_ADR` `EG_GID` `EG_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |

## 2.6 ポインタ制御関数（6 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `gini_ptr` | `ERR gini_ptr ( )` | `ptr.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gdsp_ptr` | `ERR gdsp_ptr ( W req )` | `ptr.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gset_ptr` | `ERR gset_ptr ( PTRSTL style, PTRIMG *img, COLOR fgcol, COLOR bgcol )` | `ptr.mkn` | ○ | あり | `EG_ADR` `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gmov_ptr` | `ERR gmov_ptr ( PNT pos )` | `ptr.mkn` | ○ | あり | `EG_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gmot_ptr` | `ERR gmot_ptr ( W sts )` | `ptr.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `gget_ptr` | `W gget_ptr ( PTRSTS *sts, PTRIMG *img )` | `ptr.mkn` | ○ | あり | `EG_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.1 ウィンドウマネージャ（51 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `wopn_wnd` | `WID wopn_wnd(UW attr, UW par, RECT *r, RECT *org, W pict, TC *tit, PAT *bgpat, WDDISP * atr)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_WID` `EX_WPRC` `EX_WND` | `EX_WPRC` | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: ウィンドウの枠・タイトルバー・影の形 (A) |
| `wopn_iwd` | `WID wopn_iwd(W gid)` | `wnd.mkn` | ○ | あり | `EX_NOSPC` `EG_GID` `EX_WPRC` | `EX_NOSPC` `EX_WPRC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wopn_pwd` | `WID wopn_pwd(RECT *r)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wcls_wnd` | `ERR wcls_wnd(W wid, W opt)` | `wnd.mkn` | ○ | あり | `EX_WID` `EX_ADR` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wchg_wnd` | `W wchg_wnd(W wid, RECT *r, W mode)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WID` | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 全面モードの見た目 (A) |
| `wmov_wnd` | `W wmov_wnd(W wid, RECT *newr)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wmov_drg` | `W wmov_drg(WEVENT *evt, RECT *newr)` | `wnd.mkn` | ○ | あり | `EX_WID` `EX_PAR` `EX_ADR` `EX_WND` | `EX_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wrsz_wnd` | `W wrsz_wnd(W wid, RECT *newr)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WID` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wrsz_drg` | `W wrsz_drg(WEVENT *evt, RECT *limit, RECT *newr)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wscr_wnd` | `W wscr_wnd(W wid, RECT *r, W dh, W dv, W mode)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wsta_dsp` | `W wsta_dsp(W wid, RECT *r, RLIST *rlst)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wend_dsp` | `W wend_dsp(W wid)` | `wnd.mkn` | ○ | あり | `EX_WID` `EX_WND` `EX_ADR` | `EX_WID` `EX_WND` `EX_ADR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wchk_dsp` | `W wchk_dsp(W wid)` | `wnd.mkn` | ○ | あり | `EX_WID` `EX_WND` | `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wsta_drg` | `GID wsta_drg(W wid, W lock)` | `wnd.mkn` | ○ | あり | `EX_DRAG` `EX_NOSPC` `EX_WID` `EX_WND` `EX_ADR` | `EX_WID` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wend_drg` | `ERR wend_drg(void)` | `wnd.mkn` | ○ | あり | `EX_DRAG` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_drg` | `W wget_drg(PNT *pos, WEVENT *evt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_DRAG` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_evt` | `W wget_evt(WEVENT *evt, W mode)` | `wnd.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wugt_evt` | `ERR wugt_evt(WEVENT *evt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wpas_evt` | `ERR wpas_evt(WEVENT *evt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wswi_wnd` | `ERR wswi_wnd(W wid, WEVENT *evt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wsnd_evt` | `W wsnd_evt(WEVENT *evt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wrsp_evt` | `ERR wrsp_evt(WEVENT *evt, W nak)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wwai_rsp` | `W wwai_rsp(WEVENT *evt, W cmd, UW tmout)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wreq_dsp` | `ERR wreq_dsp(W wid)` | `wnd.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wfnd_wnd` | `W wfnd_wnd(PNT *gpos, PNT *lpos, W *wid)` | `wnd.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_act` | `WID wget_act(W *pid)` | `wnd.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_tit` | `W wget_tit(W wid, W *pict, TC *title)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_tit` | `ERR wset_tit(W wid, W pict, TC *title, W mode)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_sts` | `W wget_sts(W wid, WDSTAT *stat, WDDISP *atr)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_gid` | `GID wget_gid(W wid)` | `wnd.mkn` | ○ | あり | `EX_WID` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_bgp` | `ERR wset_bgp(W wid, PAT *pat)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_WID` `EX_WND` | `EX_NOSPC` `EX_WID` `EX_WND` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wget_bgp` | `W wget_bgp(W wid, PAT *pat, W size)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wera_wnd` | `ERR wera_wnd(W wid, RECT *r)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` `EX_WND` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wchg_dsp` | `ERR wchg_dsp(WDDISP *atr, PAT *bgpat)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_bar` | `ERR wget_bar(W wid, W *rbar, W *bbar, W *lbar)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_dat` | `ERR wget_dat(W wid, W *dat)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_dat` | `ERR wset_dat(W wid, W dat)` | `wnd.mkn` | ○ | あり | `EX_WID` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_wrk` | `ERR wget_wrk(W wid, RECT *r)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_wrk` | `ERR wset_wrk(W wid, RECT *r)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_org` | `ERR wget_org(W wid, W *parent, RECT *org)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` | `EX_WID` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_org` | `ERR wset_org(W wid, W parent, RECT *org)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_WID` `EX_WND` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wlst_wnd` | `W wlst_wnd(W wid, W size, W *wids)` | `wnd.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wget_dmn` | `ERR wget_dmn(TC **dmenu)` | `wndx.mkn` | ○ | あり | `EX_ADR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 表示管理メニューの項目名 (A) |
| `wexe_dmn` | `W wexe_dmn(W item)` | `wndx.mkn` | ○ | あり | `EX_PAR` `EX_WPRC` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wdef_fep` | `ERR wdef_fep(W onoff)` | `wnd.mkn` | ○ | あり | `EX_LIMIT` `EX_WPRC` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wchk_dck` | `W wchk_dck(UW first)` | `wnd.mkn` | ○ | あり | `EX_WPRC` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wchg_dck` | `W wchg_dck(W time)` | `wnd.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wchg_ful` | `ERR wchg_ful(void)` | `wnd.mkn` | ○ | あり | `EX_LIMIT` | `EX_LIMIT` | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 全面モードの見た目 (枠・タイトルバー・影を描かない) (A) |
| `wcnv_rec` | `ERR wcnv_rec(UW attr, RECT *r, UW opt)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `wget_inf` | `ERR wget_inf(W item, VP buf, W size)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_NOSPT` `EX_NOSPC` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `wset_inf` | `ERR wset_inf(W item, VP buf, W size)` | `wnd.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_NOSPT` `EX_NOSPC` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.2 メニューマネージャ（15 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `mcre_men` | `MNID mcre_men(W nitem, MENUITEM *item, MENUDISP *attr)` | `menu.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mopn_men` | `MNID mopn_men(W dnum)` | `menu.mkn` | ○ | あり | `EX_DNUM` `EX_NOSPC` `EX_PAR` | `EX_NOSPC` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mdel_men` | `ERR mdel_men(W mid)` | `menu.mkn` | ○ | あり | `EX_MID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `msel_men` | `W msel_men(W mid, PNT pos)` | `menu.mkn` | ○ | あり | `EX_MID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mfnd_key` | `W mfnd_key(W mid, TC ch)` | `menu.mkn` | ○ | あり | `EX_MID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mget_itm` | `W mget_itm(W mid, W pnum, MENUITEM *item)` | `menu.mkn` | ○ | あり | `EX_ADR` `EX_MID` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mset_itm` | `ERR mset_itm(W mid, W pnum, MENUITEM *item)` | `menu.mkn` | ○ | あり | `EX_ADR` `EX_MID` `EX_PAR` `EX_DNUM` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mchg_atr` | `W mchg_atr(W mid, W selnum, UW mode)` | `menu.mkn` | ○ | あり | `EX_MID` `EX_PAR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mchg_dsp` | `W mchg_dsp(MENUDISP *attr, W posattr)` | `menu.mkn` | ○ | あり | `EX_ADR` `EX_DNUM` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mcre_gmn` | `MNID mcre_gmn(GMENU *gm)` | `menu.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mopn_gmn` | `MNID mopn_gmn(W dnum)` | `menu.mkn` | ○ | あり | `EX_DNUM` `EX_NOSPC` `EX_PAR` | `EX_DNUM` `EX_NOSPC` `EX_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `mdel_gmn` | `ERR mdel_gmn(W mid)` | `menu.mkn` | ○ | あり | `EX_MID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `msel_gmn` | `W msel_gmn(W mid, PNT pos)` | `menu.mkn` | ○ | あり | `EX_MID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mchg_gat` | `W mchg_gat(W mid, W num, UW mode)` | `menu.mkn` | ○ | あり | `EX_MID` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `mchg_dtm` | `W mchg_dtm(W time)` | `menu.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.3 パーツマネージャ（33 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `ccre_par` | `PAID ccre_par(W wid, PARTS *parts)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_WID` `EX_DNUM` | `EX_NOSPC` `EX_WID` `EX_DNUM` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_tbx` | `PAID ccre_tbx(W wid, UW ty, RECT *r, W txsize, TC *text, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_xbx` | `PAID ccre_xbx(W wid, UW ty, RECT *r, W txsize, TC *text, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_nbx` | `PAID ccre_nbx(W wid, UW ty, RECT *r, UW fmt, W *val, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_sbx` | `PAID ccre_sbx(W wid, UW ty, RECT *r, TC *fmt, W nfld, W *cv, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_asw` | `PAID ccre_asw(W wid, UW ty, RECT *r, W cv, TC *name, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_msw` | `PAID ccre_msw(W wid, UW ty, RECT *r, TC *name, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_pas` | `PAID ccre_pas(W wid, UW ty, RECT *r, W cv, W onp, W offp, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_pms` | `PAID ccre_pms(W wid, UW ty, RECT *r, W onp, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_sel` | `PAID ccre_sel(W wid, UW ty, RECT *r, W cv, TC *name, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_scr` | `PAID ccre_scr(W wid, UW ty, RECT *r, W cv, TC *name, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccre_vol` | `PAID ccre_vol(W wid, UW ty, RECT *r, W *val, W patnum, PARTDISP *atr)` | `parts.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `copn_par` | `PAID copn_par(W wid, W dnum, PNT *pos)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_DNUM` `EX_NOSPC` `EX_PAR` `EX_WID` | `EX_NOSPC` `EX_PAR` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `cdel_par` | `ERR cdel_par(W pid, W opt)` | `parts.mkn` | ○ | あり | `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cdel_pwd` | `ERR cdel_pwd(W wid, W opt)` | `parts.mkn` | ○ | あり | `EX_WID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cdsp_par` | `ERR cdsp_par(W pid, UW vis)` | `parts.mkn` | ○ | あり | `EX_PAR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cdsp_pwd` | `ERR cdsp_pwd(W wid, RECT *r, UW vis)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_WID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cchk_par` | `W cchk_par(W pid, PNT pos)` | `parts.mkn` | ○ | あり | `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cfnd_par` | `W cfnd_par(W wid, PNT pos, W *pid)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_WID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cact_par` | `W cact_par(W pid, WEVENT *ev)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `cget_val` | `W cget_val(W pid, W size, W *value)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cset_val` | `W cset_val(W pid, W size, W *value)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cget_dat` | `ERR cget_dat(W pid, W *par)` | `parts.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cset_dat` | `ERR cset_dat(W pid, W par)` | `parts.mkn` | ○ | あり | `EX_DNUM` `EX_PAR` `EX_PID` | `EX_DNUM` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ccut_txt` | `W ccut_txt(W pid, W size, TC *buff, W cut)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cins_txt` | `W cins_txt(W pid, PNT pos, TC *buff)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cget_pos` | `ERR cget_pos(W pid, RECT *r)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cset_pos` | `ERR cset_pos(W pid, RECT *r)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cget_sts` | `W cget_sts(W pid, W *wid)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cchg_par` | `ERR cchg_par(W pid, UW cmd)` | `parts.mkn` | ○ | あり | `EX_PAR` `EX_PID` | `EX_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cchg_pwd` | `ERR cchg_pwd(W wid, UW cmd)` | `parts.mkn` | ○ | あり | `EX_PAR` `EX_WID` | `EX_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `cidl_par` | `ERR cidl_par(W wid, PNT *pos)` | `parts.mkn` | ○ | なし | `EX_ADR` `EX_WID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `cexe_par` | `W cexe_par(W pid, WEVENT *ev)` | `parts.mkn` | ○ | あり | `EX_ADR` `EX_PID` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |

## 3.4 パネルマネージャ（12 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `pcre_pnl` | `PNID pcre_pnl(PANEL *pnl, PNT *p)` | `panel.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_SAVE` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)）。PARTS_ITEM はパネルの描画環境に属するパーツを作る (所属 -gid) |
| `popn_pnl` | `PNID popn_pnl(W dnum, PNT *p)` | `panel.mkn` | ○ | あり | `EX_ADR` `EX_DNUM` `EX_NOSPC` `EX_PAR` `EX_SAVE` | `EX_NOSPC` `EX_SAVE` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `pdel_pnl` | `ERR pdel_pnl(W pnid)` | `panel.mkn` | ○ | あり | `EX_PNID` |  | **適合確認済**（[台帳](btron3-ledger.md)）。パネルに属するパーツも削除 |
| `pact_pnl` | `W pact_pnl(W pnid, EVENT *ev, W *itemno)` | `panel.mkn` | ○ | あり | `EX_ADR` `EX_PNID` |  | **適合確認済**（[台帳](btron3-ledger.md)）。ボックス (TB・XB・NB の PARTS_ITEM) へキーを、他のパーツへ押下・離しを渡す |
| `pget_itm` | `W pget_itm(W pnid, W itemno, PNL_ITEM *item)` | `panel.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_PNID` |  | **適合確認済**（[台帳](btron3-ledger.md)）。PARTS_ITEM はパーツ ID を返す |
| `pset_itm` | `W pset_itm(W pnid, W itemno, PNL_ITEM *item)` | `panel.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `psel_box` | `W psel_box(W pnid, W itemno)` | `panel.mkn` | ○ | あり | `EX_PAR` `EX_PNID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `pget_gid` | `GID pget_gid(W pnid)` | `panel.mkn` | ○ | あり | `EX_PNID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `pact_err` | `W pact_err(W kind, TC *arg1, TC *arg2, TC *arg3)` | `panel.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_SAVE` | `EX_SAVE` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `pdsp_msg` | `W pdsp_msg(TC *msg)` | `panel.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `pdsp_tim` | `ERR pdsp_tim(UW stat)` | `panel.mkn` | ○ | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `pact_msg` | `ERR pact_msg(WEVENT* ev)` | `panel.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.5 トレーマネージャ（10 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `topn_tra` | `ERR topn_tra(void)` | `tray.mkn` | ○ | あり | `EX_NOSPC` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tcls_tra` | `ERR tcls_tra(void)` | `tray.mkn` | ○ | あり | `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tpsh_dat` | `W tpsh_dat(TRAYREC *data, W nrec, TC *name)` | `tray.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_TRAY` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tpop_dat` | `W tpop_dat(TRAYREC *data, W size, W *a_size, W rec, TC *name)` | `tray.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tdel_dat` | `W tdel_dat(void)` | `tray.mkn` | ○ | あり | `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tsel_dat` | `W tsel_dat(W pos)` | `tray.mkn` | ○ | あり | `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tmov_dat` | `W tmov_dat(W pos)` | `tray.mkn` | ○ | あり | `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tget_sts` | `W tget_sts(UW *size, UW *rsize)` | `tray.mkn` | ○ | あり | `EX_ADR` `EX_TRAY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tset_dat` | `W tset_dat(TRAYREC *data, W nrec)` | `tray.mkn` | ○ | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `tget_dat` | `W tget_dat(TRAYREC *data, W size, W *a_size, W rec)` | `tray.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.6 データマネージャ（7 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `dopn_dat` | `W dopn_dat(LINK *lnk)` | `data.mkn` | ○ | あり | `EX_ADR` `EX_DATA` `EX_DFMT` `EX_SDATA` | `EX_DFMT` `EX_SDATA` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dcls_dat` | `ERR dcls_dat(W fid)` | `data.mkn` | ○ | あり | `EX_FD` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dget_dtp` | `ERR dget_dtp(W type, W dnum, void **datap)` | `data.mkn` | ○ | あり | `EX_ADR` `EX_DFMT` `EX_DNUM` `EX_PAR` | `EX_DFMT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dget_siz` | `W dget_siz(B *addr)` | `data.mkn` | ○ | あり | `EX_AKEY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `dget_num` | `W dget_num(B *addr, W *type)` | `data.mkn` | ○ | あり | `EX_ADR` `EX_AKEY` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ddef_dat` | `ERR ddef_dat(W type, W dnum, void *ptr, W size)` | `data.mkn` | ○ | あり | `EX_ADR` `EX_DFMT` `EX_DNUM` `EX_PAR` | `EX_ADR` `EX_DFMT` `EX_DNUM` `EX_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ddef_ldt` | `ERR ddef_ldt(W type, W dnum, void *ptr, W size)` | `data.mkn` | ○ | あり | `EX_ADR` `EX_DFMT` `EX_PAR` | `EX_ADR` `EX_DFMT` `EX_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.7 テキスト入力プリミティブ（8 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `ichg_mod` | `WERR ichg_mod(W mode)` | `tip.mkn` | ○ | あり | `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ichg_lrn` | `WERR ichg_lrn(UW kind, W stat)` | `tip.mkn` | ○ | あり | `EX_NOSPT` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `iopn_tip` | `WERR iopn_tip(TIPREC *tip, W mode)` | `tip.mkn` | ○ | あり | `EX_ADR` `EX_LIMIT` `EX_NOSPC` `EX_NOSPT` `EX_PAR` | `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `icls_tip` | `ERR icls_tip(W tipid)` | `tip.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `iput_key` | `WERR iput_key(W tipid, EVENT *evt)` | `tip.mkn` | ○ | あり | `EX_CKEY` `EX_KEY` `EX_LIMIT` `EX_PAR` `EV_KEYDWN` `EV_AUTKEY` `EX_TID` | `EX_LIMIT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `iput_str` | `ERR iput_str(W tipid, TC *str)` | `tip.mkn` | ○ | あり | `EX_KEY` `EX_LIMIT` `EX_NOSPT` `EX_TID` | `EX_KEY` `EX_LIMIT` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ichg_blk` | `WERR ichg_blk(W intvl)` | `tip.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `idsp_car` | `ERR idsp_car(CARET *car, W mode)` | `tip.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.8 実身／仮身マネージャ（60 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `oreg_vob` | `VID oreg_vob(VLINK *vlnk, VP vseg, W wid, UW disp)` | `omgr.mkn` | — | なし | `EX_ADR` `EX_LIMIT` `EX_NOSPC` `EX_PAR` `EX_WID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `b_odup_vob` | `VID b_odup_vob(W org)` | `omgr.mkn` | — | なし | `EX_LIMIT` `EX_NOSPC` `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `odel_vob` | `W odel_vob(W vid, W clr)` | `omgr.mkn` | — | なし | `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ocls_wnd` | `ERR ocls_wnd(W wid)` | `omgri.mkn` | — | あり | — | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `odsp_vob` | `W odsp_vob(W vid, RECT *r, UW disp)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_WID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 枠・タイトル部・表示エリアの描き方、状態の見た目 (処理中・虚身の地の色)、共有描画環境の大きさ (A)。V_DISPALL は M_DISPREQ で既定アプリに描かせる |
| `odsp_vor` | `W odsp_vor(W vid, RECT *r, UW disp, PNT scal)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_WID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 枠・タイトル部・表示エリアの描き方 (A) |
| `odra_vob` | `ERR odra_vob(VLINK *vlnk, VP vseg, W wid, UW disp)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_WID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。実装依存: 枠・タイトル部・表示エリアの描き方 (A) |
| `odra_vor` | `ERR odra_vor(VLINK *vlnk, VP vseg, W wid, UW disp, PNT scal)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_WID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 枠・タイトル部・表示エリアの描き方 (A) |
| `ofnd_vob` | `W ofnd_vob(W wid, PNT pos, W *vid)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_VID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `omov_vob` | `ERR omov_vob(W vid, W wid, RECT *newr, UW disp)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_WID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `orsz_vob` | `ERR orsz_vob(W vid, RECT *newr, UW mode)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `ochg_chs` | `W ochg_chs(W vid, W chsz, RECT *newr, UW mode)` | `omgrx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ochg_col` | `ERR ochg_col(W vid, COLOR frcol, COLOR chcol, COLOR tbcol, COLOR bgcol, UW disp)` | `omgrx.mkn` | — | あり | `EX_PAR` `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ochg_nam` | `W ochg_nam(W vid, TC *name)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。name = NULL は名前変更パネル (omgrp.mkn の名入板)。取り消しは 0。デバイス仮身は chg_fls で FS の名前を変える。実装依存: パネルの形 (A) |
| `ochg_rel` | `W ochg_rel(W vid, W index)` | `omgr.mkn` | — | あり | `EX_PAR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。index < 0 は続柄変更パネル (選択パネルと名前入力パネル。続柄名の変更・登録)。取り消しは 0。実装依存: パネルの形 (A) |
| `onew_obj` | `VID onew_obj(W vid, VLINK *vlnk)` | `omgrd.mkn` | — | あり | `EX_ADR` `EX_LIMIT` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。新版作成パネル (名入板) と新版作成中パネル。空は元の名前、Cancel は 0。実装依存: パネルの形 (A) |
| `ocre_obj` | `W ocre_obj(W vid, TC *name, W *nvid, LINK *lnk, W copy)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。名前が空・NULL は保存先指定パネル (名入板)。取り消しは EX_PAR。実装依存: パネルの形 (A) |
| `odsp_inf` | `ERR odsp_inf(W vid)` | `omgri.mkn` | — | あり | `EX_NOEXS` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `odsk_inf` | `ERR odsk_inf(W vid, W used, W gabage)` | `omgri.mkn` | — | あり | `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。ディスク状態パネル (確入板。使用量の表示は未対応)。実装依存: パネルの形 (A) |
| `oget_vob` | `W oget_vob(W vid, VLINK *vlnk, VP vseg, UW size, UW *rsize)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_NOEXS` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ochg_sts` | `W ochg_sts(W vid, UW mode)` | `omgr.mkn` | — | あり | `EX_PAR` `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `osta_prc` | `ERR osta_prc(W vid, W wid)` | `omgr.mkn` | — | あり | `EX_PAR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oend_prc` | `GID oend_prc(W vid, VP dat, W update)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `oend_req` | `ERR oend_req(W vid, W stat)` | `omgr.mkn` | — | あり | `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oreq_prc` | `W oreq_prc(W wid, W req, B *resp)` | `wndx.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_WID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `orsp_prc` | `ERR orsp_prc(EVENT *evt, B *resp, UW size, W status)` | `wndx.mkn` | — | あり | `EX_ADR` `EX_PAR` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `oput_dat` | `ERR oput_dat(W vid)` | `omgrd.mkn` | — | あり | `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oupd_fil` | `ERR oupd_fil(W vid, LINK *lnk, W update)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oset_tmf` | `ERR oset_tmf(LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oget_men` | `ERR oget_men(W vid, TC **emenu, TC **tmenu, TC **vmenu, TC **fmenu)` | `omgrm.mkn` | — | あり | `EX_ADR` `EX_NOSPC` `EX_VID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 仮身操作・実身操作・ディスク操作・付箋操作メニューの項目名と並び (A) |
| `oget_vmn` | `ERR oget_vmn(W vid, TC **emenu, TC **tmenu, TC **vmenu, TC **omenu, TC **dmenu, TC **fmenu)` | `omgrm.mkn` | — | あり | `EX_ADR` `EX_NOSPC` `EX_VID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 仮身操作メニューの項目名と並び (A) |
| `oexe_vmn` | `W oexe_vmn(W vid, W item, VP buf)` | `omgrm.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。Name・Relation は名前変更・続柄変更パネルを出す (VM_NONE)。項目番号は oget_men・oget_vmn の並び (実装依存、A) |
| `ochg_env` | `W ochg_env(LINK *lnk, W wid)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_LIMIT` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oget_env` | `WID oget_env(LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_NOEXS` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oreg_apg` | `ERR oreg_apg(LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_EXS` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `odel_apg` | `ERR odel_apg(LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_NOEXS` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oset_sea` | `W oset_sea(W cnt, LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_LIMIT` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oget_sea` | `W oget_sea(W cnt, LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ofnd_apg` | `W ofnd_apg(VLINK *vlnk, LINK *lnk, TC *dtype, W cnt)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oexe_apg` | `W oexe_apg(W vid, W item)` | `omgr.mkn` | — | あり | `EX_NOEXS` `EX_PAR` `EX_VID` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `odet_fls` | `ERR odet_fls(TC *dev, W eject)` | `omgr.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ofdt_fls` | `ERR ofdt_fls(TC *dev, W eject)` | `omgr.mkn` | — | あり | `EX_ADR` `ER_BUSY` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oatt_fls` | `ERR oatt_fls(TC *dev, TC *name, LINK *lnk, W ronly)` | `omgr.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ofat_fls` | `ERR ofat_fls(TC *dev, TC *name, LINK *lnk, W ronly)` | `omgr.mkn` | — | あり | `EX_ADR` `ER_BUSY` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `odet_vob` | `W odet_vob(W vid, TC *dev)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oatt_vob` | `W oatt_vob(W vid, W ronly)` | `omgr.mkn` | — | あり | `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。接続前にデバイス接続パネル (確入板)。Cancel は 0。実装依存: パネルの形 (A) |
| `oprc_dev` | `ERR oprc_dev(EVENT *evt, TC *dev, W ronly)` | `omgrd.mkn` | — | あり | `EX_ADR` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。挿入イベントの devno は get_dev の番号。接続名はシステムディスク (rom) なら SYS。デバイス仮身が画面に無ければ実行環境ウィンドウ (入力受付状態の主ウィンドウとみなす、実装依存 A) に登録して要求タイプ 16 |
| `ofmt_vob` | `W ofmt_vob(W vid)` | `omgrd.mkn` | — | あり | `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。デバイス仮身 (ルートを指す仮身) の FS を切断・整形 (漢令 135、核の拡張)・再接続。フォーマットパネルの Cancel は 1 |
| `ocnv_vob` | `W ocnv_vob(W org, W vid, LINK *lnk)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oopn_obj` | `W oopn_obj(W vid, LINK *lnk, UW omode, TC *pwd)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `odel_obj` | `W odel_obj(LINK *lnk, W mode)` | `omgr.mkn` | — | なし | `EX_ADR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。mode ≠ 0 でエラーならエラーパネル (確入板)。試験は日本語名の 実身削除 で行う。実装依存: パネルの形 (A) |
| `oget_fsn` | `ERR oget_fsn(W vid, W fd, VP dat, UW size)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `oput_fsn` | `ERR oput_fsn(W vid, W fd, VP dat)` | `omgr.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)） |
| `ocre_chd` | `W ocre_chd(W vid, TC *name, W *nvid)` | `omgrd.mkn` | — | あり | `EX_ADR` `EX_VID` `EX_VOBJ` `EX_PAR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。名前が空・NULL は保存先指定パネル (名入板)。実装依存: パネルの形 (A) |
| `otad_vob` | `W otad_vob(W vid, RECT *r, UW disp, LINK *lnk)` | `omgrd.mkn` | — | あり | `EX_ADR` `EX_PAR` `EX_VID` `EX_WID` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。V_DISPALL の開いた仮身は M_TADREQ で既定アプリに表示エリアの TAD を作らせて仮身セグメントの後ろに入れる (先頭 4 個まで)。失敗したら M_DISPREQ の画像を画像セグメント (1 ビットの白黒、実装依存 A) にする |
| `aset_sel` | `W aset_sel(W period)` | `omgrs.mkn` | — | あり | — | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: チラツキの間隔の分解能 (呼ぶたびに入れ替え) (A) |
| `adsp_sel` | `ERR adsp_sel(GID gid, SEL_RGN *selp, W mode)` | `omgrs.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 選択枠の線 (XOR、幅 W) (A) |
| `adsp_slt` | `ERR adsp_slt(GID gid, SEL_LIST *selp, W mode, W dh, W dv)` | `omgrs.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。実装依存: 選択枠の線 (XOR、幅 W) (A) |
| `apnl_men` | `W apnl_men(W pnid, W pid, EVENT *epv)` | `wndx.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **差を認めて確認済**（[台帳](btron3-ledger.md)）。PD の押下でメニュー (Tray: Copy・Paste・Move・Take・Delete) を出して msel_men で選ぶ。命令シフト + C・Z・V・X はキーメニュー。実装依存: メニューの項目名と並び (A) |
| `achg_bgc` | `W achg_bgc(W *mask, COLOR *color, COLOR bgc)` | `omgrs.mkn` | — | あり | `EX_ADR` | —（日本語名の関数。要確認） | **適合確認済**（[台帳](btron3-ledger.md)）。ウィンドウ背景色変更パネル (選択パネル) で 8 色から選ぶ。実装依存: パネルの形と色の選択肢 (A) |

## 3.9 フォントマネージャ（14 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `fdef_fnt` | `WERR fdef_fnt(FLOC loc, W spec)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FONT` `EX_FTFMT` `EX_FTID` `EX_LIMIT` `EX_NOSPC` `EX_PAR` | `EX_FTID` `EX_NOSPC` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fdel_fnt` | `ERR fdel_fnt(FID fid)` | `font.mkn` | ○ | あり | `EX_FTID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fdel_loc` | `WERR fdel_loc(FLOC loc, W spec)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_def` | `WERR fget_def(FID fid, FDEF *def)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTID` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_not` | `WERR fget_not(FID fid, B *buff, UW len)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTID` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `flst_fon` | `WERR flst_fon(FID fid, W mode, FLIST *buff, UW len)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTID` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fopn_fon` | `WERR fopn_fon()` | `font.mkn` | ○ | あり | `EX_NOMEM` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fcls_fon` | `ERR fcls_fon(W fdesc)` | `font.mkn` | ○ | あり | `EX_FTD` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fset_fon` | `ERR fset_fon(W fdesc, FSSPEC *spec)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTD` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_fon` | `ERR fget_fon(W fdesc, FSSPEC *spec)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTD` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fset_ang` | `ERR fset_ang(W fdesc, W ang);` | `font.mkn` | ○ | あり | `EX_FTD` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_ang` | `WERR fget_ang(W fdesc);` | `font.mkn` | ○ | あり | `EX_FTD` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_fam` | `WERR fget_fam(W fdesc, W script, FNTINFO *inf);` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTID` `EX_FTD` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `fget_img` | `WERR fget_img(W fdesc, FDATA *cimg, W size, W script, TC ch, UW mode)` | `font.mkn` | ○ | あり | `EX_ADR` `EX_FTD` `EX_PAR` `EX_NOSPC` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.10 TCP/IP マネージャ（28 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `so_start` | `ERR so_start (W arg)` | `tcpip.mkn` | ○ | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_finish` | `ERR so_finish (W arg)` | `tcpip.mkn` | ○ | あり | `ER_BUSY` `EX_NOSPT` | `ER_BUSY` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_accept` | `WERR so_accept (W s, SOCKADDR *nam, W *namlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_NOBUFS` | `EX_NOBUFS` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_bind` | `ERR so_bind (W s, SOCKADDR *nam, W namlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` `EX_ADDRNOTAVAIL` `EX_ADDRINUSE` | `EX_FAULT` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_close` | `ERR so_close (W s)` | `tcpip.mkn` | ○ | あり | `EX_PAR` `EX_BADF` | `EX_PAR` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_connect` | `ERR so_connect (W s, SOCKADDR *nam, W namlen)` | `tcpip.mkn` | ○ | あり | `EX_PAR` `EX_ADR` `EX_BADF` `EX_FAULT` `EX_HOSTUNREACH` `EX_INPROGRESS` `EX_TIMEDOUT` `EX_CONNABORTED` | `EX_PAR` `EX_FAULT` `EX_INPROGRESS` `EX_TIMEDOUT` `EX_CONNABORTED` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_fcntl` | `WERR so_fcntl (W s, W cmd, W arg)` | `tcpip.mkn` | ○ | あり | `EX_PAR` `EX_BADF` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_gethostbyname` | `ERR so_gethostbyname (B *nam, HOSTENT *hp, B *buf)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_HOSTUNREACH` `EX_TIMEDOUT` | `EX_TIMEDOUT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_gethostbyaddr` | `ERR so_gethostbyaddr (B *addr, W type, W len, HOSTENT *hp, B *buf)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_HOSTUNREACH` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_getpeername` | `ERR so_getpeername (W s, SOCKADDR *nam, W *namlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_getsockname` | `ERR so_getsockname (W s, SOCKADDR *nam, W *namlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_getsockopt` | `ERR so_getsockopt (W s, W level, W optnam, B *optval, W *optlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_FAULT` `EX_NOPROTOOPT` | `EX_PAR` `EX_FAULT` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_ioctl` | `WERR so_ioctl (W s, W request, W arg)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_listen` | `ERR so_listen (W s, W backlog)` | `tcpip.mkn` | ○ | あり | `EX_PAR` `EX_BADF` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_read` | `WERR so_read (W s, B *buf, W len)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_recv` | `WERR so_recv (W s, B *buf, W len, W flags)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_recvfrom` | `WERR so_recvfrom (W s, B *buf, W len, W flags, SOCKADDR *from, W *flen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_recvmsg` | `WERR so_recvmsg (W s, MSGHDR *msg, W flags)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | `EX_PAR` `EX_BADF` `EX_WOULDBLOCK` `EX_TIMEDOUT` `EX_CONNABORTED` `EX_OPNOTSUP` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_select` | `WERR so_select (W nfds, fd_set *rfds, fd_set *wfds, fd_set *efds, TIMEVAL *tmout)` | `tcpip.mkn` | ○ | あり | `EX_ADR` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_write` | `WERR so_write (W s, B *buf, W len)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_send` | `WERR so_send (W s, B *buf, W len, W flags)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_sendto` | `WERR so_sendto (W s, B *buf, W len, W flags, SOCKADDR *to, W tolen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` `EX_HOSTUNREACH` `EX_DESTADDRREQ` | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` `EX_HOSTUNREACH` `EX_DESTADDRREQ` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_sendmsg` | `WERR so_sendmsg (W s, MSGHDR *msg, W flags)` | `tcpip.mkn` | ○ | あり | `EX_ADR` `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` `EX_HOSTUNREACH` | `EX_PAR` `EX_BADF` `EX_SHUTDOWN` `EX_CONNABORTED` `EX_MSGSIZE` `EX_NOBUFS` `EX_WOULDBLOCK` `EX_TIMEOUT` `EX_HOSTUNREACH` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_shutdown` | `ERR so_shutdown (W s, W how)` | `tcpip.mkn` | ○ | あり | `EX_NOBUFS` `EX_PAR` `EX_BADF` | `EX_NOBUFS` | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_socket` | `WERR so_socket (W domain, W type, W protocol)` | `tcpip.mkn` | ○ | あり | `EX_NOBUFS` `EX_PROTONOSUPPORT` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_sethostname` | `ERR so_sethostname (B *name, W nlen)` | `tcpip.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `so_setsockopt` | — | `tcpip.mkn` | — | あり | — |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `so_gethostname` | — | `tcpip.mkn` | — | あり | — |  | **適合確認済**（[台帳](btron3-ledger.md)） |

## 3.11 印刷マネージャ（9 関数）

| 関数 | 原型 | 実装 | 引数 | 試験 | 原文のエラー | 本体に現れないエラー | 注記 |
|---|---|---|---|---|---|---|---|
| `rset_par` | `WERR rset_par(TC *prname, PR_PAR *prpar, LINK *fout)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `rprn_fil` | `WERR rprn_fil(TC *prname, LINK *lnk, PR_PAR *prpar, UW mode)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` |  | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `rout_fil` | `ERR rout_fil(TC *prname, LINK *lnk, PR_PAR *prpar, LINK *fout)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` | `EX_NOEXS` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `rpvw_fil` | `ERR rpvw_fil(TC *prname, LINK *lnk, PR_PAR *prpar)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` | `EX_ADR` `EX_NOEXS` | **差を認めて確認済**（[台帳](btron3-ledger.md)） |
| `rcan_ent` | `WERR rcan_ent(TC *prname, W prid)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rget_ent` | `WERR rget_ent(TC *prname, W prid, PR_STAT *stat, W cnt)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rlst_prn` | `WERR rlst_prn(PR_INFO *info, W cnt)` | `prn.mkn` | ○ | あり | `EX_ADR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rget_cnf` | `WERR rget_cnf(TC *prname, PR_CONF *cnf)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_NOEXS` |  | **適合確認済**（[台帳](btron3-ledger.md)） |
| `rset_cnf` | `ERR rset_cnf(TC *prname, PR_CONF *cnf)` | `prn.mkn` | ○ | あり | `EX_ADR` `EX_LIMIT` `EX_EXS` `EX_NOEXS` `EX_PAR` |  | **適合確認済**（[台帳](btron3-ledger.md)） |

