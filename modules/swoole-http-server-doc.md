# OpenSwoole HTTP Server

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

`OpenSwoole\HTTP\Server` extends `OpenSwoole\Server`. Complete HTTP server implementation.

CLI only.

## Quick Start

```php
<?php
$server = new OpenSwoole\HTTP\Server("127.0.0.1", 9501);

$server->set([ 'worker_num' => 4 ]);

$server->on("Start", function($server) { ... });

$server->on('Request', function(OpenSwoole\Http\Request $request, OpenSwoole\Http\Response $response) {
    $response->header("Content-Type", "text/html");
    $response->end('<h1>Hello World!</h1>');
});

$server->start();
```

## Key Differences from Base Server

- Uses `on('Request')` instead of connect/receive.
- Provides typed `Request` and `Response` objects.
- Supports static files, HTTP2 (with config), cookies, sessions via userland or core.

## HTTP2

Requires --enable-http2 and SSL + open_http2_protocol.

## Performance

High performance (tens to hundreds of K req/sec depending on hardware).

## Nginx Proxy

Recommended in production for TLS termination, static assets, load balancing, etc. Example nginx config provided in full docs.

Full methods largely inherited from Server + HTTP specific request/response handling.
