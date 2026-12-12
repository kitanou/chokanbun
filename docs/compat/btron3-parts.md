# BTRON3 OS 仕様編 第3章 3.3 パーツマネージャ — 要求の整理（F4・F7）

> 出典: BTRON3 仕様書 Ver. 3.20.00 第2編 第3章 3.3（`os_spec/shell/parts.html`、33 関数・11 種のパーツ）。更新: 2026-11-01。
> 状況: **要求抽出と実装**（`user/btron/parts.mkn`、11 種・33/33 関数、`描試` 31 項目。下の §8〜§10）。原文は漢字切替列の ESC が欠けた形で取得され、手作業で復号した。**(推定)** は読みが確定していない箇所。図 79〜95 は画像で未確認。本文は転載せず独自の言い回しで要約する。

## 1. 位置づけ

- HMI の部品（パーツ）の表示と操作を担う。パーツは 1 つのウィンドウかパネルに属して登録される。登録は、定義構造体を渡す `ccre_*` か、データマネージャの `PARTS_DATA` を番号で指す `copn_par`。
- パーツ ID（`PAID`、正の `W`）は**行程グローバル**で、他行程からも操作できる（メニューやパネルの ID は行程ローカル）。所属ウィンドウ／パネルの削除、または登録行程の終了で自動削除される。文字列などの参照先がプロセスローカルなら他行程からは使えない。
- 型と属性は登録後に変更できない。状態（表示・点滅・入力可否・操作許可・枠・強調）は後から変えられる。表示領域 `r` は所属ウィンドウ／パネルの相対座標。
- パネル（3.4）の `PARTS_ITEM` と、`pact_pnl` が呼ぶ `cact_par` の相手。つまり 3.4 の実用的な実装にはパーツが要る。

## 2. パーツの種類（11）

| 型 | 定数 | 名称 | 要点 |
|---|---|---|---|
| 1 | `TB_PARTS` | テキストボックス | 1 行文字列の表示と編集。ドラッグで選択。`P_APPEND` で既定の選択位置が変わる |
| 2 | `XB_PARTS` | シークレットテキストボックス | `TB` と同機能で、内容を読めない形で表示 |
| 3 | `NB_PARTS` | 数値ボックス | 数値の表示と入力。`fmt` で桁・小数点・ゼロ表示 |
| 4 | `SB_PARTS` | シリアルボックス | `fmt` 文字列で複数フィールドを定義し、各フィールドを数値または選択肢で編集 |
| 5 | `AS_PARTS` | テキストオルタネートスイッチ | 名称と ON/OFF。クリックで反転 |
| 6 | `MS_PARTS` | テキストモメンタリスイッチ | 名称のみ。押している間だけ反応し、状態は持たない |
| 7 | `PA_PARTS` | ピクトグラムオルタネート | ON/OFF 用の 2 つの `BMAP_DATA` を切り替え |
| 8 | `PM_PARTS` | ピクトグラムモメンタリ | 1 つの `BMAP_DATA`（`offpat` 未使用） |
| 9 | `WS_PARTS` | スイッチセレクタ | 複数の選択肢から 1 つ（`P_NOSEL` なら 0 個も可） |
| 10 | `SS_PARTS` | スクロールセレクタ | `WS` と同様で、選択肢が多いとスクロール。`P_NUMBER` で番号付け |
| 11 | `VL_PARTS` | ボリューム | スライダ。`clo`/`chi`（現在値）、`lo`/`hi`（全体）。`P_HALIGN` で縦横、`P_SBAR` でスクロールバー化 |

## 3. データ型

| 名 | 内容 |
|---|---|
| `PARTDISP` | 表示属性 `frpat`（枠／下線パターン）・`bgpat`（背景、0 は既定）・`chcol`（文字色、負は既定）・`misc`（カーソルと選択部の色 (推定)） |
| `TEXTBOX` | `type`・`r`・`txsize`（最大文字数。`TNULL` を含み、上限は実装依存で 80 文字以上）・`text`・`atr` |
| `NUMBOX` | `type`・`r`・`fmt`・`cv`（整数 `l` か実数 `d` の共用体）・`atr` |
| `SERBOX` | `type`・`r`・`fmt`（`TC*`）・`nfld`・`cv`（`W*`）・`atr` |
| `SWSEL` | `type`・`r`・`cv`・`name`・`atr`（`AS`/`MS`/`WS`/`SS` で共用） |
| `PICTSW` | `type`・`r`・`cv`・`onpat`・`offpat`・`atr` |
| `VOLUME` | `type`・`r`・`clo`・`chi`・`lo`・`hi`・`patnum`・`atr` |
| `PARTS` | 上の共用体 |
| `type` | 下位 5 ビットが型（`P_TYPE` = 0x001f）、以降が属性・状態ビット |

数値ボックスの `fmt`: 桁数・整数／実数・小数以下の桁数（0〜15）・末尾ゼロ表示・全角／半角など。シリアルボックスの `fmt` は、数値フィールド（`0000 11ZA SSSS SSSS` に最小値・最大値が続く）、項目フィールド（`0000 1000 SSSS SSSS`）、終了コード（全ビット 0）の列。

