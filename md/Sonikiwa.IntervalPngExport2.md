指定したフレーム間隔で PNG 画像を連番出力する AviUtl2 用出力プラグインです。

## 使い方
1. 出力したいプロジェクトを開きます。
2. ファイル出力から「一定間隔PNG出力」を選びます。
3. 出力設定でフレーム間隔と保存先を指定して出力します。ファイル名末尾にフレーム番号が付いた PNG が生成されます。

## 動作確認環境
- AviUtl ExEdit2 2.1.21a（x64）

## 注意
- 間隔の単位は秒ではなくフレーム数です（例: 30fps で間隔 30 なら約 1 秒ごと）。
- 設定ファイル `IntervalPngExport2.ini` が同梱されています。更新時は既存設定の上書きにご注意ください。
- 同リポジトリの AviUtl 1.x 用ファイルおよび編集可能 PPTX 変換版（`EditablePptxExport.zip`）は本パッケージの対象外です。

## ライセンス・第三者帰属
- 自作部分: MIT License（Copyright (c) 2026 Sonikiwa / GGAkyo (祚無極)）
- 同梱の第三者ライブラリ（AviUtl ExEdit2 Plugin SDK / `stb_image_write`）については、ZIP 同梱の `licenses/` を参照してください。