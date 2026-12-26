# 首都高＋圏央道・外環道3Dマップ

東京近郊の首都高速・圏央道・外環道などの高速道路網を3Dで表示するWebアプリです。
傾けて回したり、入口・出口を指定して最短経路を表示し、車目線で走らせたりできます。

## 公開方法（GitHub Pages）

1. GitHubに新しいリポジトリを作成する（例: `shuto-3d-map`）
2. `index.html` をリポジトリのルートに置いてpushする
3. リポジトリの Settings → Pages で、Source を `Deploy from a branch`、Branch を `main` / `(root)` に設定する
4. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

## データとライセンス

- 地図データ: © OpenStreetMap contributors（Open Database License, ODbL）
  - OpenStreetMapからOverpass APIで抽出し、路線ごとに色分け・平滑化したものです
  - 高さはタグ由来の相対表現で、実測値ではありません
  - 派生データはODbLの下で提供可能です。抽出・加工の詳細はアプリ内ヘルプの「データについて」を参照してください
- 描画ライブラリ: Three.js（MIT License）
- 本アプリは非公式であり、首都高速道路株式会社・NEXCO各社等とは関係ありません
- データは取得時点のもので、実際の運転や経路判断には使わないでください