## 4. 定数

| 区分 | 定数（値） |
|---|---|
| 属性 | `P_HALIGN` 0x0020、型ごとに別意味のもの: 0x0040（`P_PRESS`/`P_NUMBER`/`P_DOUBLE`/`P_SBAR`）、0x0080（`P_DCLICK`/`P_NOSEL`/`P_APPEND`/`P_NONOB`）。`P_EMPHAS` 0x0200、`P_NOFRAME` 0x0400、`P_DISABLE` 0x0800、`P_INACT` 0x1000、`P_BLINK` 0x2000、`P_DISP` 0x4000、`P_PARTDISP` 0x8000 |
| 文字属性 | `MC_STR` 0x1000、`MC_FIG` 0x1001、`MC_ATTR` 0x1002、`MC_EMPHAS` 0x1400、`MC_INACT` 0x1800、`MC_SFLD` 0x0800、`MC_NFLD` 0x0c00、`MC_NZERO` 0x0200、`MC_NLEFT` 0x0100（3.2 の `MC_*` と数値が異なるので要確認） |
| 数値 | `P_LNUM` 0、`P_DNUM` 0x0080、`P_FIX1` 0x0010 (推定)、`S_UNDEF` 0x8000、`L_UNDEF` 0x80000000、`D_UNDEF` 1.797693e308（注釈は NaN で不整合） |
| 終了コード | `P_CHANGE` 0x1000、`P_BREAK` 0x2000、`P_SMASK` 0x0fff、`P_MENU` 0x6010、`P_EVENT` 0x6020。戻り値の形は `01PC SSSS SSSS SSSS`（0x4000 + 中断 + 変化 + 終了理由） |
| クリック・理由 | `P_SGL` 1・`P_DBL` 2。終了理由 `P_TAB` 0・`P_NL` 1・`P_END` 2・`P_BUT` 3・`P_MOVE` 4・`P_COPY` 5。方向 `P_UP` 0・`P_DOWN` 1。移動 `P_SMOOTH` 0・`P_AREA` 4・`P_JUMP` 8 |
| 表示制御（`cdsp_par`） | `P_ERASE` 0、`P_NODISP` 0x1000、`P_RDISP` 0x8000（ほか `P_DISP`・`P_BLINK`） |
| 状態変更（`cchg_par`） | `P_NORMAL` 2・`P_FRAME` 4・`P_ENABLE` 8・`P_ACT` 0x10。対の `P_EMPHAS`・`P_NOFRAME`・`P_DISABLE`・`P_INACT` と、組ごとに 1 つずつ OR |

## 5. 関数（33）

共通: 戻り値は正常で 0 以上、エラーで負。エラーは `EX_*`。

