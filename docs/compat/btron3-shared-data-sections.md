# BTRON3 共有データ編 節別マトリクス（生成物）

> 親Issue: [#42](https://github.com/kitanou/chokanbun/issues/42)。`python3 tools/spec_matrix.py shared <作業ディレクトリ>` で生成（原文の取得は `fetch`）。
> 原文の本文は転載せず、節番号・表題・`#define` 名・構造体名だけを記録する。要求の要約は [btron3-shared-data.md](btron3-shared-data.md)。

- 状態の判定は、[共有データ編の台帳](btron3-shared-ledger.md)にその節の行があり、すべて確認済ならその状態（適合確認済・差を認めて確認済）。無ければ `tools/spec_matrix.py` の `SHARED_STATUS`（節番号の前置きで割り当てる。人が決める）。
- 節の数: 68（実装済・未検証 4、差を認めて確認済 1、未実装 19、部分適合 44）。
- 実装の列は `user/btron/` の関連ファイル。節の中の個々の欄・セグメントの配置は、`tad.mkn` が解釈していないものを含む。

| 編章 | 節 | 表題 | `#define` 名 | 構造体名 | 関連する実装 | 状態 |
|---|---|---|---|---|---|---|
| data_type | 1 | 基本データタイプ | `CONST` `LOCAL` `EXPORT` `IMPORT` `VOID` `TNULL` …(11) | `Bool` `ErrCode` `SIZE` `PNT` `RECT` `LINK` | types.mkn・er.mkn | 実装済・未検証 |
| tron_code | 2.1 | TRON 仕様コードの概要 | — | — | tcode.mkn | 部分適合 |
| tron_code | 2.1.1 | 多国語対応 | — | — | tcode.mkn | 部分適合 |
| tron_code | 2.1.2 | 文字セット | — | — | tcode.mkn | 部分適合 |
| tron_code | 2.1.3 | 書体セット | — | — | tcode.mkn | 部分適合 |
| tron_code | 2.2 | 既存のコード体系との関連 | — | — | tconv.mkn・jis0208.mkn | 実装済・未検証 |
| tron_code | 2.2.1 | JIS X 0201 | — | — | tconv.mkn・jis0208.mkn | 実装済・未検証 |
| tron_code | 2.2.2 | JIS X 0208 | — | — | tconv.mkn・jis0208.mkn | 実装済・未検証 |
| tron_code | 2.3 | TRON仕様日本文字コード | — | — | tcode.mkn・tconv.mkn | 部分適合 |
| tron_code | 2.3.1 | 概要 | — | — | tcode.mkn・tconv.mkn | 部分適合 |
| tron_code | 2.3.2 | TRON 仕様日本文字コード | — | — | tcode.mkn・tconv.mkn | 部分適合 |
| tron_code | 2.3.3 | TRON 仕様日本文字コード説明 | — | — | tcode.mkn・tconv.mkn | 部分適合 |
| tron_code | 2.3.4 | その他 | — | — | tcode.mkn・tconv.mkn | 部分適合 |
| tad1 | 3.1 | はじめに | — | — | tad.mkn | 部分適合 |
| tad1 | 3.2 | TAD 実身構成 | — | — | tad.mkn | 部分適合 |
| tad1 | 3.2.1 | 概要 | — | — | tad.mkn | 部分適合 |
| tad1 | 3.2.2 | 実身レコード構成 | — | — | tad.mkn | 部分適合 |
| tad1 | 3.3 | TAD データ構成の概要 | — | — | なし | 未実装 |
| tad1 | 3.3.1 | TAD データ構成 | — | — | tad.mkn | 部分適合 |
| tad1 | 3.3.2 | 文章データと図形データ | — | — | tad.mkn | 部分適合 |
| tad1 | 3.3.3 | 画像データ | — | — | tad.mkn | 部分適合 |
| tad1 | 3.3.4 | TAD データの構造定義 | — | — | なし | 未実装 |
| tad1 | 3.4 | TAD データ構成の詳細 | — | — | なし | 未実装 |
| tad1 | 3.4.1 | 概要 | — | `PNT` `RECT` | tad.mkn | 部分適合 |
| tad1 | 3.4.2 | 管理情報セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.3 | 文章開始 / 終了セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.4 | 図形開始/終了セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.5 | 画像セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.6 | 仮身セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.7 | 機能付箋セグメント | — | — | tad.mkn | 部分適合 |
| tad1 | 3.4.8 | 指定付箋セグメント | — | — | tad.mkn | 部分適合 |
| tad2 | 3.5 | 文章付箋セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.1 | 概要 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.2 | 文章ページ割付け指定付箋 | — | — | tad.mkn・tadfld.mkn | 差を認めて確認済 |
| tad2 | 3.5.3 | 行書式指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.4 | 文字指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.5 | 特殊文字指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.6 | 文字割付け指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.7 | 文字修飾指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.8 | 変数参照指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.9 | 文章メモ指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad2 | 3.5.10 | 文章アプリケーション指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6 | 図形描画セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.1 | 概要 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.2 | 図形要素セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.3 | データ定義セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.4 | グループ定義セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.5 | マクロ定義／参照セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.6 | 図形修飾セグメント | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.7 | 図形ページ割り付け指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.8 | 図形メモ指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| tad3 | 3.6.9 | 図形アプリケーション指定付箋 | — | — | tad.mkn・tadvec.mkn | 部分適合 |
| fd_format | 4.1 | 概要 | — | — | なし | 未実装 |
| fd_format | 4.2 | ファイルシステム構成 | — | — | なし | 未実装 |
| fd_format | 4.2.1 | 全体構成 | — | — | なし | 未実装 |
| fd_format | 4.2.2 | システムブロック構成 | — | — | なし | 未実装 |
| fd_format | 4.2.3 | ファイルIDテーブル | — | — | なし | 未実装 |
| fd_format | 4.2.4 | ファイル短縮名テーブル | — | — | なし | 未実装 |
| fd_format | 4.2.5 | ファイル領域 | — | — | なし | 未実装 |
| fd_format | 4.3 | ファイル構成 | — | — | なし | 未実装 |
| fd_format | 4.3.1 | 全体構成 | — | — | なし | 未実装 |
| fd_format | 4.3.2 | ヘッダブロックの構成 | — | — | なし | 未実装 |
| fd_format | 4.3.3 | ファイルヘッダの構成 | — | — | なし | 未実装 |
| fd_format | 4.3.4 | フラグメントテーブルの構造 | — | — | なし | 未実装 |
| fd_format | 4.3.5 | レコードインデックスの構成 | — | — | なし | 未実装 |
| fd_format | 4.3.6 | 間接インデックスの構成 | — | — | なし | 未実装 |
| fd_format | 4.3.7 | レコードインデックスの実際 | — | — | なし | 未実装 |
| fd_format | 4.3.8 | データブロックの構成 | — | — | なし | 未実装 |

