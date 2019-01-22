# Event Routes

**route:**
`GET /api/events`

**response:**
```
{
  "events": 
    [
      {
        "event": "SIGSysAdmin"
      },
      {
        "event": "SIG Compete"
      }
    ]
}
```

**route:**
`POST /api/events/signin`

**request:**
```
{
  "uin": "123456789",
  "event": "SIGSysAdmin"
}
```

**response:**
```
{
  "firstName": "Edmond",
  "lastName": "Zalenski",
  "netid": "ezalen2",
  "points": "23"
}
```