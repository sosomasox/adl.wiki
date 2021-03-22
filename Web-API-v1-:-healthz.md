## ヘルスチェック
ヘルスチェック機能


### エンドポイントの形式
```
GET http://endpoint/api/v1/healthz
```


### リクエストの例
```
curl http://localhost:3001/api/v1/healthz
```


### レスポンスの例
```
{
  "status": "ok"
}
```