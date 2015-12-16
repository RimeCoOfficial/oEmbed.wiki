## Custom HTTP Headers
You can supply oEmbed API with custom values for the user-agent, referer, cookie, or accept-language values in the HTTP request. These will be used in place of the oEmbed default values.

To provide custom headers, pass in the following values in your own headers when calling the oEmbed API:

HEADER | DESCRIPTION
:--- | :---
`X-Forward-User-Agent` | Will be used as oEmbed's `User-Agent` header when making your request.
`X-Forward-Referer` | Will be used as oEmbed's `Referer` header when making your request.
`X-Forward-Cookie` | Will be used as oEmbed's `Cookie` header when making your request.
`X-Forward-Accept-Language` | Will be used as oEmbed's `Accept-Language` header when making your request.