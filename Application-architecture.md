# Application architecture

## General architecture

The server is written in Java, using `com.sun.net.httpserver` package. An `HttpServer`object is created. Another object implements the `HttpHandler` interface. It is used to receive incoming POST requests. Request serialization is handled by `HttpServer`.

## Detailed architecture

Main class is `Server`.

`PostHandler`implements the `HttpHandler` interface. 

`DecodeJson` decodes various JSON documents that can be received. Currently, only decoding of _presence_ and _track_ data is performed. But it's easy to implement decoding of other types of documents.

Tests (unit tests and functional tests) are provided in `municserver/test` folder.

## Important

This server is not a production grade one. It aims at demonstrating how to decode JSON documents sent by CloudConnect webhook.