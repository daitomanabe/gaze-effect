# 写真の中の視線

顔の角度や表情を保ちながら、目線だけを少し動かした例です。[紹介ページ](https://projects.daito.ws/gaze-effect/) では同じ場所で写真を切り替えられます。

| 原写真からの切り出し | Gaze Effect による加工例 |
| --- | --- |
| ![上を見つめるオスカー・ワイルド](wilde-original.webp) | ![目線を少し下げた加工例](wilde-effect.webp) |
| ![画面左を見ている母親](lange-original.webp) | ![目線を中央に寄せた加工例](lange-effect.webp) |

## 作例を再現する

[セットアップ](../../README.md#setup) 後にリポジトリ直下で実行してください。これらのコマンドは [写真用の設定](settings/gaze.json) を読み込みます。カメラや動画に使う既定の設定は変わりません。

```sh
GAZE_EFFECT_ROOT="$PWD/demo/portraits" .venv/bin/python3 scripts/gaze-images.py \
  --input demo/portraits/wilde-original.webp --output build/portraits/wilde.png --strength 0.42

GAZE_EFFECT_ROOT="$PWD/demo/portraits" .venv/bin/python3 scripts/gaze-images.py \
  --input demo/portraits/lange-original.webp --output build/portraits/lange.png --strength 0.41
```

`--strength` は視線の移動量を0〜1で指定します。ワイルドはあごを上げているので、目線を戻しすぎると顔の角度と合いません。2枚ともわずかに元の視線が残るように調整しました。

## 原写真と出典

- ナポレオン・サロニー撮影、[オスカー・ワイルドの肖像](https://commons.wikimedia.org/wiki/File:Oscar_Wilde_by_Sarony_1882_01.jpg)、1882年。Wikimedia Commons。原写真はパブリックドメイン。640×720に切り出しました。
- ドロシア・ラング撮影、[《移民の母》](https://www.loc.gov/resource/fsa.8b29516/)、1936年。米国議会図書館所蔵。[Wikimedia Commons のスキャン](https://commons.wikimedia.org/wiki/File:Migrant_Mother_%28LOC_fsa.8b29516%29.jpg) を縮小し、1024×1152に切り出しました。原写真はパブリックドメインです。
