When issues arise, Diffbot APIs return the following fields in a JSON response:

FIELD | RESPONSE
:--- | :---
`error` | Description of the error
`errorCode` | Error code per the chart below

```json
{
     "error": "Could not download page (404)",
     "errorCode": 404
}
```

## Possible errors returned:

CODE | DESCRIPTION
:--- | :---
`401` | Unauthorized token
`404` | Requested page not found
`429` | Your token has exceeded the allowed number of calls, or has otherwise been throttled for API abuse.
`500` | Error processing the page. Specific information will be returned in the JSON response.
