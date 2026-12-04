# 神楽将棋 (Kagura Shogi)

Webブラウザ上で遊べる本格対CPU将棋アプリです。サーバー不要・単一HTML（`index.html`）で動作します。

- **GitHub Pages**: https://sinshu.github.io/kagura-shogi/

## 主な特徴

- **高速探索エンジン（Pure JavaScript / Web Worker）**
  - PVS (Principal Variation Search) + Aspiration Window + 反復深化
  - 100万局面置換表（64bit Zobrist Hash）
  - Null Move Pruning（詰めろ検出付き）・LMR・Futility Pruning・王手延長・静止探索（SEE / Delta Pruning）
  - 専用 **5手詰みソルバー（詰将棋探索）**
  - 玉周辺の利き・金銀の連結・囲い・居玉ペナルティ・拠点・駒の機動力を含む将棋特化評価関数
  - プロ棋戦ベースの定跡書（308局面）
- **公式ルール完全準拠**
  - 二歩・打ち歩詰め・行き所のない駒・王手放置・千日手（連続王手の千日手含む）・成/不成選択
- **対局機能**
  - CPU強さ5段階（Lv.1 初級 〜 Lv.5 超最強・デフォルトは Lv.4 最強）
  - 先手/後手選択・盤面反転・形勢バー＆読み筋表示（ON/OFF切替）・待った・ヒント・棋譜コピー・合成駒音

## エンジンテストの実行

```bash
node test_engine.js
```