| 群 | 関数 | 要点 | エラー |
|---|---|---|---|
| 登録 | `ccre_par(wid, PARTS*)` | 定義から登録。表示状態なら表示、消去状態なら登録のみ | `EX_ADR` `EX_NOSPC` `EX_PAR` `EX_WID` `EX_DNUM` |
| | `ccre_tbx`・`ccre_xbx`・`ccre_nbx`・`ccre_sbx`・`ccre_asw`・`ccre_msw`・`ccre_pas`・`ccre_pms`・`ccre_sel`・`ccre_scr`・`ccre_vol` | 種類別の登録（11）。引数 `ty` は無視され型は関数で固定 | 原文に節なし |
| | `copn_par(wid, dnum, PNT*)` | `PARTS_DATA` から登録。`pos` が NULL なら定義内の位置 | `EX_ADR` `EX_DNUM` `EX_NOSPC` `EX_PAR` `EX_WID` |
| 削除 | `cdel_par(pid, opt)` | 1 つ削除。`opt` は 0（表示を消す）か 0 以外（残す） | `EX_PID` |
| | `cdel_pwd(wid, opt)` | 窓内の全パーツ。`P_SBAR` のボリュームは除く | `EX_WID` |
| 表示 | `cdsp_par(pid, vis)` | 消去・表示・点滅・再表示 | `EX_PAR` `EX_PID` |
| | `cdsp_pwd(wid, RECT*, vis)` | 矩形内の全パーツ。NULL は全域。`P_SBAR` は除く | `EX_ADR` `EX_PAR` `EX_WID` |
| 検索 | `cchk_par(pid, pos)` | 点がパーツ内なら型コード（1〜11）、外は 0。`P_DISABLE` や非表示は常に 0 | `EX_PID` |
| | `cfnd_par(wid, pos, pid*)` | 登録順に点位置のパーツを探す。`P_DISABLE`・非表示・`P_SBAR` は除く | `EX_ADR` `EX_WID` |
| 操作 | `cact_par(pid, WEVENT*)` | 入力イベントに対する操作を始める。対象外・操作不可・非入力状態は何もせず 0。中断時は 01PC 形式を返し、`ev` を `EV_NULL` にして再呼出し | `EX_ADR` `EX_PID` |
| | `cexe_par(pid, WEVENT*)` | 1 イベントだけ処理する版。`wget_evt` の結果を渡す。`P_EVENT` 時の扱いは `cact_par` と同様 (推定) | `EX_ADR` `EX_PID` |
| 値 | `cget_val(pid, size, W*)` | 現在値の取得。`TB`/`XB` は文字列、`NB` は整数か実数、`SB` は `cv` 列、`SS` は [cv, 表示数, 先頭番号]、`VL` は `clo`・`chi`・`lo`・`hi`、`MS` は 0。戻り値は格納したワード数 | `EX_ADR` `EX_PID` |
| | `cset_val(pid, size, W*)` | 現在値の設定。表示中なら再描画。`SS` は可視範囲へスクロール | `EX_ADR` `EX_PAR` `EX_PID` |
| 定義 | `cget_dat(pid, W*)` | 定義データ（`txsize`・`fmt`・`name`・`onpat`/`offpat`・`patnum`）の取得 | 原文に節なし |
| | `cset_dat(pid, W)` | 定義データの設定。`SB` の項目数が変わると `EX_PAR` で不変。引数の型が説明と食い違う | `EX_DNUM` `EX_PAR` `EX_PID` |
| 文字列 | `ccut_txt(pid, size, buff, cut)` | `TB`/`XB` の選択範囲を取得。`cut` ≠ 0 なら削除。`buff` が NULL なら長さのみ | `EX_ADR` `EX_PAR` `EX_PID` |
| | `cins_txt(pid, pos, buff)` | 位置に挿入し、挿入部が選択状態になる。`txsize` 超過は切り捨て (推定) | `EX_ADR` `EX_PAR` `EX_PID` |
| 位置・状態 | `cget_pos`・`cset_pos(pid, RECT*)` | 表示矩形の取得・設定。設定は新旧の領域を再描画 | `EX_ADR` `EX_PAR` `EX_PID` |
| | `cget_sts(pid, wid*)` | 型・属性・状態ワードと所属 ID | `EX_ADR` `EX_PID` |
| | `cchg_par(pid, cmd)` | 状態変更（対の同時指定は `EX_PAR`） | `EX_PAR` `EX_PID` |
| | `cchg_pwd(wid, cmd)` | 窓内の全パーツ。`P_SBAR` のボリュームは除く | `EX_PAR` `EX_WID` |
| 定常 | `cidl_par(wid, pos*)` | 点滅やポインタ形状などの定常処理。`P_SBAR` も対象 | `EX_ADR` `EX_WID` |

## 6. 未確認・未解決

- `ccre_*` 11 関数と `cget_dat` のエラー欄が空。`ccut_txt` の `cut` = 0 の説明、`P_COPY`・`P_DOWN` の注記の末尾、`cget_val` の `size` = 2 の説明が欠落。
- `D_UNDEF` の値と注記の不整合。`ccre_nbx` の `W *val` と `NUMBOX.cv`（共用体）の不一致。`cset_dat` の `W par` が `PA_PARTS` では `W*` という説明。型ごとに 0x0040・0x0080・0x8000 が別の意味を持つので、読み誤りに注意。
- `MC_*` の値が 3.2 と食い違う（3.2 は `MC_IND` 0x1100 など）。どちらの章でも原文の確認が要る。
- 図 79〜95。`PARTS_DATA`・`PAT_DATA`・`BMAP_DATA`（3.6・共有データ編）の形式。`EX_PID`・`EX_WID` ほかの数値（`er.mkn` に未定義）。

## 7. 実装に向けた依存

- 描画は 2.4・2.5、入力は 1.7 と 3.1 の `wget_evt`。`cact_par`・`cexe_par` は `wget_evt` の結果を受けるので、3.1 のイベントは実装済みで足りる。
- 最小の実装は、`ccre_msw`・`ccre_asw`（文字のスイッチ）、`cdel_par`、`cdsp_par`、`cchk_par`・`cfnd_par`、`cact_par`（押下の検出）。次いでテキストボックスと数値ボックス。3.4 パネルの `PARTS_ITEM` はこれに依存する。
- 現状: 33/33 関数を実装（§8〜§10）。`copn_par` は 3.6 の登録表（[btron3-data.md](btron3-data.md)）の `PARTS_DATA` から登録する。

## 8. 実装の状況（最小実装）

