## APIルート

https://45wnpynfm1.execute-api.us-east-1.amazonaws.com/prod

## REST API

|uri|method|note|
| --- | --- | --- |
| /faces | GET | 登録済みの写真一覧を取得する |
| /faces/search | POST | faceIdから似た類似する写真を取得する |
| /faces/detect | POST | 指定したURLから顔検出とfaceIdを取得する |