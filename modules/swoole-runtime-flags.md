# OpenSwoole Runtime Hook Flags

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

## What are coroutine hooks?

Runtime Hooks allow OpenSwoole to listen for internal PHP API calls, take control and execute your code in a non-blocking way, allowing us to use well known and tested libraries like the PDO extension or the CURL library.

The benefit of using hooks is it allows us to use existing PHP ecosystem tools and libraries and not force us to use any coroutine specific clients.

When hooks are enabled, OpenSwoole will take care of the coroutine scheduling for you under the hood.

Hooks are required to run inside a coroutine context (Co::run or inside Server request callbacks).

## Coroutine Hooks vs. Coroutine Clients

Hooks are the recommended modern way. Old coroutine clients (pre-hooks) are no longer recommended.

## Supported Libraries (with hooks)

* Redis (phpredis / predis)
* MySQL (mysqlnd) - PDO and MySQLi
* PHP SOAP
* file_get_contents, fopen, stream I/O
* stream_socket_client, fsockopen
* CURL (libcurl)
* Many more stream based

Not supported (use dedicated coroutine clients):
* libmysqlclient MySQL
* MongoDB
* Some pdo_*

## Hook Flags

OpenSwoole\Runtime::HOOK_ALL (recommended)
HOOK_TCP | HOOK_UNIX | HOOK_UDP | HOOK_SSL | HOOK_SLEEP | HOOK_FILE | HOOK_STREAM_FUNCTION | HOOK_BLOCKING_FUNCTION | HOOK_PROC | HOOK_CURL | HOOK_NATIVE_CURL | HOOK_SOCKETS | etc.

## Enabling

```php
OpenSwoole\Runtime::enableCoroutine(true, OpenSwoole\Runtime::HOOK_ALL);

// or via Co::set
Co::set(['hook_flags' => OpenSwoole\Runtime::HOOK_ALL]);
```

Must be called early, before any server or Co::run.

Use bitwise | or ^ to combine/exclude.

See full page for dynamic flag changes and Scheduler usage.
