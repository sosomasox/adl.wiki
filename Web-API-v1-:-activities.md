## 検出した宅内行動に関する行動データの取得
下記に示すエンドポイントに対して**GETメソッド**を送ることで、宅内センシングシステムが検出した宅内行動に関する行動データを取得することができる

エンドポイントのリソースパラメータである **_"activity"_** を指定することで特定の宅内行動に関する行動データを取得することができる

エンドポイントのリソースパラメータである **_"date"_** を指定することで特定の日付に行われた宅内行動に関する行動データを取得することができる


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
[
  {
    "_id": "6058b561bb145019f89e3c0e",
    "timestamp": [
      {
        "_id": "6058b561bb145019f89e3c0f",
        "start": "09:53:18",
        "end": "11:05:19",
        "time": 4321
      }
    ],
    "uid": 1000,
    "activity": "going_out",
    "time": 4321,
    "count": 1,
    "date": "2021-01-01"
  },
  {
    "_id": "6058b5a2bb145019f89e3c10",
    "timestamp": [
      {
        "_id": "6058b5a2bb145019f89e3c11",
        "start": "07:30:00",
        "end": "09:00:00",
        "time": 9000
      }
    ],
    "uid": 1000,
    "activity": "watching_tv",
    "time": 9000,
    "count": 1,
    "date": "2021-01-01"
  },
  {
    "_id": "6058b7e0bb145019f89e3c12",
    "timestamp": [
      {
        "_id": "6058b7e0bb145019f89e3c13",
        "start": "08:39:33",
        "end": "10:30:35",
        "time": 6662
      },
      {
        "_id": "6058b7e0bb145019f89e3c14",
        "start": "10:30:56",
        "end": "10:47:14",
        "time": 978
      },
      {
        "_id": "6058b7e0bb145019f89e3c15",
        "start": "12:29:16",
        "end": "16:22:38",
        "time": 14002
      }
    ],
    "uid": 1000,
    "activity": "going_out",
    "time": 21642,
    "count": 3,
    "date": "2021-01-02"
  }
]
```


### リクエストの例
**説明**
リソースパラメータである **_"activity"_** によって指定された特定の宅内行動に関する行動データを返す

```
curl http://localhost:3001/api/v1/activites/going_out
```


### レスポンスの例
```
[
  {
    "_id": "6058b561bb145019f89e3c0e",
    "timestamp": [
      {
        "_id": "6058b561bb145019f89e3c0f",
        "start": "09:53:18",
        "end": "11:05:19",
        "time": 4321
      }
    ],
    "uid": 1000,
    "activity": "going_out",
    "time": 4321,
    "count": 1,
    "date": "2021-01-01"
  }
]
```


### リクエストの例
**説明**
クエリパラメータである **_"date"_** によって指定された特定の日付に対する行動データを返す

```
curl http://localhost:3001/api/v1/activites/going_out/date/2021-01-01
```


### レスポンスの例
```
[
  {
    "_id": "6058b561bb145019f89e3c0e",
    "timestamp": [
      {
        "_id": "6058b561bb145019f89e3c0f",
        "start": "09:53:18",
        "end": "11:05:19",
        "time": 4321
      }
    ],
    "uid": 1000,
    "activity": "going_out",
    "time": 4321,
    "count": 1,
    "date": "2021-01-01"
  }
]
```


&nbsp;


## 検出した宅内行動に関する行動データの作成
下記に示すエンドポイントに対して**POSTメソッド**を送ることで、宅内センシングシステムが検出した宅内行動に関する行動データを作成することができる


### エンドポイントの形式
```
POST http://endpoint/api/v1/activities
```

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **uid**       | 必須  | ユーザID | Number |
| **activity**  | 必須  | 検出した宅内行動 | String |
| **time**      | 必須  | 宅内行動の累計動作時間 | Number |
| **count**     | 必須  | 宅内行動の累計動作回数 | Number |
| **date**      | 必須  | 宅内行動を検出した日付 | String |
| **timestamp** | 必須  | 宅内行動の時刻に関する情報 | Array(Map) |

| timestampのパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **start** | 必須  | 動作開始時刻 | String |
| **end**   | 必須  | 動作終了時刻 | String |
| **time**  | 必須  | 動作時間 | Number |


### リクエストボディの例
```
{
  "uid": 1000,
  "activity": "watching_tv",
  "time": 10800,
  "count": 1,
  "date": "2021-01-02",
  "timestamp": [
    {
      "start": "09:00:00",
      "end": "12:00:00",
      "time": 10800
    }
  ]
}
```


### リクエストの例
```
curl -X POST -H "Content-Type: application/json" -d '{"uid": 1000, "date": "2021-01-02", "activity": "watching_tv", "time": 10800, "count": 1, "timestamp": [{"start": "09:00:00", "end": "12:00:00", "time": 10800}]}' http://localhost:3001/api/v1/activities
```


&nbsp;


## 検出した宅内行動に関する行動データの更新
下記に示すエンドポイントに対して**PUTメソッド**を送ることで、 **_"\_id"_** パラメータによって指定された宅内行動に関する行動データを更新することができる


### エンドポイントの形式
```
PUT http://endpoint/api/v1/activities/id/[_id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 宅内行動に関する行動データにつけられている固有のID |

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **uid**       | 必須  | ユーザID | Number |
| **activity**  | 必須  | 検出した宅内行動 | String |
| **time**      | 必須  | 宅内行動の累計動作時間 | Number |
| **count**     | 必須  | 宅内行動の累計動作回数 | Number |
| **date**      | 必須  | 宅内行動を検出した日付 | String |
| **timestamp** | 必須  | 宅内行動の時刻に関する情報 | Array(Map) |

| timestampのパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **start** | 必須  | 動作開始時刻 | String |
| **end**   | 必須  | 動作終了時刻 | String |
| **time**  | 必須  | 動作時間 | Number |


### リクエストボディの例
```
{
  "uid": 1000,
  "activity": "watching_tv",
  "time": 19800,
  "count": 2,
  "date": "2021-01-01",
  "timestamp": [
    {
      "start": "07:30:00",
      "end": "09:00:00",
      "time": 9000
    },
    {
      "start": "09:00:00",
      "end": "12:00:00",
      "time": 10800
    }
  ]
}
```


### リクエストの例
```
curl -X PUT -H "Content-Type: application/json" -d '{"uid": 1000, "activity": "watching_tv", "time": 19800, "count": 2, "date": "2021-01-01", "timestamp": [{"start": "07:30:00", "end": "09:00:00", "time": 9000}, {"start": "09:00:00", "end": "12:00:00", "time": 10800}]}' http://localhost:3001/api/v1/activities/6058b5a2bb145019f89e3c10
```


&nbsp;



## 検出した宅内行動に関する行動データの削除
下記に示すエンドポイントに対して**DELETEメソッド**を送ることで、**_"\_id"_** パラメータによって指定された宅内行動に関する行動データを削除することができる


### エンドポイントの形式
```
DELETE http://endpoint/api/v1/activities/id/[_id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 宅内行動に関する行動データにつけられている固有のID |


### リクエストの例
```
curl -X DELETE http://localhost:3001/api/v1/activities/id/6058b7e0bb145019f89e3c12
```


### レスポンスの例
```
{
  "message": "Success!"
}
```