- 実装（第 2 弾で `cget_pos`・`cset_pos`・`cchg_par`・`cchg_pwd`・`cget_dat`・`cset_dat` を追加、計 18/33）: `ccre_asw`・`ccre_msw`・`cdel_par`・`cdel_pwd`・`cdsp_par`・`cdsp_pwd`・`cchk_par`・`cfnd_par`・`cact_par`・`cget_val`・`cset_val`・`cget_sts`（12/33）。型は `AS_PARTS`・`MS_PARTS` のみ。`EX_PID` を `er.mkn` に足した（0xFFFE000E）。
- 表は共有画面の塊の +0x90000（窓表の続き）。パーツ ID は 1〜64 で行程をまたぐ。記録の欄は `wnd.mkn` の先頭に記す。窓を閉じる（`wcls_wnd`）と所属パーツも消える。
- **【選択の記録】** 引数は PARTS 構造体の並びから `ccre_asw(wid, r, cv, name, atr)`・`ccre_msw(wid, r, name, atr)` とした（**2026-11-05 に原文を読み直して公開の `ccre_*` を原文の原型 `(wid, ty, r, …, PARTDISP *atr)` に直した。ここに書いた引数は内部の `部作*` のもの**）。名は記録に写す（15 字まで。**後に 127 字まで**）。座標は作業領域の左上が原点。
  `cact_par` は NOWAIT（`wugt_evt` で戻したイベントも取り出せるように）で一定回数まで離すのを待ち、関係ないイベントや回数切れでは P_EVENT（0x6020）を返して中断、`ev = EV_NULL` で呼び直すと続ける。離したのが矩形の中なら P_CHANGE 付き（0x5003）、外なら 0x4003。AS は中で離すと反転する。終了コードの細部は (推定)（**2026-12-12 にスイッチ 4 種を原文の表示と戻り値に直した。下の「スイッチ 4 種」の項を参照**）。
  表示は白地・黒枠（P_EMPHAS は 2 ピクセル）・名を中央、ON と押下中は白黒反転、P_DISABLE・P_INACT は灰色の文字（**2026-12-12 にスイッチ 4 種を原文の表示と戻り値に直した。下の「スイッチ 4 種」の項を参照**）。消去は白で塗る（窓の背景は取れない）。
- **【未対応】** 残りの 9 種、`ccre_par`・`copn_par`、`ccut_txt`・`cins_txt`・`cexe_par`・`cidl_par` ほか、点滅、パネルの所属、行程終了での自動削除。
- **【選択の記録】（第 2 弾）** `cchg_par` の `cmd` は、対の前者（`P_NORMAL` 2・`P_FRAME` 4・`P_ENABLE` 8・`P_ACT` 0x10）で状態を既定に戻し、後者（`P_EMPHAS` 0x200・`P_NOFRAME` 0x400・`P_DISABLE` 0x800・`P_INACT` 0x1000）で立てる。0・不明なビット・同じ組の同時指定は `EX_PAR`。
  `cset_pos` は古い領域を白で消してから新しい領域に描く。`cget_dat`・`cset_dat` は AS・MS では名（TC、NUL 終わり。取得は 32 B 要る、設定は 15 字まで。**後に取得はポインタ、設定は 127 字まで**）を扱い、`par` の型は (推定)。

## 9. 実装の状況（第 3 弾: テキスト・数値ボックス）

`ccre_tbx`・`ccre_xbx`・`ccre_nbx`・`ccre_par`・`cexe_par`・`cidl_par`・`ccut_txt`・`cins_txt` の 8 関数を足し（計 26/33）、型は `TB_PARTS`・`XB_PARTS`・`NB_PARTS` を扱う（`描試` 8 項目を足して 21 項目）。`cget_val`・`cset_val`・`cget_dat`・`cset_dat`・`cact_par`・表示は型で分けた。原文が取得できていない部分は次のとおり選んだ（`parts.mkn` の第 3 弾の先頭にも記す）。

- **記録**: TB・XB の文字（TC、NUL 終わり）は共有画面の塊の `部表` + 0x4000 から 256 B ずつ（`txsize` は 120 まで）。記録の +80 が文字数、+88 が変更の印、+96・+104 が選択の始めと終わり、+112 が `txsize`。NB は +64 が値（符号付き）、+96 が `fmt`（下位 8 ビットが桁数 1〜15、0x200 で先頭の 0 を表示）。
- **引数**: `ccre_tbx`・`ccre_xbx` は `(wid, r, txsize, text, atr)`（`text` = NULL は空、`txsize - 1` 字を超えると `EX_PAR`）、`ccre_nbx` は `(wid, r, fmt, val, atr)`（`val` は W の番地）。数値は整数だけで、`P_DNUM` と桁を超える値は `EX_PAR`。`ccre_par` の `PARTS` は +0 type・+4 r・+12 第 1 欄・+16 第 2 欄・+24 atr（32 B）で、TB・XB・NB・AS・MS 以外は `EX_PAR`。
- **表示と編集**: 白地・黒枠。TB は文字、XB は `*`、NB は右寄せ。選択部は白黒反転で、`P_APPEND` は選択を末尾の挿入位置だけにする。`KEYDWN`・`AUTKEY` の文字（情報の下位 16 ビット）が 0x20 以上なら選択を置き換えて挿入（NB は数字と `-`）、BS・DEL は削除、Enter は `P_NL`・Tab は `P_TAB` で終わる。領域内の `BUTDWN` は挿入位置を置き、領域外の `BUTDWN` は `P_BUT` で終わる。終わりの値は 0x4000 + 理由（操作中に変わったなら `P_CHANGE`）。
- **値・定義**: `cget_val`・`cset_val` は文字列（NUL を含む TC を W の語に詰める）か NB の W 1 語。`cget_dat`・`cset_dat` は `txsize`・`fmt`。`ccut_txt` の `size` は NUL を含む TC の数、`cins_txt` は `txsize` を超える分を切り捨てて入れた字数を返す。`cidl_par` は引数の検査だけ（推定）。

