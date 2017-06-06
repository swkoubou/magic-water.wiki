# 追加
POST  /add  
{  
    "code": "Id:String",  
    "name": "Display name:String"  
}  

# 鮮度の更新
POST   /updateTime  
{  
"code": "Id:String",  
"unixTime": UnixTime:Int  
}


# ステータスの更新
POST   /updateStatus 
{  
"code": "Id:String",  
"statusCode": StatusCode:Int  
}  
※StatusCodeは[[API-WaterDataのstatus]]を参照


# 名前の更新
POST   /updateName 
{  
"code": "Id:String",  
"name": "Name:String"  
}  

# 全てのデータの取得
GET   /getAll

# 特定のIdのデータを取得
GET   /get/[Id:String] 