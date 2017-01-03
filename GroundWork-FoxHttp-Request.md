# Request

### Structure of a FoxHttpRequest
The FoxHttpRequest is the main element of every request. It stores all needed information of the request itself. You can imagine it as tab in your browser. Beside FoxHttpRequest there's FoxHttpClient which stores all information needed across all requests. You can imagine it as your browser or context in which your request runs.

## Standard request
### How can I configurate a request?
To configurate a standard request in FoxHttp you can create a new instance of `FoxHttpRequest` and then access its methods to configurate. To get execute the request and get a response you have to call the `.execute()` method. This will return a non type save `FoxHttpResponse`. If you want a type save response you have to define a generic on the request and response (example: `FoxHttpRequest<User> foxHttpRequest = new FoxHttpRequest<>();` and `FoxHttpResponse<User>`).

```java
FoxHttpRequest foxHttpRequest = new FoxHttpRequest();
foxHttpRequest.setUrl(new URL("http://httpbin.org/get"));
FoxHttpResponse response = foxHttpRequest.execute();
System.out.println(response.toString(true));
```

## Request builder
### How can I configurate a request?
IF you want to use the request builde you need to create a new instance of it. On this request builder instance you have now the possibility to use the method chaining pattern to set your configuration. To get your request object you have to call the `.build()` method. After that the process is the same as it is for the standard request.

_This example is type save_
```java
FoxHttpRequestBuilder<PostResponse> requestBuilder = new FoxHttpRequestBuilder<>("http://httpbin.org/post", RequestType.POST).setRequestBody(new RequestStringBody("Request-Body", ContentType.DEFAULT_TEXT));
FoxHttpRequest<PostResponse> foxHttpRequest = requestBuilder.build();
```