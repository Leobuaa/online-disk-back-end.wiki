
### **http://localhost:3001/register**

|params|type|comment|
|---|---|---|
|username|string|required, en: "LeoPeng"|
|email|string|required, en: "616690602@qq.com"|
|password|string|required, min-length: 6, en: "123456"|


**response**:
```json
{
  "success": "1",
  "message": "Register succeed!",
  "code": "0",
  "data": {
    "_id": "LeoPeng1",
    "username": "LeoPeng1",
    "email": "616690602@qq.com"
  }
}

{
  "success": "0",
  "message": "E11000 duplicate key error collection: online-disk-back-end.users index: _id_ dup key: { : \"LeoPeng1\" }",
  "code": "11000",
  "data": null
}

```


### **http://localhost:3001/login**

|params|type|comment|
|---|---|---|
|username|string|required, en: "LeoPeng"|
|password|string|required, min-length: 6, en: "123456"|


**response**:
```json
{
  "success": "1",
  "message": "Login succeed.",
  "code": "0",
  "data": {
    "_id": "LeoPeng",
    "username": "LeoPeng",
    "email": "616690602@qq.com"
  }
}

{
  "success": "0",
  "message": "Login failed. Username does not exist.",
  "code": "1",
  "data": null
}

{
  "success": "0",
  "message": "Login failed. Password wrong.",
  "code": "2",
  "data": null
}
```

### **http://localhost:3001/logout**

**response**:
```json
{
  "success": "1",
  "message": "Logout succeed.",
  "data": {
    "username": "LeoPeng2"
  }
}

{
  "success": "1",
  "message": "Logout succeed.",
  "data": {}
}
```