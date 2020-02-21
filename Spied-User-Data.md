# Contact
Name: `contact`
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
Name: `location`
``` json
{
  "longitude": double,
  "latitude": double,
  "timeInUTCSeconds": long
}
```

# CalendarEvent
Name: `calendar`
``` json
{
  "title": string,
  "eventLocation": string,
  "startInUTCSeconds": long,
  "endInUTCSeconds": long
}
```

# TextMessage
*Not needed as endpoint, is send together with contact data*
``` json
{
  "id": long, 
  "timeInUTCSeconds": long, 
  "body": string, 
  "address": string, 
  "inbound": boolean
}
```

# Language
Name: `language`
``` json
{
  "languageCode": string
}
```