【未対応】矢印キー・ドラッグでの選択・カーソルの点滅（TB・XB・NB）、点滅、パネルの所属、行程終了での自動削除（残りは §10）。

【後の変更（#42、2026-12-12）】この節の記録・引数・表示の一部は次のとおり変わった（台帳 `btron3-ledger.md` が今の扱い）。
- `ccre_par` の `PARTS` は原文 3.3.3 の各構造（ポインタは 8 B で自然な境界）。状態と属性は type の語に入れ、`atr`（PARTDISP、16 B）は type に `P_PARTDISP` があるときだけ各構造の後ろ（TB・XB・NB・AS・MS・WS・SS・PA・PM は +24、VL は +32、SB は +40）から読む。`copn_par`・`PARTS_ITEM` はこの形を 56 B まで写す。
- 表示は表示属性（frpat・bgpat・chcol・misc）で描き、禁止状態は枠でなく下線、XB は斜線（入力状態で字に OR）、入りきらない字は横に送る。選択領域は反転でなく 1 ピクセルのちらつき枠で、`cidl_par` が点滅させる。XB は常に全体が選択領域。
- `text` の先頭の `MC_STR`・`MC_ATTR` を読み、`MC_ATTR` の色を字に使う。NB の `fmt` は原文の SSSS SSSS TPxF DDDD で、T = 1（実数）は `EX_PAR`、値は W 全体、`L_UNDEF` は空白。
- SB（`ccre_sbx`）は原文 3.3.2.4 の fmt（先頭の属性コード・整数フィールド指定と Z/A・項目フィールド指定と候補項目リスト・固定文字列）で 16 欄まで。欄の値は `部表` + 0x9000 に置く。ボックスとして入力状態を持ち、押した点に最も近い欄を選び、後端の操作ボックスの ▲▼・数字・[一字消]・[タブ] で変える。パネルでもボックスとして扱う。項目データの図形（MC_FIG）は BMAP_DATA・PICT_DATA を描き、PAT_DATA は欄を塗り、PTR_DATA はポインタの形を描く。押し続けての連続の変化・[変換]・[逆変換] はまだ。
- スイッチ 4 種（AS・MS・PA・PM）は原文 3.3.2.5〜3.3.2.8 の表示: 角を丸めた枠（frpat）と背景（bgpat）、AS は左詰めのインジケータ（OFF ＝・ON ≠ を線で描く。misc の PAT_DATA で塗る）と名、MS は中央揃えの名、PA・PM は BMAP_DATA の図形を中央に（offpat = 0 の OFF は onpat の反転）。押している間は AS がインジケータ、MS が枠の内部、PA・PM が図形を反転する。禁止・不能状態は灰色化、点滅は AS がインジケータ・MS が名・PA と PM が図形だけ。名は登録時に 127 語まで写し、先頭の MC_ATTR の色・MC_FIG の図形を使う。MS・PM の P_PRESS（0x6000）と P_DCLICK（0x5002。間隔の待ちの途中のキーは取り除き、他のイベントは戻す）を入れ、AS・PA の戻り値は 010C … 000S。処理中のキーのイベントは取り除いて無視する。

## 10. 実装の状況（第 4 弾: 残りの 6 種と `copn_par`）

`ccre_sbx`・`ccre_pas`・`ccre_pms`・`ccre_sel`・`ccre_scr`・`ccre_vol`・`copn_par` の 7 関数を足し（計 33/33）、型は `SB_PARTS`・`PA_PARTS`・`PM_PARTS`・`WS_PARTS`・`SS_PARTS`・`VL_PARTS` を扱う（`描試` 10 項目を足して 31 項目）。`cget_val`・`cset_val`・`cget_dat`・`cset_dat`・`cact_par`・`cexe_par`・`ccre_par`・表示は型で分けた。`EX_DNUM`（0xFFFE0012）を `er.mkn` に足した。選び方は `parts.mkn` の第 4 弾の先頭にも記す。

