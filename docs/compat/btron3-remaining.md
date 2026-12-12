# BTRON3 適合確認の残り（#42 の仕分け）

2026-12-10 時点の main（#276 まで）の台帳で、確認済でない **143 関数**を、確認済にするには何が要るかで 4 つに分ける。
個々の理由は [台帳](btron3-ledger.md) にある。開いている PR（#277 `loc_rec`、#278 `wsnd_evt`、#279 `copn_par` の直し）の分は、それぞれの行に書いた。

- **(a) 理由が古いか、試験が足りないだけ**: 実装はそのままで、試験を足すか台帳を見直せば確認済にできる見込み。
- **(b) 実装の作業が要る**: 原文に定めがあり、実装が足りない。量は関数ごとに違う。
- **(c) 方針を決めてもらう必要がある**: 設計の作り直しや大きな機能（網・印刷・フォントなど）が要るか、原文と違う扱いを「差として記して認める」かを決める。
- **(d) 原文が曖昧か、図が読めていない**: 原文の中で食い違う、定めが無い、図が画像のまま。決めた解釈を【判断】として認めるかは (c) と同じ問い。

## 決定（2026-12-10）

利用者は、(c) と (d) を「原文との差として台帳に記して認めてよい」と決めた。台帳では、その基準を △ にし、根拠の欄の【差を認めた】に差を書いて、「差を認めて確認済」とする（「適合確認済」とは分けて数える）。

ただし、△ にしたのは、× の理由が (c) か (d) だけの関数に限った。(b) の不足も持つ関数は × のまま (b) に移した:

- 3.10 `so_finish`（`ER_BUSY`）・`so_accept`（`O_NDELAY`）・`so_select`（待ち・時間切れ・efds）・`so_fcntl`（`O_NDELAY`）・`so_ioctl`（`SIOCATMARK`。帯域外データを足し、原文があいまいなので (d) で差を認めた）・`so_getsockopt`・`so_setsockopt`（オプション）。ループバックでも実装できる。
- 3.8 `oend_prc`（update と付箋の固有データの更新、原文に無い `EX_VOBJ`）。
- 3.1 `wmov_wnd`（全面モードから戻したときの大きさ）。
- 3.2 `mcre_men`・`mchg_dsp`（`MENUDISP` の属性を描画に使わない）。`mchg_dsp` は背景・インジケータのパターンと文字色を足し、枠の属性（図 68）を (d) で差として認めた。`mcre_men` はメニューごとの表示属性・dnum（`TEXT_DATA`）・画面に合わせた切り詰め（19 項目）を足した。

## まとめ（決定のあと）

