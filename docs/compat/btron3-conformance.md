# BTRON3 仕様書 Ver. 3.20.00 適合性マトリクス

> 親Issue: [#42 BTRON3仕様書 Ver. 3.20.00 への完全準拠](https://github.com/kitanou/chokanbun/issues/42)
> 基準仕様: https://www.chokanji.com/developer/doc/btron3/index.html
> 作成: Phase 0（棚卸し）。**章・節の一覧化、全 API の抽出（495 関数）、共有データ編の節別抽出（68 節）、実装・試験との機械的な照合が完了**（[関数別](btron3-matrix.md)・[共有データ節別](btron3-shared-data-sections.md)。`tools/spec_matrix.py` が原文から生成）。更新: 2026-10-17。

## 重要な注意

- 本書は **適合を主張しない**。「完全準拠」は、対象項目すべてが「適合確認済み」で未解決の非適合がない状態を指す（#42）。
- **2026-10-18 に原文を文字化けなしで直接読んだ**（[btron3-spec-verification.md](btron3-spec-verification.md)）。第2編 第1章 1.1〜1.4・1.6・1.9・1.10 と第1編 第1・2章の「要確認」の多くが確定し、特に **1.6 のモデルが実装と大きく食い違う**ことが分かった。下の各表の「状態」は、この食い違いを反映するまで暫定。
- 第2編 第1章（カーネル）は [btron3-os.md](btron3-os.md) で照合済み（以前の読みは文字化けによる。上記の確認で更新する）。第2章・第3章を含む OS 仕様編の全 495 関数は [btron3-matrix.md](btron3-matrix.md) で照合済み（2026-11-25 時点で実装 495・試験が呼ぶもの 482。名前の棚卸しは [btron3-api-inventory.md](btron3-api-inventory.md)）。共有データ編は [btron3-shared-data.md](btron3-shared-data.md) に要約済み（原文の文字化けで要確認事項が多い）。「関連する既存実装」欄は照合の出発点であり、適合の根拠ではない。
- 既存設計（篇藏・漢令・漢殻・POSIX・AArch64 と独自 CPU 構想）との境界と、衝突する箇所の移行手順は [btron3-integration.md](btron3-integration.md)（#42 Phase 4）。漢令・ISA は適合の対象にしない。
- 仕様書本文は転載しない。要求は独自の言い回しで要約し、参照箇所（章・節・URL アンカー）を記す。
- `ER_*` の API 別対応と、試験が参照していない 5 名は [`ER_*` 網羅表](btron3-error-coverage.md) にまとめた。
- B-right/V の補足・拡張は本書の対象外。別表 [btron3-bright-v.md](btron3-bright-v.md) で管理する。

## 状態の定義

| 状態 | 意味 |
|---|---|
| 未調査 | 要求と既存実装をまだ照合していない |
| 未実装 | 要求を把握したが実装がない |
| 部分適合 | 一部の条件のみ満たす |
| 実装済・未検証 | 実装はあるが適合試験が不足 |
| 実装済・検証済 | 実装と試験があり、正常・異常・境界を試験で確かめた。ただし [btron3-test-plan.md](btron3-test-plan.md) §3 の全基準（特に基準 6 の独立性）を台帳で確かめていない |
| 適合確認済 | 要求・実装・試験結果を照合済み。§3 の基準 1〜8 をすべて満たすことを [btron3-ledger.md](btron3-ledger.md)（台帳）に記録した |
| 非適合／未対応 | 意図的な相違または未対応（理由を記録） |

## 既存実装の概観（照合の出発点）

| 領域 | 場所 | 現況の要点 |
|---|---|---|
| 行程（生成・待機・終了） | `kernel/proc/` | 行程数 8、`生行程`/`待行程`/`終行程`。BTRON3 のプロセス／タスクとの対応は未整理 |
| 文件（VFS／RAMFS） | `kernel/vfs/` | 柄表・開表、典籍は最大 8 件。篇藏は設計のみ（`docs/design-pianfs.md`） |
| 入力 | UART 受信 + 漢令 `読込`、1.7 イベント管理（漢令 192〜211） | キーボード・ポインティングデバイスは核内の模型（押下状態・自動リピート・PD 位置）。UART とは独立 |
| 装置（デバイス） | 核内の模型デバイス 5 ユニット（`rda`/`rom`/`con`/`prn`/`mem`）と、QEMU に virtio-blk を付けたときの `vda`+ 1.8 デバイス管理（漢令 212〜220） | 器表・器類表・属性データ・路を核内に持つ。実機（ディスク・コンソール・印刷）は繋がず、板は核内の緩。UART/タイマー/GIC は個別実装のまま |
| メモリ | 頁池 16 MiB、デマンドページング + 1.5 メモリ管理（漢令 120〜122、塊表・共有塊・`malloc` 族） | 行程間で共有する塊の写像・DELEXIT の自動解放まで実装済（[詳細](btron3-os.md)） |
| システム（版・構成情報・例外） | 1.10 システム管理（漢令 179 版取・180 構取・181 例外定義・182 例外復帰） | `T_VER` と構成情報（項目名は実装依存）を核内で組み立てて返す。`def_exc`/`ret_exc` は EL0 の同期例外ハンドラへ配送する |
| 時計 | 汎用タイマー | 時計管理 API とは未照合 |
| 表示・GUI | なし | 描画・ウィンドウ等は未着手 |
| メッセージ／名前／同期通信 | なし | 未着手 |

## 第1編 共有データ（`shared_data/`）

| § | 項目 | 参照 | 関連する既存実装 | 差分 | 試験方法 | 状態 |
|---|---|---|---|---|---|---|
| 1 | 基本データタイプ | data_type.html | `user/btron/types.mkn`・`er.mkn` | 全項目を照合（[詳細](btron3-shared-data.md)） | 型幅・符号・順序の単体試験 | 実装済・試験済（`識試`。浮動小数点は意図的な非適合）。「適合確認済」への格上げは未判定 |
| 2.1 | TRON 標準コードの概要（多国語、文字セット、書体セット） | tron_code.html#aat | `user/btron/tcode.mkn` | 原文を iso-2022-jp で読み直して確定（[詳細](btron3-shared-data.md)） | — | 部分適合（符号領域の分類） |
| 2.2 | 既存コード体系との関連（JIS X 0201 / 0208） | tron_code.html#aax | `user/btron/tconv.mkn`・`jis0208.mkn`・`tools/gen-jis0208.py` | A ゾーンは JIS X 0208 と同位置（[詳細](btron3-shared-data.md)） | 変換表の往復試験 | 部分適合（JIS X 0208↔Unicode の 6,877 字。JIS X 0201 の 1 バイト系は日本語では使わない規定） |
| 2.3 | TRON 標準文字コード | tron_code.html#aba | `tcode.mkn`・`tconv.mkn` | 構造は確定。B〜D ゾーンの文字割当は出典なし（[詳細](btron3-shared-data.md)） | テストベクトル | 部分適合（A ゾーンのみ。B〜D は未対応） |
| 3.1–3.2 | TAD 概要 | tad1.html#abj | `user/btron/tad.mkn` | 原文確認済（[詳細](btron3-shared-data.md)） | — | 部分適合（セグメントの枠） |
| 3.3 | TAD データ構成の概要（文章／図形／画像／構造定義） | tad1.html#abn | `tad.mkn` | 固定長・可変長・ラージを図 3 で確認（[詳細](btron3-shared-data.md)） | — | 実装済・試験済（枠の読み書き） |
| 3.4 | TAD データ構成の詳細（管理情報、文章・図形・画像・階層・機能付加・指定付加セグメント） | tad1.html#aby | `tad.mkn` | 管理情報・文章／図形の開始終了・画像（図 10）・仮身・機能／指定付箋を実装。設定付箋は形式が見当たらず未確認（[詳細](btron3-shared-data.md)） | 読み書きの往復試験 | 部分適合 |
| 3.5 | 文章付加セグメント（ページ割付け、行書式、文字、文字割付け、修飾、変数参照、メモ、アプリ指定） | tad2.html#ack | `tad.mkn` | 付箋の枠と用紙・マージン指定、サブ ID ごとの LEN の検査のみ（[詳細](btron3-shared-data.md)） | セグメント別試験 | 部分適合（本体の欄は未実装） |
| 3.6 | 図形描画セグメント（要素、データ定義、グループ、マクロ、修飾、ページ割付け、メモ、アプリ指定） | tad3.html#aec | `tad.mkn` | 付箋の枠、LEN の検査、長方形セグメント、線属性のみ（[詳細](btron3-shared-data.md)） | セグメント別試験 | 部分適合（長方形以外の要素・データ定義・修飾は未実装） |
| 付録A | TAD セグメント一覧 | tad3.html#aet | `tad.mkn`（ID の定数） | ID 一覧を実装。0xA3 は付録の TS_TUB を採用（[詳細](btron3-shared-data.md)） | 網羅表 | 実装済・試験済（ID） |
| 付録B | 準 TAD 規格 | tad3.html#aev | なし | 未照合（[詳細](btron3-shared-data.md)） | — | 未実装 |
| 4.1–4.2 | フロッピーディスク形式: ファイルシステム構成 | fd_format.html#afa | RAMFS（形式は無関係） | 未照合（[詳細](btron3-shared-data.md)） | イメージ読み書き | 未実装 |
| 4.3 | フロッピーディスク形式: ファイル構成（ヘッダ、フラグメント、レコードインデックス等） | fd_format.html#afn | 同上 | 未照合（[詳細](btron3-shared-data.md)） | 同上 | 未実装 |
| 付録A–B | 標準フロッピーディスク形式 ほか | fd_format.html#agh | なし | 未照合（[詳細](btron3-shared-data.md)） | — | 未実装 |

共有データ編の要求の要約は [btron3-shared-data.md](btron3-shared-data.md)。原文取得の文字化けにより、符号表・TAD の ID／フィールド配置は**要確認**。

**確認済み（2026-11-05）**: 共有データ編の目次は第1〜4章（付録を含む）で、実身／仮身・データボックス・フォント・辞書・実行プログラムを扱う独立の章は無い（OS 仕様編 3.6・3.8・3.9 と TAD の実身レコード種別に現れる）。図（gif）と崩れた表の一部は今も直接確認が要る。

## 第2編 OS仕様（`os_spec/`）

### 第1章 カーネル

| § | 項目 | 参照 | 関連する既存実装 | 状態 |
|---|---|---|---|---|
| 1.1 | プロセス／タスク管理（状態、優先度、スケジューリング、ユーザー情報、生成、定数、システムコール） | kernel/proc.html | `kernel/proc/`、`user/btron/proc.mkn`・`msg.mkn`（漢令 68〜72 ほか） | **適合確認済**（16 関数すべて。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.2 | メッセージ管理（メッセージ、ハンドラ、システムコール） | kernel/message.html | `kernel/proc/msg.mkn`、`kernel/proc/msgh.mkn`、`user/btron/msg.mkn`（漢令 80〜85、183・184） | **適合確認済**（8 関数。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.3 | プロセス／タスク同期通信管理 | kernel/taskcomm.html | `kernel/proc/sync.mkn`、`kernel/proc/sync2.mkn`、`user/btron/sync.mkn`（漢令 96〜111・115〜117） | **適合確認済**（19 関数。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.4 | グローバル名管理 | kernel/gname.html | `kernel/proc/gname.mkn`、`user/btron/gname.mkn` | **適合確認済**（3 関数。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.5 | メモリ管理（概要、定数、システムコール、ライブラリ） | kernel/memory.html | 頁池・MMU、`user/btron/mem.mkn`（漢令 120〜122） | **適合確認済**（19 関数。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.6 | ファイル管理（構成、構造、アクセス制御、操作、詳細情報、システムコール） | kernel/file.html | `kernel/vfs/`、篇藏設計 | **適合確認済**（41 関数中 37。残りの 4 関数〈wri_rec・ins_rec・del_rec・trc_rec〉は、写像中の ER_BUSY が原文より広いこと。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.7 | イベント管理（イベント、キーボード、ポインティングデバイス） | kernel/event.html | `kernel/proc/evt.mkn`、`user/btron/evt.mkn`（漢令 192〜211） | **適合確認済**（20 関数すべて。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.8 | デバイス管理 | kernel/device.html | `kernel/proc/dev.mkn`、`user/btron/dev.mkn`（漢令 212〜220） | **適合確認済**（9 関数中 8。`sus_dev` は電源管理が無く未確認。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.9 | 時計管理 | kernel/clk.html | `user/btron/clk.mkn`（漢令 176〜178、PL031 RTC） | **適合確認済**（4 関数。[台帳](btron3-ledger.md)、[詳細](btron3-os.md)） |
| 1.10 | システム管理 | kernel/system.html | `kernel/proc/sys.mkn`、`kernel/proc/exc.mkn`、`user/btron/sys.mkn`、`user/btron/exc.mkn`（漢令 179〜182。`get_ver`/`get_cnf`/`def_exc`/`ret_exc`） | `ret_exc`・`get_ver`・`get_cnf` は**適合確認済**（[台帳](btron3-ledger.md)）、`def_exc` は実装済・検証済（`系試` 39 項目・`例試` 18 項目。例外は同期例外の upcall のみ、[詳細](btron3-os.md)） |

### 第2章 ディスプレイプリミティブ

API 一覧: [btron3-api-inventory.md](btron3-api-inventory.md)（2.3: 37、2.4: 42、2.5: 20、2.6: 6 関数）。要求と関数ごとの状態は [btron3-dp.md](btron3-dp.md)。汎用メモリ描画環境と点・長方形・枠・転送まで実装。2.5 は 18 関数（自作の 8×8 ASCII フォント）。`描試` は 87 項目（ウィンドウマネージャ・描画の切り抜きを含む）。

| § | 項目 | 参照 | 状態 |
|---|---|---|---|
| 2.1 | 概要 | dp/intro.html | 調査済（[btron3-dp.md](btron3-dp.md)） |
| 2.2 | 基本概念（座標、ビットマップ、ブラシ、描画環境） | dp/basic_concept.html | 調査済・部分実装（汎用メモリ描画環境のみ。[btron3-dp.md](btron3-dp.md)） |
| 2.3 | 基本関数（描画環境、カラーマップ、座標変換） | dp/basic_func.html | 部分適合（37 関数中 36 が**適合確認済**、`gopn_mem` は差を認めて確認済（複数プレーンを作らない）。[台帳](btron3-ledger.md)） |
| 2.4 | 図形描画関数（線、矩形、多角形、円、弧、曲線、塗り、ビットマップ、クリップ） | dp/figure_func.html | 部分適合（42 関数中 42 が**適合確認済**。ビットマップの拡大縮小とマスクと圧縮が未対応。[台帳](btron3-ledger.md)） |
| 2.5 | 文字（列）描画関数 | dp/character_func.html | 一部（20 関数中 5 が**適合確認済**。残りは文字間隔（CGAP）・縦書き・設定したフォントの大きさ・全角の字形・言語指定コードの切り替え・ベースラインが未対応。[台帳](btron3-ledger.md)、[btron3-dp.md](btron3-dp.md)） |
| 2.6 | ポインタ制御関数、標準ポインタ形状 | dp/pointer_func.html | **適合確認済**（6 関数すべて。`ptr.mkn` と `dp.mkn` の `gfls_dev` での重ね描き。試験 `描試二十六` と screendump。[台帳](btron3-ledger.md)、[詳細](btron3-ptr.md)） |

### 第3章 外殻（シェル。HMI・統合情報環境）

API 一覧: [btron3-api-inventory.md](btron3-api-inventory.md)。関数別の実装・試験の対応は [btron3-matrix.md](btron3-matrix.md)（第3章は 11 節・約 307 関数）。

| § | 項目 | 参照 | 状態 |
|---|---|---|---|
| 3.1 | ウィンドウマネージャ | shell/window.html | 35 関数が**適合確認済**（`wget_dat`・`wset_dat`・`wchg_dck`・`wget_org`・`wset_org`・`wget_wrk`・`wset_wrk`・`wchk_dsp`・`wget_drg`・`wend_drg`・`wget_act`・`wrsp_evt`・`wreq_dsp`・`wwai_rsp`・`wugt_evt`・`wpas_evt`・`wchk_dck`・`wlst_wnd`・`wfnd_wnd`・`wswi_wnd`・`wget_gid`・`wopn_iwd`・`wget_inf`・`wset_inf`・`wsnd_evt`・`wcls_wnd`・`wget_sts`・`wera_wnd`・`wget_tit`・`wset_tit`・`wget_evt`・`wdef_fep`・`wopn_pwd`・`wchg_dsp`・`wget_bar`。[台帳](btron3-ledger.md)。残り 16 関数（すべて差を認めた）は [btron3-window.md](btron3-window.md) 末尾の理由で未確認）。一部（49/51 関数。内部ウィンドウ `wopn_iwd`・パネルウィンドウ `wopn_pwd` は ID 17〜32 の別表（存在の記録だけ）。表示管理メニュー `wget_dmn`・`wexe_dmn` は `wndx.mkn`（項目名は独自設計）。枠の描画・前後・入力受付・移動・位置検索・属性・再表示・イベント・変形とドラッグ・ハンドル・描画の切り抜き。`描試` 87 項目。再表示要求イベント（`EV_REQUEST`）を含む。スクロールバーは 3.3 の P_SBAR のボリューム。パネル・内部ウィンドウ・全面モードは未対応。[btron3-window.md](btron3-window.md)） |
| 3.2 | メニューマネージャ（標準／汎用メニュー） | shell/menu.html | 9 関数が**適合確認済**（`mdel_men`・`mget_itm`・`mset_itm`・`mfnd_key`・`mdel_gmn`・`mchg_gat`・`msel_gmn`・`mchg_dtm`・`mcre_gmn`。[台帳](btron3-ledger.md)。残りの 6 関数は差を認めて確認済（△）で、未確認の関数は無い）。15/15 関数（標準メニュー 10・汎用メニュー 5。`mopn_men`・`mopn_gmn` はデータマネージャが無く常に `EX_DNUM`。`描試` 16 項目。[btron3-menu.md](btron3-menu.md)） |
| 3.3 | パーツマネージャ（11 種のパーツ） | shell/parts.html | 16 関数が**適合確認済**（`cdel_par`・`cget_sts`・`cget_pos`・`cchg_par`・`cchk_par`・`cset_pos`・`cget_val`・`cdel_pwd`・`cdsp_pwd`・`cfnd_par`・`cchg_pwd`・`cdsp_par`・`cget_dat`・`cset_val`・`ccut_txt`・`cins_txt`。[台帳](btron3-ledger.md)。残り 16 関数は [btron3-parts.md](btron3-parts.md) 末尾の理由で未確認）。33/33 関数（11 種すべて。`copn_par` はデータマネージャが無いので常に `EX_DNUM`、ピクトグラムの絵は未描画。`user/btron/parts.mkn`、`描試` 31 項目。[btron3-parts.md](btron3-parts.md)） |
| 3.4 | パネルマネージャ | shell/panel.html | 8 関数が**適合確認済**（`pget_itm`・`psel_box`・`pget_gid`・`pact_msg`・`pdel_pnl`・`pdsp_msg`・`pact_pnl`・`pset_itm`。[台帳](btron3-ledger.md)）: 12/12 関数。残りの 4 関数（`pcre_pnl`・`popn_pnl`・`pact_err`・`pdsp_tim`）は差を認めて確認済（△）で、未確認の関数は無い（[btron3-panel.md](btron3-panel.md) §8） |
| 3.5 | トレーマネージャ | shell/tray.html | 10 関数が**適合確認済**（[台帳](btron3-ledger.md)）: `tray.mkn` で 10/10 関数。トレーは全行程で 1 つ（利用者が 1 人）、TAD の中身は検査しない（原文: マネージャは中身を関知しない）。試験 `描試二十三`。[詳細](btron3-tray.md) |
| 3.6 | データマネージャ（データボックス、標準データ形式） | shell/data.html | 7 関数が**適合確認済**（[台帳](btron3-ledger.md)）: `data.mkn` で 7/7 関数。ファイルのデータボックス・探す順・行程ごとのローカル項目・終了時のクローズ・PAT_DATA と BMAP_DATA の変換。システムデータボックスは組込みの `PTR_DATA` 0〜15。試験 `描試二十二`・`実試` の `DT箱試`。[詳細](btron3-data.md) |
| 3.7 | テキスト入力プリミティブ | shell/tip.html | 7 関数が**適合確認済**（[台帳](btron3-ledger.md)。`iput_str` は変換モードが無く正常系が未確認）: `tip.mkn` で 8/8 関数。直接モードだけで、かな漢字変換・ローマ字かな変換は無く、変換モードは原文が認める `EX_NOSPT`。ポートはプロセス単位で終了時に削除、カレットは山形。試験 `描試二十四`。[詳細](btron3-tip.md) |
| 3.8 | 実身／仮身マネージャ（実身／仮身の移動・複写、起動、メニュー管理） | shell/omgr.html | 44 関数が**適合確認済**（`oget_men`・`oget_vmn`・`ocls_wnd`・`oatt_vob`・`oput_dat`・`oprc_dev`・`ofmt_vob`・`osta_prc`・`oexe_apg`・`b_odup_vob`・`oreg_vob`・`odra_vob`・`onew_obj`・`ochg_nam`・`ochg_rel`・`oget_vob`・`ochg_env`・`oget_env`・`oset_sea`・`oget_sea`・`omov_vob`・`ochg_sts`・`ochg_chs`・`odel_vob`・`achg_bgc`・`oupd_fil`・`ofnd_apg`・`oreg_apg`・`odel_apg`・`oset_tmf`・`oend_req`・`odsk_inf`・`ocre_obj`・`ocre_chd`・`ochg_col`・`odel_obj`・`odet_vob`・`odet_fls`・`ofdt_fls`・`oatt_fls`・`ofat_fls`・`ocnv_vob`・`oget_fsn`・`oput_fsn`。[台帳](btron3-ledger.md)。残りの 16 関数は差を認めて確認済（△）で、未確認の関数は無い）。部分適合（登録簿 V1a・実身の操作 V1b・続柄 V2・接続と虚身 V3・アプリ管理 V4a・起動と実行プロトコル V4b-1・実行機能付箋 V4b-2・漢殻の命令 V5。表示・操作 UI は未実装） |
| 3.9 | フォントマネージャ（標準フォントデータ形式） | shell/font_mgr.html | 14 関数が**適合確認済**（[台帳](btron3-ledger.md)）: `font.mkn` で 14/14 関数。メモリとファイルのフォント、固定イメージサイズのドット形式と 3 種の文字幅等データ、原文の順のフォント選択。アウトライン・可変イメージは `EX_FTFMT`。試験 `描試二十五`・`実試` の `FNT録試`。[詳細](btron3-font.md) |
| 3.10 | TCP/IP マネージャ | shell/tcpip.html | 10 関数が**適合確認済**（遠隔のホストに関わらない `so_start`・`so_read`・`so_write`・`so_shutdown`・`so_getpeername`・`so_gethostname`・`so_close`・`so_sethostname`・`so_gethostbyname`・`so_gethostbyaddr`。[台帳](btron3-ledger.md)）。網の装置が無くループバックだけなので、残り 18 関数は差を認めて確認済（[btron3-tcpip.md](btron3-tcpip.md) 末尾）。部分適合: `tcpip.mkn` で 28/28 関数（行程内ループバックだけ。待たない。試験 `描試二十八`。[詳細](btron3-tcpip.md)） |
| 3.11 | 印刷マネージャ（スプール、プリンタ管理） | shell/printmgr.html | 5 関数が**適合確認済**（`rset_cnf`・`rget_cnf`・`rlst_prn`・`rget_ent`・`rcan_ent`。[台帳](btron3-ledger.md)）: `prn.mkn` で 9/9 関数。登録表とスプールの管理だけで、印刷・プレビュー・割付け・利用者との対話は無い（残り 4 関数は未確認）。試験 `描試二十七`。[詳細](btron3-prn.md) |

**注**: 第3.8 節の「アプリケーション」は原文の日本語タイトルが取得時に判読できなかった。実身／仮身／虚身・付箋の規定位置は原文確認のうえ確定する（取得した英語訳は機械的な当て字である）。

## 進捗の集計（2026-11-05。関数別は [btron3-matrix.md](btron3-matrix.md)）

原文の【形式】から抽出した OS 仕様編の関数は **495**（第1章 143、第2章 105、第3章 247。第2章・第3章は棚卸しの数と一致し、第1章はメモリ管理のライブラリ関数を含む）。そのうち互換層に実装があるもの（名前での機械判定）と、試験プログラムが呼んでいるもの:

| 区分 | 関数 | 実装あり | 実装あり＋試験が呼ぶ |
|---|---|---|---|
| 第1章 カーネル（1.1〜1.10） | 143 | 143 | 137 |
| 第2章 描画（2.3〜2.6） | 105 | 105 | 103 |
| 第3章 シェル（3.1〜3.11） | 247 | 247 | 242 |

未実装の関数は 0（全 495 関数に実装がある）。ただし**仮の設計の関数がある**（`otad_vob` は開いた仮身の中身を含まない、`apnl_men` はキーメニューだけ（C・Z・V・X）、メニューの項目名、全面モード、内部・パネルウィンドウ、表示管理メニュー。一覧と Phase 2・3 の照合記録は [btron3-phase23.md](btron3-phase23.md)。照合で見つけた食い違い（3.3 `ccre_*` の引数、3.9 `FT_*` の値）は修正済み。

| **合計** | **495** | **495** | **482** |

共有データ編は 68 節（[btron3-shared-data-sections.md](btron3-shared-data-sections.md)）: 差を認めて確認済 1（3.5.2。[共有データ編の台帳](btron3-shared-ledger.md)）、実装済・未検証 4、部分適合 44、未実装 19（Phase 1 の記録は [btron3-phase1.md](btron3-phase1.md)）。**適合確認済みは第2編 第1章の 133 関数と第2章の 84 関数（2.3 の 35、2.4 の 37、2.5 の 5、2.6 の 6）だけ**（[台帳](btron3-ledger.md)。関数ごとの機械判定は「名前の有無」であり、仕様どおりかは台帳で確かめる）。

- 節単位の状態は最も低い API に引きずられるため、実質の進捗は第1章の API 単位表（[btron3-os.md](btron3-os.md)）で見る。
- **適合確認済は 391 関数**（3.8 の 44 関数、3.1 の 35 関数、3.10 の 10 関数、3.3 の 16 関数、3.2 の 9 関数、3.4 の 8 関数、3.11 の 5 関数、3.9 の 14 関数、3.5 の 10 関数、3.6 の 7 関数、3.7 の 7 関数、2.3 の 36 関数、2.4 の 42 関数、2.5 の 5 関数、2.6 の 6 関数、1.1 の 16 関数、1.6 の 37 関数、1.2 の 8 関数、1.3 の 19 関数、1.5 の 19 関数、1.7 の 20 関数、1.8 の 8 関数、1.4 の 3 関数、1.9 の 4 関数、1.10 の `ret_exc`・`get_ver`・`get_cnf`。[台帳](btron3-ledger.md)）。合否基準と既存試験の対応は [btron3-test-plan.md](btron3-test-plan.md)（互換層の QEMU 試験 17 種・849 項目（1.1 副タスクの `副試` 21 項目、1.5 メモリの `貯試` 57 項目、1.7 イベントの `件試` 82 項目、1.8 デバイスの `設試` 107 項目、1.10 システムの `系試` 39 項目と `例試` 18 項目、1.2 メッセージハンドラの `信手試` 28 項目、1.3 同期の `ER_MINTR` 回帰の `同試` 37 項目と `緩試` 48 項目を含む）を規範項目に紐付け済み）。
- **差を認めて確認済は 104 関数**（原文との差を [台帳](btron3-ledger.md) の【差を認めた】に記して認めたもの。3.10 の 18、3.3 の 17、3.1 の 16、3.8 の 16、2.5 の 15、3.2 の 6、1.6 の 4、3.11 の 4、3.4 の 4、1.8・1.10・2.3・3.7 の各 1。× の関数は無い（2026-12-12）。基準と扱いは [btron3-test-plan.md](btron3-test-plan.md) §3、仕分けは [btron3-remaining.md](btron3-remaining.md)）。
- 1.6 は篇藏 F0〜F3 と録層 B5（作成・削除・開閉・状態・レコード操作・ロック・属性・アクセス制御・パスワード・SYS の像ファイルと `cre_prc` の LINK 版。`gen_fil`・`fnd_lnk` ほか M3 のリンク系、接続系の `syn_fls`/`chg_fls`/`chg_fsm` を含む）まで実装済み。B6（写像・永続化）が次。

## 次の作業（Phase 0 の残り）

1. 原文の各ページを直接確認し、章立てを節・項レベルまで確定する（文字化けしたタイトルを含む）。
2. 共有データ編の取りこぼし有無の確認（上記「未確認事項」）。
3. 第2章・第3章の要求を抽出し、`btron3-os.md` に要約と参照箇所を記録する（API 名は [btron3-api-inventory.md](btron3-api-inventory.md) に済み）。
4. 共有データ編を `btron3-shared-data.md` に要約し、既存実装との差分と試験方法を埋める。
5. 重複を確認のうえ、機能別の子Issueを作成する。
6. `btron3-bright-v.md`（作成済み。[btron3-bright-v.md](btron3-bright-v.md)）と `btron3-test-plan.md`（作成済み）。
