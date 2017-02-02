# Запрос на отправку фотографии на обработку
```HTTP
POST http://host:port/rest/request_recognition
Content-Type: application/json
```
Запрос: 
```JSON
{
    "modelName" : "..."
}
```

Ответ:
```JSON
{
    "sessionUID" : "..."
}
и
200 (при постановке на обработку)

409 (если сервис занят)
```


# Запрос на обработку фотографии
```HTTP
POST http://host:port/rest/start_recognition
Content-Type: application/json
```
Запрос: 
```JSON
{
    "photo" : "...",
    "sessionUID" : "..."
}
```

Ответ:
```JSON
200 (при постановке на обработку)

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