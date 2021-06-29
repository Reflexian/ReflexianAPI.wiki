## **The licenses API is not released yet.**

## Utilizing the Licenses API

### Security
- Default API Keys are limited to 100 requests per minute and 5 total active licenses.
- License queries without an api key are limited to 60 requests per minute (1 request per second).
- License queries are cached for 2 minutes unless modified by our support team.
- License API Keys are different from the Reflexian API Keys.

## Introduction

You’ve found the Reflexian Licenses Developer Documentation! This page is dedicated to those that want to protect their work with licenses, preventing unwanted scams and client problems. Whether you're looking to secure your application or experiment with our API, we have a little something for everyone. 

All of our documentation is on [GitHub](https://github.com/reflexian/reflexianapi) and we <3 corrections and improvements!


## License API Usage

Our License API is web based, meaning you will require a RESTClient or our [Java Wrapper](https://api.reflexian.com) to utilize. 

### Generating an API Key
Join our [Discord Server](https://discord.gg/s8x53ZhsQx) and execute the command ``/api license``.
You will be given a unique API Key. **DO NOT SHARE THIS!**

Your API Key will be used to secure each of your licenses. Each license gets it's own UUID, so you only need the license UUID to check the status of a license. Your API Key is used to add, edit and remove your licenses.

### Authentication

To authorize your queries to edit, list, create or remove licenses, we require an API Key. Authorization is very simple.

Add a header to the request with the following value:
``reflexian-api``:``<your api key>``

Now on every api query, you'll be authenticated! 


# Sending Requests

All request bodies are in JSON

### Get License
**GET** ``api.reflexian.com/api/v1/licenses/{license.uuid}``
Get a license with that uuid, does not require an API Key. ``Returns License as Json``

### Get All Licenses
**GET** ``api.reflexian.com/api/v1/licenses/``
Get all licenses you own, requires an API Key. ``Returns License Json Array``

### Create a license
**POST** ``api.reflexian.com/api/v1/licenses/`` 
Create a new license
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>record</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#record-object" rel="noreferrer noopener" target="_blank"><span>record object</span></a></td>
         <td>record of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>client</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#client-object" rel="noreferrer noopener" target="_blank"><span>client object</span></a></td>
         <td>client of the license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>product</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#product-object" rel="noreferrer noopener" target="_blank"><span>product object</span></a></td>
         <td>product of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>information</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#information-object" rel="noreferrer noopener" target="_blank"><span>information object</span></a></td>
         <td>information for the license</td>
         <td>true</td>
      </tr>
    </tbody>
</table>

### Delete a license
**DELETE** ``api.reflexian.com/api/v1/licenses/`` Delete a license with uuid, requires an API Key.
```json
{
  "uuid":"{license.uuid}"
}
```

### Edit a license
**PATCH** ``api.reflexian.com/api/v1/licenses/{license.uuid}`` Edit a license with uuid, requires an API Key.
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>record</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#record-object" rel="noreferrer noopener" target="_blank"><span>record object</span></a></td>
         <td>record of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>client</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#client-object" rel="noreferrer noopener" target="_blank"><span>client object</span></a></td>
         <td>client of the license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>product</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#product-object" rel="noreferrer noopener" target="_blank"><span>product object</span></a></td>
         <td>product of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>information</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#information-object" rel="noreferrer noopener" target="_blank"><span>information object</span></a></td>
         <td>information for the license</td>
         <td>true</td>
      </tr>
    </tbody>
</table>

That's all for the documentation.

## License Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>record</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#record-object" rel="noreferrer noopener" target="_blank"><span>record object</span></a></td>
         <td>record of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>client</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#client-object" rel="noreferrer noopener" target="_blank"><span>client object</span></a></td>
         <td>client of the license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>product</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#product-object" rel="noreferrer noopener" target="_blank"><span>product object</span></a></td>
         <td>product of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>information</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#information-object" rel="noreferrer noopener" target="_blank"><span>information object</span></a></td>
         <td>information for the license</td>
         <td>true</td>
      </tr>
    </tbody>
</table>   

Example License without descriptive inputs 
```java
{
    "record":{...},
    "client":{...},
    "product":{...},
    "information":{...}
}
```
Example License with descriptive inputs
```json
{
    "record": {
        "blacklisted": false,
        "blacklistReason": "N/A"
    },
    "client": {
        "discordId": "9999999999999",
    },
    "product": {
        "type": "Discord Bot",
        "description": "Logging discord bot",
        "version": "N/A",
        "pricing": {
            "price": 400,
            "currency": "usd",
            "method": "PayPal"
        },
    },
    "information": {
        "information": "Full details at www.website.com"
    }
}
```


### Record Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>blacklisted</td>
         <td>boolean</td>
         <td>if the license is blacklisted / expired</td>
         <td>true</td>
      </tr>
      <tr>
         <td>blacklistedReason</td>
         <td>string</td>
         <td>reason why the license is blacklisted</td>
         <td>true</td>
      </tr>

  </tbody>
</table>

### Client Object
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>discordId</td>
         <td>number</td>
         <td>id of the client's discord</td>
         <td>false</td>
      </tr>
      <tr>
         <td>minecraftUuid</td>
         <td>string</td>
         <td>uuid of the client's minecraft account</td>
         <td>false</td>
      </tr> 
      <tr>
         <td>discordTag</td>
         <td>string</td>
         <td>username and numbers of the client's discord account</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Product Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>type</td>
         <td>string</td>
         <td>type of product, can be anything</td>
         <td>true</td>
      </tr>
      <tr>
         <td>description</td>
         <td>string</td>
         <td>description of product</td>
         <td>true</td>
      </tr> 
      <tr>
         <td>version</td>
         <td>string</td>
         <td>version of product</td>
         <td>true</td>
      </tr>  
      <tr>
         <td>dateStart</td>
         <td>long</td>
         <td>time in epoch when the license becomes valid</td>
         <td>false</td>
      </tr>
      <tr>
         <td>dateEnd</td>
         <td>long</td>
         <td>time in epoch when the license becomes void</td>
         <td>false but requires dateStart</td>
      </tr>
      <tr>
         <td>pricing</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#pricing-object" rel="noreferrer noopener" target="_blank"><span>pricing object</span></a></td>
         <td>the pricing object for license</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Information Object
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>type</td>
         <td>object</td>
         <td>any additional information, may be anything</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Pricing Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>price</td>
         <td>double</td>
         <td>cost for product</td>
         <td>true</td>
      </tr>
      <tr>
         <td>currency</td>
         <td>string</td>
         <td>currency slug</td>
         <td>true</td>
      </tr>
      <tr>
         <td>method</td>
         <td>string</td>
         <td>payment method</td>
         <td>true</td>
      </tr>
    </tbody>
</table>