| 分類 | 関数の数 | 状態 |
|---|---|---|
| 差を認めた（(c) だけ 66・(d) だけ 25・両方 13。台帳の根拠から数えた） | 104 | 差を認めて確認済（△）。ドラッグ中に選択そのものを描き直し移動・複写の影を描かないこと、パネルのボックス・SB・VL・SS が押している間の位置を追わないこと（`cact_par`・`ccre_scr`・`ccre_vol`）を (c) に足した。`ccre_par`・`ccre_scr`・`cexe_par`（名・項目の列を写す、仮名漢字変換が無いのを (c)）と `ccre_sel`・`ccre_vol`・`cact_par`（P_HALIGN の読み、patnum の説明の食い違い、[入力終]・[変換] のキーのコードが無いのを (d)）は、WS・SS・VL の原文の表示と操作、ボックスのドラッグでの選択・移動と複写・P_MENU・P_EVENT、SB の操作ボックスの連続の変化を入れて (b) から移した。`ccre_sbx`・`ccre_asw`・`ccre_msw`・`ccre_pas`・`ccre_pms` は原文の表示（丸めた枠・インジケータ・図形・反転・灰色化・表示属性・名と項目の属性コード）・SB の fmt と操作・MS と PM の P_PRESS と P_DCLICK を入れて (b) から（インジケータを線で描く・図形の画素の形・名と fmt を写す・操作ボックスを矩形の中に描くのを (c)）。`ccre_tbx`・`ccre_xbx`・`ccre_nbx` は表示属性 PARTDISP・禁止状態の下線・XB の斜線とカレット・横送り・先頭の MC_STR・MC_ATTR・NB の fmt を足して (b) から（フォントが 1 つ、NB の実数は言語に浮動小数点が無いのを (c)）、`so_getsockopt`・`so_setsockopt` はオプションを足して、`so_finish` は照らし直して、`so_select` は待ちと efds を足して、`so_accept`・`so_fcntl` は照らし直して、`mchg_dsp`・`mcre_men` は MENUDISP のパターンと文字色（`mcre_men` はさらに dnum と切り詰め）を足して (b) から、`orsz_vob` は V_ADJUST 系・付箋・処理中の生成元を、`ofnd_vob` は名前を描いた所に合わせた位置コードを、`odra_vor` は odra_vob の直しを受けて、`oreq_prc`・`orsp_prc` は二つの行程の往復の試験を足して (a) から、`oend_prc` は処理中でない仮身・虚身・付箋の update を直して、`otad_vob` は r との交わりと仮身の状態の色を入れて (b) から、`oexe_vmn` は対応する関数の操作を足して (b) から (c) へ、`msel_men` はロック・1 レベル・キーマクロ・プレスを足して、`pcre_pnl` は PNID・横取り・項目の種類・dnum を足して (b) から (c) へ移した。`wmov_wnd`・`wrsz_wnd` は全面モードと範囲外を直し、管理プロセスの誤りの表と解説の食い違いを (d) として認めた。`wget_dmn`・`wexe_dmn` は表示管理メニューの項目が原文の図 62（画像）にしか無いので (d) として認めた（入力受付状態の窓を MC_SEL、全面モードのあいだは MC_INACT にした）。`mcre_men`・`msel_men` は項目リストを 3.2.1.4 の形で読み MC_INACT・MC_EMPHAS・MC_ATTR・図形項目を入れて、MC_ATTR の文字色だけを使うのを (c) に足した。`cidl_par` は点滅とポインタの形を足して (b) から（メニューボタン・命令キーの押下が分からないのを (d)）、`cset_dat` はポインタの設定と EX_DNUM を足して (b) から（AS・MS の名の 15 字の上限を (c)）、`wopn_wnd` はスクロールバーを足して (b) から（ウィンドウの数が一杯なら EX_NOSPC、小さい外枠は最小に広げて、原文の誤りの表に無い EX_LIMIT・EX_PAR をやめた。差は前からの WA_STD の座標と管理プロセスの誤りの (d)） |
| (a) | 0 | 3.8 の「細部のため」とだけ書いた関数（要再監査）。`gcre_pat` は #281、`onew_obj` は照らし直して確認済、`orsz_vob`・`ofnd_vob` は差を認めて確認済、`odra_vob` は照らし直して確認済、`odra_vor` は差を認めて確認済、`oreg_vob`・`b_odup_vob`・`osta_prc`・`oexe_apg`・`ofmt_vob`・`oprc_dev` は照らし直して確認済 |
| (b) | 0 | なし（3.3 の最後の 6 関数 `ccre_par`・`ccre_sel`・`ccre_scr`・`ccre_vol`・`cact_par`・`cexe_par` は実装と試験を足して差を認めて確認済にした）。`ccut_txt`・`cins_txt` は座標の位置・選択領域の置き換え・切り捨て・NB・入力状態を入れて確認済。`cset_val` は関数値・size の扱い・SS のスクロール位置を原文どおりにして確認済。`cget_dat` はポインタの取出しにして確認済。`cdel_pwd`・`cdsp_pwd`・`cfnd_par`・`cchg_pwd` はパネル（PNID と -gid）・登録の順番・行程の終わりの削除を、`cdsp_par` は各 vis の動作を足して確認済。3.1 の `wchg_dsp`・`wget_bar` はスクロールバーを足して確認済。3.8 の `oput_dat` は処理中を EX_VOBJ にして、`oatt_vob` は装置を核に探させて、`ocls_wnd` はウィンドウマネージャから呼ばせて確認済 |

台帳の関数は 495: 適合確認済 391・差を認めて確認済 104・× のあるもの 0（2026-12-12 に数えた）。

2026-12-12 に × に戻した 5 関数（`wget_dmn`・`oget_men`・`oget_vmn`・`mcre_men`・`msel_men`）は、項目リストの属性コード（3.2 の `MC_LINE`・`MC_KEY`・`MC_IND`・`MC_SEL` と 3.3 の `MC_FIG`・`MC_ATTR`・`MC_EMPHAS`・`MC_INACT`）を 3.2.1.4 の形で読み書きするようにし、`oget_men`・`oget_vmn` は不能状態と仮身の状態を `MC_INACT` で反映して確かめ直した（`oget_men`・`oget_vmn` は確認済、他の 3 つは差を認めて確認済）。

