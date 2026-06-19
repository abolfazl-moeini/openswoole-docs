# Open Swoole Coroutine

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0
> Version: PHP: 7.1+ and OpenSwoole: 4.4.0+

## What is a coroutine?

A coroutine is like a user-mode thread. Low cost to create/switch/destroy. OpenSwoole handles I/O switching automatically.

Advantages:
- Write synchronous-style code, get async I/O performance
- No callback hell
- Built-in coroutine clients or use hooks for existing libs

## Available Methods (Co / OpenSwoole\Coroutine)

- create / go
- set
- run (for context)
- sleep, yield, resume, defer
- dnsLookup, gethostbyname, getaddrinfo, exec
- readFile, writeFile
- stats, list, getCid, getPcid, getContext, getElapsed, getBackTrace
- channel, waitGroup related via other classes
- cancel, select, map etc.

New in v26.2.0:
- Fiber context (native PHP Fiber backend + Xdebug)
- Reactor type selection (io_uring etc.)
- io_uring async file I/O
- Coroutine-safe exit()

## Basic Usage

```php
co::run(function() {
    go(function() { Co::sleep(1); echo "Done 1\n"; });
    go(function() { Co::sleep(1); echo "Done 2\n"; });
});
```

## Coroutine Context

Required. Automatically created in Server callbacks. Use `Co::run()` outside servers.

## Important Config

`max_coroutine` (default 3000) in Co::set or server config.

## Notices

- Globals and statics are shared (careful with state)
- Xdebug supported with fiber context in recent versions

See linked sub-pages for each API.
