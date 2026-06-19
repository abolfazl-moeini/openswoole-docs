# Predefined Constants of OpenSwoole

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

## Version Constants

[OpenSwoole\Constant::VERSION] => '26.2.0'
[OpenSwoole\Constant::VERSION_ID] => 260200
[OpenSwoole\Constant::MAJOR_VERSION] => 26
[OpenSwoole\Constant::MINOR_VERSION] => 2
[OpenSwoole\Constant::RELEASE_VERSION] => 0
[OpenSwoole\Constant::EXTRA_VERSION] => ''

## Feature Flags

[OpenSwoole\Constant::HAVE_COMPRESSION] => 1
[OpenSwoole\Constant::HAVE_ZLIB] => 1
[OpenSwoole\Constant::HAVE_BROTLI] => 1
[OpenSwoole\Constant::USE_HTTP2] => 1
[OpenSwoole\Constant::USE_POSTGRES] => 1

## Socket Types

SOCK_TCP = 1, SOCK_TCP6, SOCK_UDP, SOCK_UDP6, SOCK_UNIX_DGRAM, SOCK_UNIX_STREAM, etc.
Also TCP/UDP/UNIX_* aliases.

## SSL Methods

Many SSL*, TLS*, DTLS* method constants.

## Error Codes

Full ERROR_* map (see also swoole-error-code.md for descriptions)

## Trace / Log Constants

TRACE_SERVER, TRACE_CLIENT, ... TRACE_ALL

LOG_DEBUG to LOG_NONE , LOG_ROTATION_*

## Reactor Types (v26+)

OPENSWOOLE_EPOLL = 1
OPENSWOOLE_KQUEUE = 2
OPENSWOOLE_POLL = 3
OPENSWOOLE_SELECT = 4
OPENSWOOLE_IO_URING = 5

## Socket / Coroutine Client constants

EVENT_READ / WRITE , MSG_* flags, SHUT_*

## HTTP Client / HTTP2 constants

## Lock Types

FILELOCK, MUTEX, SEM, RWLOCK

## Runtime Hook Flags

HOOK_TCP, HOOK_UDP, ... (many)

(The full exhaustive list from the docs page is preserved in the original crawl. Key ones are listed above for quick reference. For AI use, refer to source for bitmasks and exact values.)