## 決定の前の仕分け（記録）

| 分類 | 関数の数 | 内訳 |
|---|---|---|
| (a) | 14 | 2.3 `gcre_pat`、3.8 の「細部のため」とだけ書いた 13 関数（要再監査） |
| (b) | 58 | 3.3（25）、3.1（19）、3.8（9）、3.2（1）、2.3・2.4（3）、3.4（1） |
| (c) | 49 | 3.10 の網（18）、2.5 のフォント（15）、1.6 の連続した本体（4）、3.11 の印刷（4）、データボックスの中身の形（5）、`oend_prc`・`sus_dev`・`iput_str` |
| (d) | 20 | 見た目が実装依存とされる 3.8・3.1 の関数、`wend_dsp`・`def_exc`・`mchg_dsp`・`pdsp_tim`・`WA_STD` の座標 |

## (c) 方針を決めてもらう必要があったもの（決定で差を認めた。× の残るものは上のとおり (b) へ）

| まとまり | 関数 | 必要なこと |
|---|---|---|
| 網が無い | 3.10 の 18 関数（`so_socket`・`so_bind`・`so_listen`・`so_connect`・`so_accept`・`so_recv`・`so_recvfrom`・`so_send`・`so_sendto`・`so_sendmsg`・`so_recvmsg`・`so_select`・`so_fcntl`・`so_ioctl`・`so_getsockopt`・`so_setsockopt`・`so_getsockname`・`so_finish`） | virtio-net と TCP/IP を実装するか、ループバックだけを差として認めるか。`so_select`・`so_connect` の待ちと時間切れ、`O_NDELAY` はループバックでも実装できる（(b)） |
| フォント | 2.5 の 15 関数（`gset_chd`・`gget_chd`・`gset_fon`・`gget_fon`・`gset_scr`・`gget_chw`・`gget_chh`・`gget_stw`・`gget_sth`・`gget_str`・`gdra_chr`・`gdra_chp`・`gdra_str`・`gdra_stp`・`gcop_chr`） | 8×8 の ASCII しか無い。文字間隔・縦書き・大きさ・全角の字形・言語指定コードの切り替えには、フォントを入れる必要がある |
| 連続した本体 | 1.6 `wri_rec`・`ins_rec`・`del_rec`・`trc_rec` | 写像中の `ER_BUSY` が原文より広い。ファイルの本体を 1 つの連続した領域に置く設計を変えるか、差として認めるか |
| 印刷 | 3.11 `rprn_fil`・`rset_par`・`rout_fil`・`rpvw_fil` | レイアウタ・ドライバが無い |
| データボックスの中身 | 3.3 `copn_par`、3.2 `mopn_men`・`mopn_gmn`、3.4 `popn_pnl`・`pact_err` | 原文は `PARTS_DATA`・`MENU_DATA`・`GMENU_DATA`・`PANEL_DATA` の中身の形を定めていない。「対応する `ccre_par`・`mcre_men`・`mcre_gmn`・`pcre_pnl` の定義と同じ形」と決めてよいか。決めれば、`mopn_*`・`popn_pnl`・`pact_err` は実装できる |
| 登録簿 | 3.8 `oend_prc` | 固有データの 64 B の上限。登録簿の項の配置（1 項 192 B）を変える必要がある |
| 電源管理 | 1.8 `sus_dev` | サスペンドの仕組みが無い（QEMU virt 上で何を「サスペンド」とするか） |
| かな漢字変換 | 3.7 `iput_str` | 変換モードが無い |

## (d) 原文が曖昧なもの

