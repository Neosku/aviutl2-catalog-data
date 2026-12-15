線やベジェ曲線を AviUtl2 のタイムライン上にカスタムオブジェクトとして配置・再編集できるプラグインです（試用版）。

## 主な機能
- 「編集 → プラグイン → Path Draw 2」から、指定したレイヤー・開始フレーム・長さでベジェ曲線オブジェクトを配置します。
- AviUtl 1.x 版で保存した `.pdpath` ファイルから編集点や描画設定を取り込めます（上限: パス 128 本、編集点 1,024 個）。
- 編集点と描画設定は `.aup2` プロジェクトに保存されます。

## 動作確認環境
- AviUtl ExEdit2 2.1.21a（x64）

## 注意
- 試用版（v0.2.0-preview.1）です。
- 同じレイヤーの既存オブジェクトと重なる位置には配置を中止します。
- AviUtl 1.x 版の ZIP（`AviUtlPathDraw.zip`）とは別配布です。

## ライセンス・第三者帰属
- 自作部分: MIT License（Copyright (c) 2026 Sonikiwa (祚無極)）
- 同梱の第三者ライブラリ（Blend2D / AsmJit / AviUtl ExEdit2 Plugin SDK）については、ZIP 同梱の `THIRD_PARTY_NOTICES.md` および `licenses/` を参照してください。