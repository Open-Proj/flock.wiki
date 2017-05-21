# Server
## Entry Point
The entry point for the server program is in `server/main.go`. This file contains a main method. In this method an `AppContext` 
structure is created with all the required values (See the server routing section of this file for more detail on 
`AppContext`).

After the `AppContext` has been created a new `HandlerLoader` is created. This specific `HandlerLoader` is implemented in 
`server/handlers/handlers.go`. The goal of the `HandlerLoader` interface is to bootstrap a series of handlers onto an `http.ServeMux` 
without having to worry about the handlers themselves.

After the `HandlerLoader` is created it's `Load()` method is called (which registers all of our applications HTTP Handlers 
with the provided `http.ServeMux`) we call `http.ListenAndServe` to start serving our registered handlers with the Golang 
HTTP stack.

## Routing
This section discusses the contents of `server/handlers/handlers.go`.  

The most important method in this file is the `Load` function for the `Loader`. This is the method that gets called to 
register all the application handlers with the provided `http.ServeMux`. 

Several helper functions including `registerDir`, `registerFile` and `registerEndpoint` are provided.

### Endpoint Handlers
The meat of the Squad Up routing system comes into play with the `registerEndpoint` method. This method allows you to 
implement a simpler version of an `http.Handler` called an `EndpointHandler`.
 
 All you have to do to implement an `EndpointHandler` is create a struct which implements the method:     
 
 ```
 Serve (ctx *models.AppContext, r *http.Request) (interface{}, *models.APIError)
 ```
 
 Then every time the url you registered your handler for gets a request the `Serve` method is called. The routing system 
 expects an `EndpointHandler` to return an interface to marshall and send to the client and a reference to an error. This 
 allows one to program HTTP routes with much ease.

