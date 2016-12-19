## What are interceptors?
Interceptors are use to execute code at a specific point during a request.<br/>
FoxHttp knows 6 different interceptors:
* RequestInterceptor
* RequestHeaderInterceptor
* RequestBodyInterceptor
* ResponseCodeInterceptor
* ResponseBodyInterceptor
* ResponseInterceptor

### Where are these points?
![Interceptor-Image](https://raw.githubusercontent.com/wiki/Viascom/groundwork/Interceptors.png)

### How do I use a interceptor?
Every interceptor has a `public void onIntercept(InterceptorContext context) throws FoxHttpException;` method. 
The `InterceptorContext` depends on the used interceptor. The context is use to read and write from the request/response.<br/><br/>
All interceptors are stored in the FoxHttpClient. They can be added easy by the `registerFoxHttpInterceptor` method in the FoxHttpClientBuilder.

### Which interceptor should I use for what?
The following list should give a idea which interceptor is used for what.

#### RequestInterceptor
* Set a global query parameter.
* Change the url based on a rule.

#### RequestHeaderInterceptor
* Set a product specific header.
* Change already set headers.

#### RequestBodyInterceptor
* Encrypt the serialized body (an example of a symple [XOR-Interceptor](https://github.com/Viascom/groundwork/wiki/GroundWork-FoxHttp-Examples#interceptor-xor-encrypt-body)).
* Calculate a checksume of the serialized body.

#### ResponseCodeInterceptor
* Throw an exception if the response code is 500.

#### ResponseBodyInterceptor
* Decrypt the serialized body.

#### ResponseInterceptor
* Change request meta data.
* Log the response.
* Save the response to a database.