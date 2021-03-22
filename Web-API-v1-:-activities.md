## 検出した宅内行動に関する行動データの取得
下記に示すエンドポイントに対して**GETメソッド**を送ることで、宅内センシングシステムが検出した宅内行動に関する行動データを取得することができる

エンドポイントのリソースパラメータである **_"activity"_** を指定することで特定の宅内行動に対する行動データを取得することができる

エンドポイントのリソースパラメータである **_"date"_** を指定することで特定の日付に行われた宅内行動の行動データを取得することができる


### エンドポイントの形式
```
GET http://endpoint/api/v1/activites
GET http://endpoint/api/v1/activites/[activity]
GET http://endpoint/api/v1/activites/[activity]/date/[date]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **activity** | 省略可  | 宅内行動の種類 |
| **date** | 省略可  | 日付 |


### リクエストの例
**説明**
すべての行動データを返す

```
curl http://localhost:3001/api/v1/activites
```


### レスポンスの例
```

```


### リクエストの例
**説明**
リソースパラメータである **_"activity"_** によって指定された特定の宅内行動に対する行動データを返す

```
curl https://localhost:3001/api/v1/activites/going_out
```


### レスポンスの例
```

```


### リクエストの例
**説明**
クエリパラメータである **_article_id_** に対応する記事に対して投稿された全てのコメントを返す

```
curl https://localhost:3001/api/v1/activites/going_out/date/2021-01-01
```


### レスポンスの例
```

```


&nbsp;


## 検出した宅内行動に関する行動データの作成
下記に示すエンドポイントに対して**POSTメソッド**を送ることで、宅内センシングシステムが検出した宅内行動に関する行動データを作成することができる


### エンドポイントの形式
```
POST http://endpoint/api/v1/activities
```

| リクエストパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **uid**       | 必須  |  |
| **activity**  | 必須  |  |
| **time**      | 必須  |  |
| **count**     | 必須  |  |
| **date**      | 必須  |  |
| **timestamp** | 必須  |  |


### リクエストボディの例
```
{
  "
}
```


### リクエストの例
```
curl -X POST -H "Content-Type: application/json" -d '{"uid": 1000, "activity": "going_out", "time": 4321, "count": 1, "date": "2020-01-02", "timestamp": [{"start": "09:53:18", "end": "11:05:19", "time": 4321}]}' http://localhost:3001/api/v1/activities
```

&nbsp;



## コメントの更新
下記に示すエンドポイントに対して**PUTメソッド**を送ることで **_comment-id_** パラメータによって指定された特定のコメントを更新することができる


### エンドポイントの形式
```
PUT https://commpost.on-going.jp/api/v1/comments/[comment-id]
```

| リクエストパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **article_id**  | 必須  | 記事につけられている固有のID |
| **article_url**  | 必須  | 記事のURL |
| **poster_name** | 必須  | 投稿者の名前 |
| **text**        | 必須  | コメントの内容 |
| **date**        | 省略可  | 投稿した時刻 |


### リクエストボディの例
```
{
  "article_id": "e2be5aaa0ae44e507d4d8cd36adc4981935a8534f3ef37ec3827f1bfeb62c59a",
  "article_url": "https://commpost.on-going.jp/",
  "poster_name": "TESTER",
  "text": "TEST"
}
```



&nbsp;



## コメントの削除
下記に示すエンドポイントに対して**DELETEメソッド**を送ることで **_comment-id_** パラメータによって指定された特定のコメントを削除することができる


### エンドポイントの形式
```
DELETE https://commpost.on-going.jp/api/v1/comments/[comment-id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **comment-id** | 必須  | コメントにつけられている固有のID |