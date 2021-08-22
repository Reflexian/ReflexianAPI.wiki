### Step 1 - Maven

Add this to your maven pom.xml, replacing ``VERSION`` with the JitPack version below.

[![](https://jitpack.io/v/Reflexian/ReflexianAPI.svg)](https://jitpack.io/#Reflexian/ReflexianAPI)

```xml
<repositories>
    <repository>
        <id>reflexian-repo</id>
        <url>https://repository.reflexian.com/releases/</url>
    </repository>
</repositories>
	
<dependencies>
    <dependency>
        <groupId>com.reflexian</groupId>
        <artifactId>publicapi</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>	

```

Double-check you have the following dependencies, as they are a requirement:

* Google Gson library
* Apache HttpClient

### Step 2 - Instancing

Create an instance of ReflexianAPI on startup, this will be used universally in your project.

``Replace <API KEY HERE> with your API Key.``
```java
    private static ReflexianAPI reflexianAPI;
    
    public static void main(String[] args) {
        reflexianAPI = new ReflexianAPI("<API KEY HERE>");
    }
```
**TIP** Make sure you have your API key, found on ``mc.reflexian.com`` by using /api

All API responses are in JSON.

#### All set? You can now move on!