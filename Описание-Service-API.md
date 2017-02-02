# Запрос на обработку фотографии
```HTTP
POST http://host:port/rest/recognition
Content-Type: application/json
```
Запрос: 
```JSON
{
    "photoId" : "...",
    "modelName" : "..."
}
```

Ответ:
```JSON
{
    "sessionUID" : "..."
}
и
200 (в случае успешного выполнения)

409 (если сервис занят)
```

# Запрос на результат обработки фотографии
```HTTP
GET http://host:port/rest/result
Content-Type: application/json
```

Запрос:
```JSON
{
    "sessionUID" : "..."
}
```

Ответ:
```JSON
{
    "pointLeftUp" : {
        "x" : "...",
        "y" : "..."
    },
    "pointRightDown" : {
        "x" : "...",
        "y" : "..."
    },        
    "isValid" : "...",
    "angle" : "..."
}
и
200 (если фотография уже обработана)  

409 (если фотография еще в обработке)
```