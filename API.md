## 追加
POST  /add  
{  
    "code": "Id:String",  
    "name": "Display name:String"  
}  
  
または  

{  
    "code": "Id:String",  
    "name": "Display name:String"  
    "category": "Category Id:Int"  
}

## 鮮度の更新
POST   /updateTime  
{  
"code": "Id:String",  
"unixTime": UnixTime:Int  
}


## ステータスの更新
POST   /updateStatus 
{  
"code": "Id:String",  
"statusCode": StatusCode:Int  
}  
※StatusCodeは[[Status Code]]を参照


## 名前の更新
POST   /updateName 
{  
"code": "Id:String",  
"name": "Name:String"  
}  

## カテゴリの編集  
POST   /updateCategory 
{  
"code": "Id:String",  
"category": "Category Id:Int"  
}  
※Category Idは[[Category Id]]を参照  

## 特定のIdを削除  
POST   /delete  
{  
"code": "Id:String"  
}  

## 全てのデータの取得
GET   /getAll

## 特定のIdのデータを取得
GET   /get/[Id:String] 