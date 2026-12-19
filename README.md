# assets

JAWS-UG CDK支部がイベントページなどで使う画像の置き場。

## 使い方

- 画像は `assets/events/<開催回>/` の直下に置く。登壇者のプロフィール画像のファイル名は登壇者名のローマ字にする（例: `assets/events/27/akikii.jpg`）
- 公開URLは `https://jaws-ug-cdk.github.io/assets/assets/events/27/akikii.jpg` の形になる
- connpass のイベント説明文からは、このURLで画像を参照する

## デプロイ

`main` への push で GitHub Actions が GitHub Pages へデプロイする。
