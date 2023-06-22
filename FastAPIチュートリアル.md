[チュートリアル](https://fastapi.tiangolo.com/ja/tutorial/)のまとめ。

## 最初のステップ

https://fastapi.tiangolo.com/ja/tutorial/first-steps/

- FastAPIをインポート
- appインスタンスを生成
- パスオペレーションデコレータを記述 (@app.get("/"))
- パスオペレーション関数を定義 (上記のdef root(): ...のように)
- 開発サーバーを起動 (uvicorn main:app --reload)

## パスパラメーター

https://fastapi.tiangolo.com/ja/tutorial/path-params/

- エディターサポート: エラーチェック、自動補完、など
- データ「解析」
- データバリデーション
  - [Pydantic](https://docs.pydantic.dev/latest/)
- APIアノテーションと自動ドキュメント生成
  - `(エンドポイント)/docs`：Swagger UI仕様書
  - `(エンドポイント)/redoc`：OpenAPI規約のスキーマ