### Dependency

#### maven
```xml
<dependency>
    <groupId>ch.viascom.groundwork</groupId>
    <artifactId>foxhttp</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

#### gradle
```
compile 'ch.viascom.groundwork:foxhttp:1.0-SNAPSHOT'
```

### How to use

#### Get-Request with FoxHttp
```java
FoxHttpResponse foxHttpResponse = new FoxHttpRequestBuilder("http://httpbin.org/get").build().execute();
System.out.println(foxHttpResponse.toString(true));
```

#### Post-Request with FoxHttp
```java
FoxHttpResponse foxHttpResponse = new FoxHttpRequestBuilder("http://httpbin.org/post", RequestType.POST)
        .setRequestBody(new RequestStringBody("Request-Body", ContentType.DEFAULT_TEXT))
        .build()
        .execute();
System.out.println(foxHttpResponse.toString(true));
```