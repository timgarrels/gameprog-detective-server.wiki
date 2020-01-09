# Contact
``` json
{
  "displayNamePrimary": string,
  "homeAddress": string,
  "email": string,
  "organisation": string,
  "birthday": string,
  "phoneNumbers": [string]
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