- **引数**（公開の `ccre_*` は原文の原型 `(wid, ty, r, …, PARTDISP *atr)`。`ty` の型ビットは無視、`atr` は NULL か 16 B の領域、`ccre_vol` の `val` は `W[4]`。内部の `部作*` は属性の語を受ける）。`ccre_sbx(wid, r, fmt, nfld, cv, atr)`・`ccre_pas(wid, r, cv, onpat, offpat, atr)`・`ccre_pms(wid, r, onpat, atr)`・`ccre_sel`・`ccre_scr(wid, r, cv, items, atr)`・`ccre_vol(wid, r, clo, chi, lo, hi, atr)`。`items` は TC の列で、項目ごとに NUL、最後に空の項目（127 字・32 項目まで）。WS・SS の `cv` は原文どおり 1 起点で、0 は選んでいない（`P_NOSEL` のときだけ）。VL の lo・hi・clo・chi は大小を問わない（clo・chi が lo と hi の間にあり、lo ≠ hi）。`ccre_par` の `PARTS` は +12・+16・+20・+24（atr）・+28 を型ごとに使い、SB は +32 に `cv` の番地を持つ 40 B。
- **SB の `fmt`**: 数値欄は 0x0C00 + 桁数（1〜9）の後に最小・最大（0〜65535）、項目欄は 0x0800 + 選択肢の数（1〜16）の後に選択肢（NUL 終わり）、終わりは 0。欄は 8 まで。（【後の変更】今は原文 3.3.2.4 の形。下の「後の変更」の SB の項を見よ）
- **表示と操作**: WS・SS は 12 ピクセルごとの行で、選んだ行が白黒反転。VL は `P_HALIGN` で横、無ければ縦で、clo〜chi を帯にする。SB は欄を空白 1 字で区切る。PA・PM は `BMAP_DATA` が無いので、onpat か offpat が 0 でなければ中に小さな四角を描く。離したのが矩形の中なら、WS・SS は行の選択（`P_NOSEL` で再クリックすると解除）、VL は近い方の端を動かす（clo = chi なら両方）、SB は押した欄を 1 つ進める（最大の次は最小、選択肢は一巡）、PA は反転。値が変わると `P_CHANGE`。
- **値・定義**: `cget_val` は SB が欄の値、WS が番号、SS が [番号, 見える行数, 先頭番号]（番号は 1 起点）、MS・PM が 0、VL が clo・chi・lo・hi。`cset_val` は範囲を検査し、SS は見える所へスクロール。`cget_dat` は PA・PM が onpat・offpat、他は項目数・欄数・`patnum`。`cset_dat` は PA・PM が 2 語の番地、VL が `patnum`、SB・WS・SS は `EX_PAR`。
- **`copn_par`**: データマネージャ（3.6、`data.mkn`）の `PARTS_DATA` の dnum 番から `ccre_par` と同じ手順で登録する（`pos` で左上を動かす。無ければ `EX_DNUM`、32 B 未満は `EX_PAR`）。

【未対応】`P_NUMBER`（SS の番号付け）、SB のキー操作・数値欄の直接入力（【後の変更】入れた）、VL のドラッグ・縦横の向きの検証、ピクトグラムの絵、矢印キー・ドラッグ選択・カーソルの点滅、点滅、パネルの所属、行程終了での自動削除。

## 原文との照合（2026-11-30、#42）

原文（parts.html）を Python で復号して読み直し、次を原文に合わせた。

- `cget_val`: スイッチ・セレクタは関数値も現在値（AS は 0／1、MS は 0）。`size ≦ 0` か `value = NULL` なら格納せずに関数値だけ（以前は語数を返し、NULL は `EX_ADR`）。
- `cset_val`: 関数値は設定したワード数（AS は 1）。`size ≦ 0` なら何も設定せず 0（以前は 0 を返し、size 0 は `EX_PAR`）。
- `cget_sts`: `wid` が NULL なら格納しない（以前は `EX_ADR`）。
- `cact_par`（テキストのオルタネート・モーメンタリスイッチ）: リリースの関数値は原文の 010C 0000 0000 000S（`0x4000 | C << 12 | S`。AS の S は新しい現在値、MS は矩形内なら 1）。以前は `P_BUT` を足していた。不能状態のパーツはプレスで可能状態にする（以前は無視）。モーメンタリスイッチは EV_NULL を矩形内のプレスとみなす。

台帳で確認済みは `cdel_par`・`cget_sts`・`cget_pos`。他は次の差が残るので未確認: 各 `ccre_*`（実数の数値ボックス、シリアルボックスのフィールド数と Z/A フラグ、2 列のセレクタ、`P_NUMBER`、ピクトグラム、ボリュームのパターン、`P_DCLICK`・`P_PRESS`、PARTDISP）、`copn_par`（成功の試験が無い）、`cdel_pwd`・`cchg_pwd`・`cdsp_pwd`・`cfnd_par`（`P_SBAR`）、`cdsp_par`（`P_RDISP` が隠れたパーツを出さない、`P_BLINK`）、`cchk_par`・`cfnd_par`（PNT を番地で受け `EX_ADR` を足している）、`cact_par`（`EV_SWITCH`、ボックス以外の型、`P_MENU`）、`cget_val`・`cset_val`（スイッチ以外の型の NULL・size の扱いは試験していない）、`cget_dat`・`cset_dat`（名前をポインタでなく写す）、`ccut_txt`（バッファ不足で切り詰めない、数値ボックス）、`cins_txt`（位置が座標でない、選択の置き換え）、`cset_pos`（元の領域を消す）、`cidl_par`（点滅・ポインタの形が無い）、`cexe_par`（他のイベントで `P_EVENT` を返さない）、`cchg_par`（cmd = 0 を `EX_PAR` にする）。登録したプロセスの終了での削除も無い。

## 照合の続き（2026-12-03、#42）

