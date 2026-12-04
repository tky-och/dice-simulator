# サイコロ シミュレーター

6面のサイコロを好きな個数（1〜100）だけ振れるブラウザ用のシミュレーター。

- 最新の出目をサイコロの絵で表示。振ると転がる演出が入る（OS で「視差効果を減らす」にしているときは演出なし）
- 出目ごとの度数・相対度数をヒストグラムと表で表示（理論値 1/6 の線つき）。チェックを入れたときだけ表示するオプション
- 振った履歴（直近 500 回）

`index.html` 1枚だけで動く（外部ライブラリなし）。乱数は `crypto.getRandomValues` を使い、棄却法で偏りなく 1〜6 を出す。

## GitHub Pages で公開する

1. リポジトリを Public にする（Settings → General → Danger Zone → Change visibility）
2. Settings → Pages → Build and deployment で Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
3. 数分後に `https://<ユーザー名>.github.io/dice-simulator/` で開ける
