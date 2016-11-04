#User Routes

##**route:** `GET /api/user/{uin}`

###Success
**response:**
```
{
  "firstName": "Edmond",
  "lastName": "Zalenski",
  "netid": "ezalen2",
  "points": "22"
}
```

###Failure: 404
**response:**
```
{
  "error": "UIN not found"
}
```


###Failure: 500
**response:**
```
{
  "error": "Internal Server Error"
}
```