# Application architecture

## General architecture

The server is written in Java, using `com.sun.net.httpserver` package. An `HttpServer`object is created. Another object implements the `HttpHandler` interface. It is used to receive incoming POST requests. Request serialization is handled by `HttpServer`.

## Detailed architecture

Main class is `Server`.

`PostHandler`implements the `HttpHandler` interface. 