- `cchg_par`・`cchg_pwd`: 原文のエラーは矛盾する組み合わせ（`P_EMPHAS` と `P_NORMAL` など）だけなので、`cmd` = 0 は何も変えずに 0 を返す（以前は `EX_PAR`）。
- `cchk_par`・`cfnd_par`: `pos` を原文のとおり PNT の値（下位 16 ビットが x、上位 16 ビットが y）で受ける（以前は番地で受け、読めなければ `EX_ADR`）。
- `cset_pos`: 表示中なら新しい領域に描き、元の領域の表示には何もしない（原文。以前は元の領域を消した）。
- `cchg_par`・`cchk_par`・`cset_pos` を確認済みにした（3.3 は 6 関数）。`cfnd_par`・`cchg_pwd` は `P_SBAR` のボリュームが無いので未確認のまま。

## cget_val を原文どおりに（2026-12-07、#42）

- テキストボックス・シークレットテキストボックス: `size` を文字数（TC の数）として扱い、足りなければ先頭の `size − 1` 字と TNULL を入れて、入れた文字列長を返す（以前は `size` をワード数とし、足りなければ `EX_PAR`、関数値はワード数）。`size ≦ 0` か `value = NULL` は最大文字数（`txsize`）を返す。
- 数値ボックスは関数値 1（整数。実数の数値ボックスは `ccre_nbx` が作れない）。シリアルボックス・ボリュームは `size` 分だけ入れて全体のワード数を返す（以前は足りなければ `EX_PAR`）。スクロールセレクタの関数値は現在値（以前はワード数 3）。
- 読めない番地の `EX_ADR` は、実際に書く分だけで調べる。
- `cget_val` を確認済みにした（3.3 は 7 関数）。

## copn_par の誤りとパネルへの登録（2026-12-10、#42）

- 定義データが 32 B 未満のとき、原文の一覧に無い `EX_DFMT` を返していた。`EX_PAR` にした。
- 所属の検査が `ccre_par` と違い、ウィンドウしか受けなかった。負の wid（自分の行程のパネルの描画環境）も受けるようにした。
- `pos` による移動、`P_DISP` の無い定義を表示しないこと、パネルへの登録を試験した。ただし、原文は `PARTS_DATA` の中身の形も、wid でパネルを指す方法も定めていないので、`copn_par` は未確認のまま（`MENU_DATA`・`GMENU_DATA`・`PANEL_DATA` と同じ原因）。

## 群の操作・表示制御・行程の終わり（2026-12-12、#42）

- `cdel_pwd`・`cdsp_pwd`・`cfnd_par`・`cchg_pwd`: `wid` にウィンドウ ID のほか、パネル ID（`pcre_pnl` の PNID。原文 3.4 ではパネル ID はウィンドウ ID に等しい）と、パネルのパーツの所属の値 -gid（`ccre_par` の【選択の記録】）を受ける。どちらでも同じパネルのパーツを指す。登録（`ccre_*`・`copn_par`）でも PNID を受けて -gid に直す。パネルのパーツを扱えるのは、パネルの描画環境を持つ行程（パネルを作った行程）だけ（他の行程からは `EX_WID`）。
- 登録の順番: パーツごとに登録の通し番号を持ち（表の +0x3000）、群の操作はその順に行う。削除で空いた番号を後から使っても、登録の遅いパーツは後になる。
- 行程の終わり: 登録した行程（表の +0x3200、pid + 1）が終わったパーツは、パーツを使う所・登録する所で消す（行程の終わりを知らせる仕組みが無いので、ウィンドウの `窓終掃` と同じく遅れて消す。表示は触らない）。
- `cdsp_par`: `P_DISP` は消去状態か点滅状態のときだけ描き、`P_BLINK` は点滅状態でなければ表示 + 点滅にする（すでに点滅中なら何もしない）。`P_RDISP` は状態に関係なく描いて表示状態にし、点滅状態を解く。点滅状態が定義されているのはスイッチ（AS・MS・PA・PM）だけなので、他の型の `P_BLINK` は `P_DISP` と同じにする（登録の `atr` でも同じ）。
- 試験: `描試部群`・`描試部群二`（描試 360 → 365）。

## 定義データの取出し・設定（2026-12-12、#42）

- `cget_dat`・`cset_dat`: AS・MS の name、SB の fmt、WS・SS の items は、原文どおりポインタを取り出す・設定する。ポインタは表の +0x3400 にパーツごとに 8 B で持つ（【選択の記録】`cget_dat` も 8 B で入れる）。描くための文字は、登録と `cset_dat` のときに写した物を使う。原文でも、指している文字列を直接変えただけでは、`cset_dat` をするまで反映は保証されない。
- `cset_dat`
  - SB は、欄の数が今と違うか、今の値が新しい fmt に入らなければ `EX_PAR` とし、fmt は変えない（原文）。
  - WS・SS は、選んでいる番号が新しい項目の数を超えれば `EX_PAR` とし、items は変えない（【判断】）。
  - PA の onpat・offpat、PM の onpat（値で受ける）、VL の patnum は、0 でなくデータマネージャに登録されていなければ `EX_DNUM`。登録されていれば描き直す。
  - AS・MS の名が 15 字までなのは (c) として差を認めた（**後に 127 字まで**）。
- 試験: `描試部資`（描試 365 → 367）。

