## 検出可能な宅内行動の取得
下記に示すエンドポイントに対して**GETメソッド**を送ることで、宅内センシングシステムが検出可能な行動を取得することができる


### エンドポイントの形式
```
GET http://endpoint/api/v1/supports
```


### リクエストの例
```
curl http://localhost:3001/api/v1/supports
```


### レスポンスの例
```
[
  {
    "supports": [
      "going_out",
      "eating",
      "watching_tv",
      "toilet",
      "sleeping",
      "using_water"
    ],
    "_id": "601104c3466f63da01783f2"
  }
]
```


&nbsp;


## 検出可能な宅内行動の作成
下記に示すエンドポイントに対して宅内センシングシステムが検出可能な行動をリクエストボディに含めた**POSTメソッド**を送ることで、宅内センシングシステムが検出可能な行動を作成することができる


### エンドポイントの形式
```
POST http://endpoint/api/v1/supports
```

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **supports** | 必須  | 宅内センシングシステムが検出可能な行動が格納された配列 | Array(String) |


### リクエストボディの例
```
{
  "supports": [
    "going_out",
    "eating",
    "watching_tv",
    "toilet",
    "sleeping",
    "using_water"
  ]
}
```


### リクエストの例
```
curl -X POST -H 'Content-Type: applicaton/json' -d '{"supports": ["going_out", "eating, "watching_tv", "toilet", "sleeping", "using_water"]}' http://localhost:3001/api/v1/supports
```


&nbsp;


## 検出可能な宅内行動の更新
下記に示すエンドポイントに対して宅内センシングシステムが検出可能な行動をリクエストボディに含めた**PUTメソッド**を送ることで、 **_"\_id"_** パラメータによって指定された宅内センシングシステムが検出可能な行動を更新することができる


### エンドポイントの形式
```
PUT http://endpoint/api/v1/supports/id/[id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 作成済みの宅内センシングシステムが検出可能な行動につけられている固有のID |

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **supports** | 必須  | 宅内センシングシステムが検出可能な行動が格納された配列 | Array(String) |


### リクエストボディの例
```
{
  "supports": [
    "going_out",
    "eating",
    "watching_tv",
    "toilet",
    "sleeping",
    "using_water",
    "bathing"
  ]
}
```


### リクエストの例
```
curl -X PUT -H 'Content-Type: applicaton/json' -d '{"supports": ["going_out", "eating, "watching_tv", "toilet", "sleeping", "using_water","bathing"]}' http://localhost:3001/api/v1/supports/id/601104c3466f63da01783f2
```


&nbsp;


## 検出可能な宅内行動の削除
下記に示すエンドポイントに対して**DELETEメソッド**を送ることで、**_"\_id"_** パラメータによって指定された宅内センシングシステムが検出可能な行動を削除することができる


### エンドポイントの形式
```
DELETE http://endpoint/api/v1/supports/id/[_id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 作成済みの宅内センシングシステムが検出可能な行動につけられている固有のID |


### リクエストの例
```
curl -X DELETE http://localhost:3001/api/v1/supports/id/601104c3466f63da01783f2
```


### レスポンスの例
```
{
  "message": "Success!"
}
```