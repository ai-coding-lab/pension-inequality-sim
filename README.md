# pension-inequality-sim

1970年生まれと2020年生まれの年金モデルを、純損益ラインで比較する 9:16 の縦長 Web アプリです。支払差、受給差、推定物価上昇、実質受給差を重ねて、2020年組の三重苦を可視化します。

## Run

```bash
docker compose up --build
```

ブラウザで以下を開きます。

- `http://127.0.0.1:8887`
- `http://127.0.0.1:8887/summary.html`

## Files

- `src/index.html`: メインの世代比較シミュレーション
- `src/summary.html`: 冒頭 3 秒向けサマリー画面
- `src/narration-script.json`: ナレーション用の場面構成
- `src/data/scenario.json`: 表示用の説明モデル
- `doc/README.md`: 構成・データフロー資料

## Notes

- 金額は不公平感を説明するためのモデル値であり、個々人の実際の受給額を保証するものではありません
- 外部ライブラリは使わず、HTML / CSS / JavaScript / Canvas 2D のみで実装しています
