## HTTP Status Codes
The oEmbed API attempts to return appropriate [HTTP status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for every request.
When issues arise, oEmbed API return the following fields in a JSON response:

FIELD | RESPONSE
:--- | :---
`message` | Description of the error
`code` | Error code per the chart below

```json
{"errors": [{"message": "Sorry, that page does not exist", "code": 404}]}
```

## Possible errors returned:

CODE | DESCRIPTION
:--- | :---
`401` | Unauthorized token
`404` | Requested page not found
`429` | Your token has exceeded the allowed number of calls, or has otherwise been throttled for API abuse.
`500` | Error processing the page. Specific information will be returned in the JSON response.
