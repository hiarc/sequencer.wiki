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

## リクエストボディ

https://fastapi.tiangolo.com/ja/tutorial/body/

- `Pydantic`の`BaseModel`をインポート `from pydantic import BaseModel`
- メソッド引数にBaseModelの継承クラスを指定

```python
from fastapi import FastAPI
from pydantic import BaseModel

class Track(BaseModel):
  no: int
  name: str
  instrumentId: int
  sequenseId: int

app = FastAPI()

@app.post("/v1.0/tracks")
async def createTrack(track: Track):
  return track
```

## ファイルアップロード

https://fastapi.tiangolo.com/tutorial/request-files/

`UploadFIle`で受け取るとファイル名などのメタデータ込みでファイルをそのまま扱える。  
`multipart/form-data`形式で送信する。  

`bytes`でも受け取れるが、メモリ上に内容を全て展開するため大きいファイルを扱うためには不向き。  

Base64形式にしてJsonで送信するという方法も取れる。
参考： https://qiita.com/mserizawa/items/7f1b9e5077fd3a9d336b