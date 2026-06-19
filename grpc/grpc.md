# PHP GRPC Server and Client

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

GRPC is a high performance RPC framework.

Requires `composer require openswoole/grpc`

## Components

- GRPC Server
- GRPC Client
- GRPC Compiler (for .proto -> PHP stubs)

## Basic Example

See full .proto definition, service implementation, server registration with middleware, and client usage in the fetched content.

Server uses coroutines + hooks.

Client uses coroutine context.

See sub docs: /docs/grpc/server , /docs/grpc/client , /docs/grpc/grpc-compiler .
