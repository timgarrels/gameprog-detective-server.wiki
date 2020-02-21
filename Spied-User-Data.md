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
  "timeInUTCMilliseconds": long
}
```

# CalendarEvent
Name: `calendar`
``` json
{
  "title": string,
  "eventLocation": string,
  "startInUTCMilliseconds": long,
  "endInUTCMilliseconds": long
}
```

# TextMessage
*Not needed as endpoint, is send together with contact data*
``` json
{
  "id": long, 
  "timeInUTCMilliseconds": long, 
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