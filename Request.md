To use the API, perform a HTTP GET request on the following endpoint:

```
http://api.diffbot.com/v3/article
```

Provide the following arguments:

ARGUMENT | DESCRIPTION
:--- | :---
`url` | Web page URL of the article to process (URL encoded)
**Optional arguments** | 
`fields` | Used to specify optional fields to be returned by the API. See the Fields section below.
`timeout` | Sets a value in milliseconds to wait for the retrieval/fetch of content from the requested URL. The default timeout for the third-party response is 30 seconds (30000).


#### The fields argument
Use the fields argument to return optional fields in the JSON response. The default fields will always be returned. For nested arrays, use parentheses to retrieve specific fields, or `*` to return all sub-fields.

For example, to return `links` and `meta` (in addition to the default fields), your `&fields` argument would be:
```
&fields=links,meta
```