## 定常処理（2026-12-12、#42）

- `cidl_par`
  - **点滅**: 点滅状態で表示中のスイッチを 500 ms ごとに描き直し、名（AS・MS）か図形（PA・PM）を消した相と描いた相を交互に出す（【選択の記録】周期 500 ms）。
  - **ポインタの形**: `pos` が NULL でなければ、可能・許可・表示状態のパーツの上で形を変えて 1 を返す。形はボリュームのノブ（P_SBAR を含む）で縦か横の移動手、TB・XB の選択領域で移動手、他で選択指。パーツの外では変えずに 0。
  - **何もしない場合**: ウィンドウが入力受付状態でなければ何もしない。パネルは開いている間は入力受付状態とする（【判断】）。
  - **差として認めたこと**: メニューボタン・命令キーの押下は分からないので、押されていないとして扱う（(d)）。
- 試験: `描試部定常`（描試 367 → 369）。

## 現在値の設定（2026-12-12、#42）

- `cset_val`
  - **関数値**: 設定したワード数を返す（TB・XB は字数、スイッチ・セレクタ・NB は 1）。
  - **size ≦ 0・NULL**: 何も設定せず 0 を返す。TB・XB は空の文字列にする。
  - **TB・XB**: txsize を超える分は切り捨てる（以前は `EX_PAR`）。
  - **SB・VL**: 先頭から size 語だけ設定する（以前は全部の語が要った）。
  - **SS**: size が 2 なら、`value[1]` の行に現在値が見えるようにスクロールする。選んでいないときは `value[1]` を先頭の番号にする。
  - **MS・PM**: オンの状態を持たないので、現在値は 0 だけを受ける（【判断】）。
- 試験: `描試部値`（描試 369 → 371）。
- 見直し（#42）
  - **セレクタの番号**: WS・SS の現在値を原文どおり 1 起点にした。0 は選んでいない意味で、`P_NOSEL` のときだけ使える。`ccre_sel`・`ccre_scr`・`ccre_par`・`cget_val`・`cset_val` の受け渡しが対象で、中では 0 起点のまま持つ。
  - **MS・PM**: 現在値を使わないので、`cset_val` は何も変えずに 1 を返し、`cget_val` は常に 0 を返す。
  - **VL**: lo・hi・clo・chi の大小を問わない（原文「大小関係は特に意味はない」）。描画・押下・ノブの判定は向きを問わず位置を計算する。

## 選択領域の取出し・挿入と入力状態（2026-12-12、#42）

- **入力状態**（原文 3.3.1）
  - ボックス（TB・XB・NB）のうち入力状態のものはシステムに 0 か 1 つ。`部表 + 0xE8` にその ID を持つ。
  - ボックスの中の押下・キー入力（`cact_par`・`cexe_par`）、`cins_txt`、パネルの入力先の切り換え（`pact_pnl`・`psel_box`）で入力状態になる。それまで入力状態だったボックスは非入力状態にして描き直す。
  - 選択領域は 1 ピクセルの枠（ちらつき枠）で囲み、ヌル選択はカレット（縦線）。`cidl_par` は入力状態のボックスの枠とカレットを 500 ms ごとに消して描く。
  - 他のボックスが入力状態になると、前のボックスは入力を終えたときと同じくデフォルト選択に戻る（NB は値から字の列を作り直す）。
  - [タブ]・[改段落 / 改行] で入力を終えると非入力状態になり、選択領域はデフォルト選択（`P_APPEND`。XB は全体）に戻る。
  - 選択領域（白黒反転）とカレット（ヌル選択の位置の縦線）は、入力状態で可能状態・許可状態のボックスだけに描く。禁止状態のボックスは入力状態にならない。
- **数値ボックス**（原文 3.3.2.3）: TB と同じく選択領域のあるリプレースエディタにした。編集中の字の列を文字の置き場に持ち、書式は記録の +120 に移した。結果が数の形（先頭の `-` と桁数までの数字。空は 0）にならない入力は捨てる。入力を終えると値から字の列を作り直す。
- **`ccut_txt`**
  - TB・NB の選択領域の字数を返す。buff が足りなければ size − 1 字と TNULL を入れる。buff = NULL なら字数だけ返し、cut を見ない。
  - buff があって size ≦ 0 なら `EX_PAR`。XB（原文 3.3.2.2 で部分選択・トレー操作ができない）とボックスでない ID は `EX_PID`。
- **`cins_txt`**
  - pos は座標。pos が {0x8000, 0x8000} なら選択領域を置き換える（`apnl_men` の貼り込みもこれ）。挿入後の全体の字数を返す。
  - txsize − 1 字を超えた後ろは切り捨てる。pos がボックスの外なら `EX_PAR`（【判断】）。
  - NB は結果が数の形でなければ何もせず `EX_PAR`。XB は `EX_PID`。
- 関数による変更は、変更の印（`cact_par` の `P_CHANGE`）を変えない（【判断】）。
- 試験: `描試部文入`・`描試部文入二`（描試 371 → 374）と、`psel_box`・`cidl_par` の試験の追加。

