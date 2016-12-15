# FoxHttp Examples


### GET-Request
```java
FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setUrl(new URL("http://httpbin.org/get"));
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getResponseDebugOutString(true));
```

***

### GET-Request with Query
_Query parameters are key-value pairs after the url.<br/><br/>
Example:<br/>
http://httpbin.org/get?key=value&key2=value2_
```java
FoxHttpRequestQuery requestQuery = new FoxHttpRequestQuery();
requestQuery.addQueryEntry("project","groundwork");
requestQuery.addQueryEntry("id","123-456-789");

FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setUrl(new URL("http://httpbin.org/get"));
foxHttpRequest.setRequestQuery(requestQuery);
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getStringBody());
```

***

### GET-Request with Header
```java
FoxHttpRequestHeader requestHeader = new FoxHttpRequestHeader();
requestHeader.addHeader("Client-Id","123-456-789");

FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setUrl(new URL("http://httpbin.org/get"));
foxHttpRequest.setRequestHeader(requestHeader);
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getStringBody());
```

***

### GET-Request with BasicAuth
_The FoxHttpAuthorizationScope in this example contains wildcards (*), so it matches http and https as well as every addition after basic-auth/_
```java
FoxHttpClient foxHttpClient = new FoxHttpClient();
BasicAuthAuthorization basicAuthAuthorization = new BasicAuthAuthorization("user", "passwd");
FoxHttpAuthorizationScope foxHttpAuthorizationScope = FoxHttpAuthorizationScope.create("*://httpbin.org/basic-auth/*", RequestType.GET);

foxHttpClient.getFoxHttpAuthorizationStrategy().addAuthorization(foxHttpAuthorizationScope, basicAuthAuthorization);

FoxHttpRequest foxHttpRequest = new FoxHttpRequest(foxHttpClient);
foxHttpRequest.setUrl(new URL("http://httpbin.org/basic-auth/user/passwd"));
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getStringBody());
```

***

### POST-Request with String body
```java
FoxHttpRequestBody requestBody = new RequestStringBody("Request-Body", ContentType.DEFAULT_TEXT);

FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setUrl(new URL("http://httpbin.org/post"));
foxHttpRequest.setRequestType(RequestType.POST);
foxHttpRequest.setRequestBody(requestBody);
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getStringBody());
```

***

### POST-Request with Object body

User-Object (_uses Project Lombok_)
```java
@Data
public class User implements Serializable {
    private String username = "foxhttp@viascom.ch";
    private String firstname = "Fox";
    private String lastname = "Http";
}
```

Request
```java
User user = new User();

FoxHttpClient foxHttpClient = new FoxHttpClient();
//Use built-in Gson-Parser to serialize the request object as json
foxHttpClient.setFoxHttpRequestParser(new GsonParser()); 

FoxHttpRequestBody requestBody = new RequestObjectBody(user);

FoxHttpRequest foxHttpRequest = new FoxHttpRequest(foxHttpClient);
foxHttpRequest.setUrl(new URL("http://httpbin.org/post"));
foxHttpRequest.setRequestType(RequestType.POST);
foxHttpRequest.setRequestBody(requestBody);
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.getStringBody());
```

***

### POST-Request with Object body and Object response

User-Object (_uses Project Lombok_)
```java
@Data
public class User implements Serializable {
    private String username = "foxhttp@viascom.ch";
    private String firstname = "Fox";
    private String lastname = "Http";
}
```

Request
```java
User user = new User();

FoxHttpClient foxHttpClient = new FoxHttpClient();
//Use built-in Gson-Parser to serialize the request object as json
foxHttpClient.setFoxHttpRequestParser(new GsonParser());
//Use built-in Gson-Parser to deserialize the response object from json
foxHttpClient.setFoxHttpResponseParser(new GsonParser());

FoxHttpRequestBody requestBody = new RequestObjectBody(user);

FoxHttpRequest<User> foxHttpRequest = new FoxHttpRequest<>(foxHttpClient);
foxHttpRequest.setUrl(new URL("http://httpbin.org/post"));
foxHttpRequest.setRequestType(RequestType.POST);
foxHttpRequest.setRequestBody(requestBody);
FoxHttpResponse<User> response = foxHttpRequest.execute();

//Use the function getParsedBody() to the response as object
User responseUser = response.getParsedBody(User.class);

System.out.println(responseUser.getUsername());
```

***

### GET-Request read image
```java
FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setRequestType(RequestType.GET);
foxHttpRequest.setUrl(new URL("http://httpbin.org/image/png"));
FoxHttpResponse foxHttpResponse = foxHttpRequest.execute();

final Path destination = Paths.get("/path/to/the/image/location/FoxHttp.png");
try (final InputStream in = foxHttpResponse.getInputStreamBody()) {
    Files.copy(in, destination);
}
```

***

### Builder GET-Request
```java
FoxHttpResponse foxHttpResponse = new FoxHttpRequestBuilder("http://httpbin.org/get").build().execute();
System.out.println(foxHttpResponse.getStringBody());
```

***

### Builder POST-Request
```java
FoxHttpResponse foxHttpResponse = new FoxHttpRequestBuilder("http://httpbin.org/post", RequestType.POST)
        .setRequestBody(new RequestStringBody("Request-Body", ContentType.DEFAULT_TEXT))
        .build()
        .execute();
System.out.println(foxHttpResponse.getStringBody());
```