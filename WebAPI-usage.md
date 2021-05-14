## Format

## **It is not currently possible to retrieve an API key yet!**

``api.reflexian.com/api/{version}/{request}/{value}?key={apiKey}``

Keep in mind the following things while you use our WebAPI
* All URLs start with ``api.reflexian.com/``
* Default API Keys are limited to 120 requests per minute, and attempt to abuse this will result in a key blacklist.
* API Keys must be owned by you. You can get yours by joining ``mc.reflexian.com`` and using /api
* ``{version}`` is the API version you are requesting. Currently only accepts ``v1``.
* UUIDs must be dashed, unless sent through our Java API.

## Request Types

Every API request must specify a request type and value, in the ``{request}`` and ``{value}`` fields.

### Player Information
Request: ``player``

Value: ``uuid of player``

Example: ``api.reflexian.com/api/v1/player/534359f7-5407-4b19-ba92-c71c370022a5?key=<apiKey>``

Returns:
```java
"success": true
"player":	
  "uuid": "534359f7-5407-4b19-ba92-c71c370022a5"
  "rank": "ADMIN"
  "professions": {…}
  "inventory": {…}
  "settings": {…}
  "lastUpdate": 1619987508235
``` 

### API Key Information
Request: ``key``

Value: ``key uuid``

Example: ``api.reflexian.com/api/v1/key/<key>?key=<apiKey>``

Returns:
```java
"success": true
"key": "4adfe27e-63d3-45b9-8238-62b6ed6fdb5f"
"ownerUuid": "534359f7-5407-4b19-ba92-c71c370022a5"
"records":	
  "limit": 120
  "queriesInPastMin": 1
  "totalQueries": 1
  "blacklisted": false
``` 

_This may change in the future, always test your code!_

### Fields to keep an eye out for

After requesting through the API, you may receive ``"success": false``
All failed requests will have a ``cause`` field, explaining what went wrong.

## Other fields

``message`` Message for the API Key owner, should not be public.

``blacklistExpires`` Returns the static time (in milliseconds from unix epoch) that your key is unblacklisted.

**Questions? Join our [Discord](https://discord.gg/s8x53ZhsQx)!**

