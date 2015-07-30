Welcome to the VerySimpleRest wiki!

# Summary

The purpose of VerySimpleRest is, as you've probably guessed, to be very simple in both usage and implementation.

It was born from playing around with looking for a REST server at work and wanting something requiring little maintenance while meeting a few requirements. However, I kept running into either solutions that were too complicated or simple solutions that I wasn't sure had what I really needed: asynchronous server-side response handling. Eventually the problem at work was solved by simplifying one of the more complicated solutions but I decided in my free time to come from the other direction and implement what I would have wanted completely from scratch.

Thus I've built this simple Server + Client combo which uses the built-in `com.sun.net.httpserver.HttpServer` to power the HTTP server and `java.net.HttpURLConnection` to power the HTTP client.

# Features

What I specifically wanted for my own projects:

* Support for Java Lambdas to tie functions to HTTP URLs.
* Support for Java Annotations to tie Classes to HTTP REST URLs.
* A REST client that consumers parameters to fill in REST URLs.
* A REST server that automatically starts/stops when REST handlers are added/removed.
* Jackson-Databind to handle conversion of simple data objects to/from JSON.
* Support for asynchronous server-side HTTP handling.

Example usages of these features can be seen in **test/ekraft/verysimplerest/examples/** which contain the following classes (inspired by QBIT examples):

* **RestMain.java** The main class which loads all examples and turns on debug mode so that unhandled HTTP URLs will be responded to with a list of valid URLs.
* **TodoItem.java** A simple Java data object to demonstrate passing of a complicated object.
* **ExampleRestServiceBase.java** An example of a base class to demonstrate how annotation-based REST URLs are calculated using Java inheritance.
* **AnnotationTodoRestService.java** An example of an annotation-based REST service.
* **AsyncAnnotationTodoService.java** An example of a server-side asynchronous annotation-based REST service.
* **LambdaTodoRestService.java** An example of a lmabda-based REST service.
* **AsyncLambdaTodoService.java** An example of a server-side asynchronous lambda-based REST service.

If you run the examples you can stop them by either killing the Java process or going to the "/shutdown" URL on the example rest server (port 8080). I've primarily played with the server by using the Linux CURL command but an simple HTTP utility should suffice.

It's possible these classes don't represent the best way to implement these REST services but these are what I was going for. For annotation-based services I wanted the Method objects to be statically defined so that you can simply pass the Method into the RestClient on the client side. Since Lambdas don't naturally apply to classes I defined Strings for the URLs and a **register** helper method for the class.

# Annotation-based REST

Annotation-based REST uses Java reflection to determine return types, parameters, and REST properties. For REST URL information it uses portions of Javax.ws.rs-api, specifically the annotations:

* GET
* PUT
* POST
* DELETE
* Path

To properly construct a REST service using annotations and VerySimpleRest you must meet two basic requirements:

* You need a Class with a Path annotation to define at least a portion of the HTTP URL.
* You need at least one Method with a Path, GET, PUT, POST, or DELETE annotation.

The full REST URL will be calculated by looking at all of the Path annotations on the Method, the Class, and any annotated Super Classes. For example, in **AnnotationTodoRestService.java** mentioned above, if we take the Method I called GET_ID, it's URL is constructed by the following Path annotations:

* `Path("*")` on the `get(int id)` Method itself
* `Path("todo")` on the **AnnotationTodoRestService.java** Class
* `Path("services")` on the **ExampleRestServiceBase.java** Super Class

Thus, the full URL is "/services/todo/*". The Java Method is allowed to have as many HTTP method annotations so a single Method can be accessed via the HTTP GET, PUT, POST, and DELETE methods. If none are specified (IE the Method was annotated solely with the Path annotation) then GET will be assumed.

Some detected parameters will be treated specially. `java.util.function.Consumer` will come into play for Asynchronous handling while `RestUrlParameters` will come into play when passing parameters through the URL. See "Parameters" below.

# Asynchronous Annotation-based REST

Server-side asynchronous Methods will be automatically detected via their Method signature as a natural part of annotation-based REST calculations. You only need to make the Method's return type void and make the final parameter be of type `java.util.function.Consumer`. The annotation HTTP handler will determine the return type as being of the Parameterized Type of the Consumer.

# Lambda-based REST

Lambda-based REST is much simpler since there's no reflection involved. You need only have a given URL + HTTP method respond with an `HttpRequestHandler`. However, the **RestServer.java** includes convenience functions to make this even easier. For example, `Runnable` (no return types) will just return "True" when they finish running. A function with no parameters but a return type can be understood to just feed the returned value into the `HttpRequest`. Or, if you want to pull variables and manually respond you can just deal with the `HttpRequest` object directly.

# Asynchronous Lambda-based REST

Technically the lambda-based REST is already asynchronous, you just need to pass around the `HttpRequest`.

# Parameters

The RestClient can take either a String for the URL or it can calculate the URL using reflection when passed a Method (for annotation-based REST). It understands that an HTTP URL is composed of components separated by slashes and so, when given a list of parameters, it can consume those parameters in order to fill in wild cards in the URL. They can take the form of `*` or `{name}` (with **name** replaced by anything of your choice). You can conceptually think of the two as "unnamed" and "named" items.

For example, in **AnnotationTodoRestService.java** we have the GET_ID example with the full URL of "/services/todo/*". If we make a call to it like so:

`restClientInstance.get(AnnotationTodoRestService.GET_ID, 12345)`

The RestClient instance will see the \* in the URL and consume the 12345 to create the final URL "/services/todo/12345".

In **AsyncAnnotationTodoService.java** there is a similar example for its GET_ID which will take the full URL of "/services/async/{id}" and create the final URL "/services/async/12345/". So, on the client-side, there's no difference between the two.

On the server-side the difference between named and unnamed can begin to come into play. The server also understands when components of the URL and named and unnamed values and will internally store them differently with named parameters being put into a Map and both named and unnamed being put into an Array.

Annotation-based REST will automatically attempt to populate Method parameters with REST URL parameters and then it will begin consuming the HTTP method body. However, if your annotation-based REST Method has a `RestUrlParameters` parameter then the `RestUrlParameter` object will be passed directly into the method and you can ask for a REST URL parameter by name.

Lambda-based REST will make the REST URL parameters accessible through the `HttpRequest` parameter. You can get the `RestUrlParameter` object itself or call it indirectly through `HttpRequest` helper methods.

# RestException

In other to better handle unexpected exceptions in the server-side threads (so that the client is properly communicated to) I created a simple `RuntimeException` called `RestException`. It's only really worth noting here because if you pass a Consumer into the `RestException.setHandler()` method then that will allow you to handle `RestExceptions` in the way you want. For example, maybe you want to simply `printStackTrace()`, or perhaps you want to throw into Log4J, maybe you even want to grab exceptions in unit tests.

# Other Implementations

If you want to extend the rest server to handle REST interfaces determined by other means then you just need to extend the `RestHttpHandler` Class.

Its Parameterized Type is whatever object you would use to handle an HTTP URL. In my annotation-based REST this is the Method that I will eventually invoke. In my lambda-based REST this is the `HttpRequestHandler` that I will eventually call to handle the `HttpRequest` I construct.

The `String getPath()` function is the base path that your `RestHttpHandler` will respond to. For example, all of my synchronous annotation-based REST calls will be at "/services/todo/" so that is what is returned for the `AnnotationHttpHandler` instance for `AnnotationTodoRestService`. The `LambdaHttpHandler` simply returns "/" because all lambdas go through it and so could all be based off of the root URL.

The most important abstract method to implement, `handle`, has four parameters:

* `HttpExchange` which is part of `com.sun.net.httpserver.HttpServer` and is how responses are constructed.
* `T` which is whichever object you need to determine how to handle the request.
* `RestUrlParameters` which are the parameters passed in the REST HTTP URL.
* `String` which is the raw method body.

If you need to take out current implementations, some potential gotchas to keep in mind:

* There is a circular dependency between `RestServer` and `RestHttpHandler`. The debug stuff can be taken out, but the `RestHttpHandler` passes on the handling of timeouts to the `RestServer`. (This could be moved somewhere else.)
* `RestServer` contains one `LambdaHttpHandler` internally and lmabda-based REST is handled by the `RestServer` passing them to the `LambdaHttpHandler`. Meanwhile, annotation-based REST is handled by having multiple `AnnotationHttpHandler`s registered. If you attempt to register an `Object` with the `RestServer` it will attempt to wrap it with an `AnnotationHttpHandler`.