| 関数 | 曖昧な所 |
|---|---|
| 3.1 `wend_dsp` | 解説は管理プロセスでないときを `EX_WPRC`、エラーの一覧は `EX_ADR` とする |
| 1.10 `def_exc` | `ER_CTX` がどの文脈で起きるかを原文が定めない |
| 3.2 `mchg_dsp` | `MENUDISP` の枠の属性は図 68（画像）。属性を描画に反映していない（(b) でもある） |
| 3.4 `pdsp_tim` | `stat` のビットの意味が推定 |
| 3.2 `mcre_men`・`mchg_atr` | 子項目は 127 までだが、原文は「実際に登録できる項目数は画面の大きさに依存する」とする。画面（240 ピクセル、1 行 12 ピクセル）に表示できる 19 項目を上限にした（#292。以前は 32）。`mcre_men` の attr・dnum は #292 で足した |
| 3.1 `wopn_wnd`・`wmov_wnd`・`wcnv_rec` | `WA_STD` の正規座標の解釈 |
| 3.1 `wsta_dsp` | `RLIST` の形 |
| 3.1 `wchg_wnd`・`wchg_ful`、3.8 `odsp_vob`・`odsp_vor`・`odsp_inf`・`aset_sel`・`adsp_sel`・`adsp_slt`・`apnl_men`・`oopn_obj` | 見た目が実装依存。見た目を期待値にしない形で確認済にしてよいか |

## (b) 実装の作業が要るもの

- **3.3（0）**: 各 `ccre_*` の型ごとの差・`cact_par`・`cexe_par` は実装と試験を足して、差を認めて確認済にした（[btron3-parts.md](btron3-parts.md) の「型ごとの表示と操作・cact_par・cexe_par」）。
- **3.1（0）**: `wopn_wnd`・`wchg_dsp`・`wget_bar` はスクロールバーを 3.3 の `P_SBAR` のボリュームとして作って、`wchg_dsp`・`wget_bar` は確認済、`wopn_wnd` は前からの (d)（WA_STD の座標・管理プロセスの誤り）で差を認めて確認済にした。`wopn_pwd` は EV_INACT の受信を待つようにして確認済、`wget_dmn`・`wexe_dmn` は (d) として差を認めて確認済にした。`wget_evt`（非アクティブプロセス・`EV_MSG`・フロントエンドプロセス）・`wdef_fep` は実装と試験で確認済、`wmov_wnd`・`wrsz_wnd` は (d) として差を認めて確認済にした。`wcls_wnd`・`wget_sts`・`wera_wnd`・`wget_tit`・`wset_tit` は実装と試験で確認済、`wsta_drg`・`wmov_drg`・`wrsz_drg`・`wscr_wnd`（管理プロセスの誤りの表と解説の食い違い。`wmov_drg`・`wrsz_drg` はドラッグ中に残すイベントの上限も (c)）は (d)、`wset_bgp`・`wget_bgp`（パターンの kind 0 だけ）は (c) として差を認めて確認済にした。`wopn_wnd` はスクロールバーが無いことを照らし直して (b) に戻した。
- 2.3 `gopn_mem` は、装置を指定したメモリ描画環境と CSPEC を足し、複数プレーン（ビットの並びが図にしか無い）を (d) で差として認めた。2.4 `gfil_gen`・`gscr_rec` は、隠れていた部分の塗りを足し、`EG_NOSPC` が起きないことを記録して確認済にした。
- **3.8**: `ochg_nam` はウィンドウのタイトル・デバイス仮身の名前・付箋・取り消しの 0・パネルを足して、`ochg_rel` は続柄名の変更・登録とパネルを足して、`onew_obj` は取り消しの 0・切断状態のデバイス接続パネル・エラーパネル・新版作成中パネルを足して確認済にした。`oget_men`・`oget_vmn`・`oexe_vmn`（メニューの項目、`VM_NEW`）、`otad_vob`（仮身リスト指定、`M_TADREQ`）、`oatt_vob`（論理デバイス名、エラーパネル）、`oput_dat`（貼り込み先）、`ocls_wnd`（照らし直した結果。`wcls_wnd` が呼ばない。wid < 0 で登録した仮身も消していたのは #282 で直した）。
- 3.8 の照らし直しでは、2 関数とも実装の差が見つかった。残りの「細部のため」の関数も (b) である見込みが高い。

## (a) 試験か台帳の見直しで済む見込みのもの

- 2.3 `gcre_pat`: `EG_NOSPC`（確保の失敗）の試験が無いだけだった。ローカル塊域を埋める試験を足して確認済にした。
- 3.8 の要再監査: なし（すべて照らし直した）。

## 開いている PR

- #277: 1.6 `loc_rec` を確認済にする（待ちの順と `ER_MINTR`）。
- #278: 3.1 `wsnd_evt` を確認済にする（受け箱の満杯、内部・パネルウィンドウ宛）。
- #279: 3.3 `copn_par` の誤りコードとパネルへの登録を直す。データボックスの中身の形の問題で、確認済にはしない。
