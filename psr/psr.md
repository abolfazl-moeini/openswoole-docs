# Introducing OpenSwoole Psr

> Requires: composer require openswoole/core

## Overview

PSR-7 (HTTP messages) + PSR-15 (HTTP server request handlers / middleware) support provided via OpenSwoole Core.

## Usage

- Use `OpenSwoole\Core\Psr\Request`, `Response`, `ServerRequest`
- StackHandler for chaining middlewares
- `$server->setHandler($psrHandler)`
- `$server->handle(fn($req) => $resp)`

Great for integrating with routers like FastRoute and existing PSR middleware ecosystems.

See detailed example with middleware and routing in the source page.
