# Contact
``` json
{
  "displayNamePrimary": string,
  "homeAddress": string,
  "email": string,
  "organisation": string,
  "birthday": string,
  "phoneNumbers": [string], 
  "textMessages": [TextMessage] 
}
```
(Some values might be empty if not present)

# Location
``` json
{
  "longitude": double,
  "latitude": double,
  "time": long
}
```

# CalendarEvent
``` json
{
  "title": string,
  "eventLocation": string,
  "startInUTCMilliseconds": long,
  "endInUTCMilliseconds": long
}
```

# TextMessage
``` json
{
  "id": long, 
  "timeStamp": long, 
  "body": string, 
  "address": string, 
  "inbound": boolean
}
```