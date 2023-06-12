## 導入時
- webpack 5入門 https://ics.media/entry/12140/
- webpack output https://qiita.com/suimenkathemove/items/7ea5f79b4c621ea51f1a
- babelとは https://qiita.com/mzmz__02/items/e6fbe5e30cc3fd13788f
- npxとは https://newsite-make.com/node-npx-npx-yarn/#npx

### webpack

https://webpack.js.org/

- バンドルツール。javascript,HTML,CSS,imageをそれぞれ単一のモジュールに包括（バンドル）することができる
- バンドルすることでリクエストを減らせる
- 通常のscriptタグによる導入で起こるjsの変数の競合を回避できる
- ビルド時間の短さ、成果物の容量の少なさが他のバンドルツールよりも抜きんでている

### Babel

- トランスパイラツール。最新のECMAScriptを下位のECMAScriptに変換する
- ECMAScript2015以上のコードが動作しない環境(IE11)向けに、ECMAScript5に変換する
