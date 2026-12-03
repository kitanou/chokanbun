# BTRON3 OS 仕様編 3.11 印刷マネージャ

> 親Issue: [#42](https://github.com/kitanou/chokanbun/issues/42) / 基準: os_spec/shell/printmgr.html
> 実装: `user/btron/prn.mkn`。試験: `描試` の `描試二十七`（7 項目）。

## 関数（9/9）

| 関数 | 実装 | 誤り |
|---|---|---|
| `rset_cnf(prname, cnf)` | `cnf`=NULL で登録削除、=1 で先頭へ移動、他は構成の変更。`prname`=NULL なら最後に追加（表は登録の順に詰めて持つ）。最大 8 | `EX_ADR` `EX_NOEXS` `EX_EXS`（印刷登録あり）`EX_PAR`（名前が空・重複）`EX_LIMIT` |
| `rget_cnf(prname, cnf)` | 構成（PR_CONF 384 B）を写す。関数値は最大登録数（8）。`prname`=NULL は取り出さずに最大登録数だけ（原文のとおり） | `EX_ADR` `EX_NOEXS` |
| `rlst_prn(info, cnt)` | PR_INFO（96 B）を `cnt` 件まで書き、登録数を返す | `EX_ADR` `EX_PAR` |
| `rprn_fil(prname, lnk, prpar, mode)` | 印刷登録（最大 28）を `PR_WAIT` で積み、prid（1 から）を返す | `EX_ADR` `EX_NOEXS` `EX_PAR`（mode）`EX_LIMIT` |
| `rcan_ent(prname, prid)` | prid=0 は全件（`prname`=NULL は全プリンタ）、他は 1 件を取り消して件数を返す。`PR_DEL` は参照数 0 のファイルを削除、`PR_MSG` は登録したプロセスへ `PR_MESG`（`MS_PRINT`、code = `PR_CANCEL`） | `EX_ADR` `EX_NOEXS` `EX_PAR` |
| `rget_ent(prname, prid, stat, cnt)` | PR_STAT（72 B）を `cnt` 件まで書き、件数を返す（全て NULL/0 なら総数） | `EX_ADR` `EX_NOEXS` `EX_PAR` |
| `rset_par(prname, prpar, fout)` | 利用者の操作を待たず `PR_SET`。名前が空・未登録なら先頭のプリンタ名に置き換える | `EX_ADR` `EX_NOEXS` |
| `rout_fil` / `rpvw_fil` | 引数とプリンタの検査の後 `EX_NOSPT`（TAD の割付けと画面が無い） | `EX_ADR` `EX_NOEXS` `EX_NOSPT` |

## 選んだ設計・未対応

- 印刷する装置も、基本印刷レイアウタ・プリンタイメージドライバ（原文が処理を実装に任せる）も無いので、登録は `PR_WAIT` のまま残り、印刷の終了通知は起きない。`rset_par` の利用者との対話、`rout_fil`・`rpvw_fil` の割付けと出力・画面表示も無い。これらの関数は台帳で未確認。`time` は 0。
- 構造体の大きさ: `L_DEVNM` は原文 1.6 の 8、`L_FNM` は 20。PR_CONF 384 B、PR_INFO 96 B、PR_STAT 72 B、PR_PAR 64 B。表は共有画面の塊の後ろ 0x63FFE400〜（レイアウトは `prn.mkn` 冒頭）で、各関数の初めにその行程に塊を張る（漢令 234）。
- 登録プロセス ID は `prc_sts(0)` が返す pid。取り消しの通知は `snd_msg`（NOWAIT）で、相手がいなければ送らない。
- `rcan_ent` の `PR_DEL` によるファイルの削除: 登録表は共有の塊にあり、その中の LINK の番地をそのままカーネルの `fil_sts`・`del_fil` に渡していたため、カーネルが番地を受けずファイルが消えていなかった。LINK を行程の窓の中（`PRN鎖`）に写してから渡すように直し、参照数 0 のファイルが消えること・`PR_DEL` の無い登録では残ることを試験した（確認済み、3.11 は 5 関数）。
