# 189 — クラシック スネーク

## 概要
Canvas 400×400 グリッド（20×20 セル）で動作する伝統的なスネークゲーム。矢印キー/WASD/スワイプ/D-pad 操作・3 段階速度・一時停止・ハイスコア永続化。

## 使い方
1. `index.html` をブラウザで開く
2. START ボタンまたは任意の矢印キーでスタート
3. 矢印キー / WASD / スワイプ / 画面下 D-pad（モバイル）で蛇の進行方向を変更
4. 🍎 リンゴを食べると伸長 +10 点。壁または自分の体に当たるとゲームオーバー
5. SPACE キーまたは Pause ボタンで一時停止/再開

## 機能
- Canvas ゲームループ（requestAnimationFrame・cleanup 済み）
- 矢印キー / WASD / スワイプ / D-pad 4 方式入力対応
- 速度 3 段階切替（遅 160ms / 中 110ms / 速 70ms）
- 一時停止/再開（SPACE / Pause ボタン）
- ハイスコア + 速度設定の localStorage 永続化
- 蛇頭の進行方向に応じた目の描画 + 食べ物パルスアニメ
- ターン先行入力キューイング（2 手先まで）で素早い操作に追従

## データ保存先
- `localStorage` キー: `app-factory-snake-classic-v1:best`, `app-factory-snake-classic-v1:settings`

## ライセンス
MIT
