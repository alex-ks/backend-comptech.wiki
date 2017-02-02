# Запрос на обработку фотографии
```
    POST http://host:port/rest/recognition
    Content-Type: application/json
```
Запрос: 
```JSON
    "photoId" : "...",
    "modelName" : "..."
```

Ответ:
```JSON
{
    "sessionUID" : "..."
}
```

# Запрос на проверку готовности обработки фотографии
```
    GET http://host:port/rest/complete
    Content-Type: application/json
```

Запрос:
```JSON
    "sessionUID" : "..."
```

Ответ:
```
200 (если фотография уже обработана)  
500 (если фотография еще в обработке)
```

# Запрос для получения результатов обработки
```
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
```