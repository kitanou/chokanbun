# BTRON3 OS 仕様編 3.6 データマネージャ

> 親Issue: [#42](https://github.com/kitanou/chokanbun/issues/42) / 基準: os_spec/shell/data.html（図 108〜110 は GIF の図版で、`DBOX_HDR`・`DTYP_INX`・`DNUM_INX` と `PAT_DATA`・`BMAP_DATA` の欄の並びは図から読んだ）
> 実装: `user/btron/data.mkn`。試験: `描試` の `描試二十二`（8 項目。子 `D` を含む）と `実試` の `DT箱試`（4 項目。ファイルのデータボックス）。

## 1. 概要

データボックスは、HMI やアプリが使う静的なデータ（ポインタ・パターン・文字列・パーツ定義・メニュー・パネルなど）を、(データタイプ ID, データ番号) の組で引ける形にまとめたもの。システムデータボックス（OS に 1 つ）とアプリのデータボックス（複数）があり、参照は開いた順、最後にシステムの順で探す。

データタイプ ID: PTR 1・PICT 2・PAT 3・BMAP 4・FIG 5・TEXT 6・PARTS 7・MENU 8・GMENU 9・PANEL 10・USER 64 以降。データ番号 0〜99 はシステム予約。

## 2. 関数（7/7）

| 関数 | 実装 | 誤り |
|---|---|---|
| `dopn_dat(lnk)` | `lnk` のファイルのレコード型 10（データボックス）を全て読んで項目を入れ、ファイル ID（> 0）を返す。NULL ならシステムデータボックスだけで 0 | `EX_ADR` `EX_DATA`（型 10 のレコードが無い）`EX_DFMT`（形の不正）、ファイル管理の `ER_*` はそのまま |
| `dcls_dat(fid)` | その fid の項目を外す。`fid` = 0 は自分の開いたボックスとローカル項目を全て外す（システムデータボックスは残る） | `EX_FD`（開いていない・負） |
| `dget_dtp(type, dnum, datap)` | 探す順の最初の項目の番地を `*datap`（8 B）へ | `EX_ADR` `EX_DNUM` `EX_PAR` |
| `dget_siz(addr)` | 項目のサイズ（登録したバイト数） | `EX_AKEY` |
| `dget_num(addr, type)` | データ番号を返し、`type` が NULL でなければタイプ ID も | `EX_ADR` `EX_AKEY` |
| `ddef_dat(type, dnum, ptr, size)` | システムデータボックスの項目の置き換え（全ての行程に効く） | `EX_ADR` `EX_DNUM` `EX_PAR` |
| `ddef_ldt(type, dnum, ptr, size)` | この行程のローカルデータ項目の登録（同じ番号は置き換え） | `EX_ADR` `EX_PAR` `EX_DFMT` |

`er.mkn` に `EX_DATA`(0x13)・`EX_DFMT`(0x14)・`EX_SDATA`(0x15)・`EX_FD`(0x16)・`EX_AKEY`(0x17) を足した（`EX_SDATA` は返らない。§3）。

## 3. 選んだ設計（原文に無い所）

- **表**: 共有画面の塊の 0x63F80000（+0 初期化済み、+4 次のファイル ID、+8 次の開き順。+0x100 から 48 B × 255 項目: type・dnum・本体の番地・サイズ・持ち主の行程・探す順・ファイル ID・置き場で使う長さ）。本体は 0x63F90000 からの 192 KiB に写す。表を使う前に、その行程に塊を張る（漢令 234。`DP画面取`）。
- **置き場**: 使っている項目の範囲を避けて先頭寄りに取るので、外した項目の分は再び使える。置き場が尽きる・255 項目を超えると `EX_NOSPC`（原文に無い誤り）。
- **探す順**（原文 3.6.1.3）: ローカルデータ項目 → 開いたデータボックス（開いた逆順）→ システムデータボックス。他の行程のローカル項目とボックスは見えない。同じボックスの中の同じ番号は先に入れた方。
- **プロセスの終了**（原文: 自動的にクローズ）: 持ち主の pid を `prc_sts` で引いて誤りなら、その項目を外す（探すとき・空きを探すときに外れる）。
- **システムデータボックス**: システムデータファイルは無いので、組込みの表として `PTR_DATA` の 0〜15（原文 3.6.2.2 の形: `W p_size`・`COLOR fgcol`・`COLOR bgcol`・`PNT hotpt`・`data[96]`・`mask[96]` の 208 B。24 × 24 の矢印で、2.6 の標準ポインタと同じ画像）を初めて使うときに作る。どの項目を置くかは実装依存。`EX_SDATA`（システムデータファイルが無い）は返らない。
- **ファイルのデータボックス**: `DBOX_HDR`（`ntyp`・`ixsize`）・`DTYP_INX`（`npos`・`typ`・`attr`・`nd`）・`DNUM_INX`（`id`・`pos`・`size`。20 B）を解く。インデックス部が 16 B 未満・32 KiB 超・レコードからはみ出す、索引がインデックス部からはみ出す、`typ` ≦ 0、データ番号が負、本体がレコードからはみ出すときは `EX_DFMT`（開きかけた項目は外す）。プレロード（`attr` の L）は区別せず、開いたときに全て読む。
- **PAT_DATA・BMAP_DATA・PICT_DATA**（原文の図 109・110。PICT_DATA は図形ビットマップイメージと同じ構造）: オフセット（W）を実ポインタにした本実装の `PAT`・`C_BMP` の形（ポインタは 8 B）を本体の前に作り、その番地を項目の番地とする。`dget_siz` は登録したサイズ。
  - PAT kind 0: `W kind`・`W hsize`・`W vsize`・`W fgcol`・`W bgcol`・`W off_mask` → spat（`H hsize`・`H vsize`・`fgcol`・`bgcol`・`mask*`）。
  - PAT kind 1: `W kind`・`H hsize`・`H vsize`・`W off_mask`・`W off_bmap`、その先の `W planes`・`H pixbits`・`H rowbytes`・`RECT bounds`・`W off_base[planes]` → mpat（`mask*`・`BMP*`）。`off_mask` = 0 は NULL。
  - BMAP・PICT: `W compac`・`W planes`・`W pixbits`・`W rowbytes`・`RECT bounds`・`W off_base[planes]` → `C_BMP`。
  - kind が 0・1 以外、オフセットが本体からはみ出す、planes が 1〜28 でないものは `EX_DFMT`。形の検査は登録・読み込みのときにするので、`dget_dtp` は `EX_DFMT` を返さない。システムデータボックスに PAT・BMAP の項目が無いので、`ddef_dat` の `EX_DFMT` は起きない。
- `ptr` と `datap` と `type` の番地は作業領域の窓内を検査（`EX_ADR`）。`type` ≦ 0・`dnum` < 0・`size` ≦ 0 は `EX_PAR`（`PTR_DATA` の 0 番が原文にあるので `dnum` = 0 は認める）。
- 返った番地は共有メモリなので書き換えない（原文どおり）。

## 4. 利用側

- `copn_par(wid, dnum, pos)`: `PARTS_DATA` の dnum 番（`ccre_par` の PARTS と同じ 32 B 以上、SB は 40 B）から登録する。`pos` が NULL でなければ長方形の左上をそこへ動かす。無ければ `EX_DNUM`、32 B 未満は `EX_DFMT`。
- `mopn_men`・`mopn_gmn`・`popn_pnl`・`pact_err` は **まだ `EX_DNUM`**。`MENU_DATA`・`GMENU_DATA`・`PANEL_DATA` の中身の形式は各マネージャの節で決まり、3.6 の範囲外。

## 5. 未対応

- システムデータファイル（固定のパスのファイル）からの読み込み。システムデータボックスは組込みの `PTR_DATA` 0〜15 だけ（`PICT_DATA`・`PAT_DATA` などの標準項目は無い）。
- 同じファイルを複数の行程が開いたときの本体の共用（行程ごとに写す）。
