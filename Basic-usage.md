## Basic usage

``Instance`` is the instance of ReflexianAPI, you previously set up in **Getting Started**.

### Getting a player's rank

Let's say we have a UUID, and we want to find their rank. This is simple!

```java

    JsonObject playerJ = reflexianAPI.getPlayerByUuid("<UUID>").get().getResponse();
    System.out.println("Rank: " + playerJ.get("player").getAsJsonObject().get("rank").getAsString());
```

First, we create a new ``JsonObject`` to store the results in. Then we get the instance of ReflexianAPI and use the ``getPlayerByUuid`` method. 

The response (in Json) looks something like this
```json
"success": true
"player":	
   "uuid": "4870cca0-6cf6-4f00-9fd9-bc5473f6e3f1"
   "rank": "ADMIN"
...
``` 

We then need to get the ``player`` field, to access the rank. We do this by doing ``playerJ.get("player")`` and then getting the JsonObject. We can then access the ``rank`` field.

**Reminders**

* Response field ``success`` may be ``false``. If that's the case, an Exception will be thrown (which is an instance of ReflexianException). Always plan for the worst!
* In this case, all players have a rank field, but sometimes a user may not have that specific field (such as settings, etc).


### Caching

All players are cached for up to 2 minutes after being queried. This means you can always get the player's data, but it may be a few minutes outdated. 

You can see the last cache date by the ``lastCached`` field (currently shown to player requests). 

API Keys are also cached but do not impact your request unless rate-limited or blacklisted.

### Security

All requests are sent through ``HTTPS``. 

You are responsible for keeping your API Key safe. If your API Key is shared, you can join ``mc.reflexian.com`` and use ``/api new`` to generate a new unique Key (unless you are blacklisted, then you must wait until it expires). Banned players have their API Keys expired. 

For security questions or suggestions, email ``api@reflexian.com``