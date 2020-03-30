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
  "timeInUtcSeconds": long
}
```

# CalendarEvent
Name: `calendar`
``` json
{
  "title": string,
  "eventLocation": string,
  "startInUtcSeconds": long,
  "endInUtcSeconds": long
}
```

# TextMessage
*Not needed as endpoint, is send together with contact data*
``` json
{
  "id": long, 
  "timeInUtcSeconds": long, 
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

# Wait
Name: `wait`
This can be used to request a wait task from the app.
It will return location data

# Image
Name: `image`  
Content-Type: `multipart/form-data`  
Content-Disposition: `form-data; name="image"; filename="stolen_image.png"`   
Content-Type: `image/png`   