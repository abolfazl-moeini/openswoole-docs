# Open Swoole Error Code

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

You can get the current error code with function `OpenSwoole\Util::getLastErrorCode()`. Optionally, you can translate the error code to be a error message with function `OpenSwoole\Util::getErrorMessage()`:

```php
<?php
echo OpenSwoole\Util::getLastErrorCode(OpenSwoole\Util::getLastErrorCode(), 9) . PHP_EOL;
echo OpenSwoole\Util::getErrorMessage(OpenSwoole\Constant::ERROR_MALLOC_FAIL, 9) . PHP_EOL;
```

## Linux Error Codes

(Truncated for brevity - see original for 1-153 standard errno table)

## OpenSwoole Error Codes

```
Number  Error Code  Description
501 OpenSwoole\Constant::ERROR_MALLOC_FAIL  malloc fail
502 OpenSwoole\Constant::ERROR_SYSTEM_CALL_FAIL     system call fail
503 OpenSwoole\Constant::ERROR_PHP_FATAL_ERROR      php fatal error
504 OpenSwoole\Constant::ERROR_NAME_TOO_LONG        name too long
505 OpenSwoole\Constant::ERROR_INVALID_PARAMS       invalid params
506 OpenSwoole\Constant::ERROR_QUEUE_FULL       queue full
700 OpenSwoole\Constant::ERROR_FILE_NOT_EXIST       file not exist
701 OpenSwoole\Constant::ERROR_FILE_TOO_LARGE       file too large
702 OpenSwoole\Constant::ERROR_FILE_EMPTY       file empty
703 OpenSwoole\Constant::ERROR_DNSLOOKUP_DUPLICATE_REQUEST      dnslookup duplicate request
704 OpenSwoole\Constant::ERROR_DNSLOOKUP_RESOLVE_FAILED     dnslookup resolve failed
705 OpenSwoole\Constant::ERROR_DNSLOOKUP_RESOLVE_TIMEOUT        dnslookup resolve timeout
706 OpenSwoole\Constant::ERROR_BAD_IPV6_ADDRESS     bad ipv6 address
707 OpenSwoole\Constant::ERROR_UNREGISTERED_SIGNAL      unregistered signal
1001 OpenSwoole\Constant::ERROR_SESSION_CLOSED_BY_SERVER        session closed by server
1002 OpenSwoole\Constant::ERROR_SESSION_CLOSED_BY_CLIENT        session closed by client
1003 OpenSwoole\Constant::ERROR_SESSION_CLOSING     session closing
1004 OpenSwoole\Constant::ERROR_SESSION_CLOSED      session closed
1005 OpenSwoole\Constant::ERROR_SESSION_NOT_EXIST       session not exist
1006 OpenSwoole\Constant::ERROR_SESSION_INVALID_ID      session invalid id
1007 OpenSwoole\Constant::ERROR_SESSION_DISCARD_TIMEOUT_DATA        session discard timeout data
1008 OpenSwoole\Constant::ERROR_OUTPUT_BUFFER_OVERFLOW      output buffer overflow
1009 OpenSwoole\Constant::ERROR_SSL_NOT_READY       ssl not ready
1010 OpenSwoole\Constant::ERROR_SSL_CANNOT_USE_SENFILE      ssl cannot use senfile
1011 OpenSwoole\Constant::ERROR_SSL_EMPTY_PEER_CERTIFICATE      ssl empty peer certificate
1012 OpenSwoole\Constant::ERROR_SSL_VEFIRY_FAILED       ssl vefiry failed
1013 OpenSwoole\Constant::ERROR_SSL_BAD_CLIENT      ssl bad client
1014 OpenSwoole\Constant::ERROR_SSL_BAD_PROTOCOL        ssl bad protocol
1201 OpenSwoole\Constant::ERROR_PACKAGE_LENGTH_TOO_LARGE        package length too large
1202 OpenSwoole\Constant::ERROR_DATA_LENGTH_TOO_LARGE       data length too large
2001 OpenSwoole\Constant::ERROR_TASK_PACKAGE_TOO_BIG        task package too big
2002 OpenSwoole\Constant::ERROR_TASK_DISPATCH_FAIL      task dispatch fail
3001 OpenSwoole\Constant::ERROR_HTTP2_STREAM_ID_TOO_BIG     http2 stream id too big
3002 OpenSwoole\Constant::ERROR_HTTP2_STREAM_NO_HEADER      http2 stream no header
3003 OpenSwoole\Constant::ERROR_HTTP2_STREAM_NOT_FOUND      http2 stream not found
4001 OpenSwoole\Constant::ERROR_AIO_BAD_REQUEST     Raio bad request
4002 OpenSwoole\Constant::ERROR_AIO_CANCELED        aio canceled
5001 OpenSwoole\Constant::ERROR_CLIENT_NO_CONNECTION        client no connection
5002 OpenSwoole\Constant::ERROR_SOCKET_CLOSED       socket closed
7001 OpenSwoole\Constant::ERROR_SOCKS5_UNSUPPORT_VERSION        socks5 unsupport version
7002 OpenSwoole\Constant::ERROR_SOCKS5_UNSUPPORT_METHOD     socks5 unsupport method
7003 OpenSwoole\Constant::ERROR_SOCKS5_AUTH_FAILED      socks5 auth failed
7004 OpenSwoole\Constant::ERROR_SOCKS5_SERVER_ERROR     socks5 server error
8001 OpenSwoole\Constant::ERROR_HTTP_PROXY_HANDSHAKE_ERROR      http proxy handshake error
8002 OpenSwoole\Constant::ERROR_HTTP_INVALID_PROTOCOL       http invalid protocol
8501 OpenSwoole\Constant::ERROR_WEBSOCKET_BAD_CLIENT        websocket bad client
8502 OpenSwoole\Constant::ERROR_WEBSOCKET_BAD_OPCODE        websocket bad opcode
8503 OpenSwoole\Constant::ERROR_WEBSOCKET_UNCONNECTED       websocket unconnected
8504 OpenSwoole\Constant::ERROR_WEBSOCKET_HANDSHAKE_FAILED      websocket handshake failed
9001 OpenSwoole\Constant::ERROR_SERVER_MUST_CREATED_BEFORE_CLIENT       server must created before client
9002 OpenSwoole\Constant::ERROR_SERVER_TOO_MANY_SOCKET      server too many socket
9003 OpenSwoole\Constant::ERROR_SERVER_WORKER_TERMINATED        server worker terminated
9004 OpenSwoole\Constant::ERROR_SERVER_INVALID_LISTEN_PORT      server invalid listen port
9005 OpenSwoole\Constant::ERROR_SERVER_TOO_MANY_LISTEN_PORT     server too many listen port
9006 OpenSwoole\Constant::ERROR_SERVER_PIPE_BUFFER_FULL     server pipe buffer full
9007 OpenSwoole\Constant::ERROR_SERVER_NO_IDLE_WORKER       server no idle worker
9008 OpenSwoole\Constant::ERROR_SERVER_ONLY_START_ONE       server only start one
9009 OpenSwoole\Constant::ERROR_SERVER_SEND_IN_MASTER       server send in master
9010 OpenSwoole\Constant::ERROR_SERVER_INVALID_REQUEST      server invalid request
9011 OpenSwoole\Constant::ERROR_SERVER_WORKER_EXIT_TIMEOUT      server worker exit timeout
10001 OpenSwoole\Constant::ERROR_CO_OUT_OF_COROUTINE        coroutine out of coroutine
10002 OpenSwoole\Constant::ERROR_CO_HAS_BEEN_BOUND      coroutine has been bound
10003 OpenSwoole\Constant::ERROR_CO_MUTEX_DOUBLE_UNLOCK     coroutine mutex double unlock
10004 OpenSwoole\Constant::ERROR_CO_BLOCK_OBJECT_LOCKED     coroutine block object locked
10005 OpenSwoole\Constant::ERROR_CO_BLOCK_OBJECT_WAITING        coroutine block object waiting
10006 OpenSwoole\Constant::ERROR_CO_YIELD_FAILED        coroutine yield failed
10007 OpenSwoole\Constant::ERROR_CO_GETCONTEXT_FAILED       coroutine getcontext failed
10008 OpenSwoole\Constant::ERROR_CO_SWOOLEAPCONTEXT_FAILED      coroutine swapcontext failed
10009 OpenSwoole\Constant::ERROR_CO_MAKECONTEXT_FAILED      coroutine makecontext failed
10010 OpenSwoole\Constant::ERROR_CO_IOCPINIT_FAILED     coroutine iocpinit failed
10011 OpenSwoole\Constant::ERROR_CO_PROTECT_STACK_FAILED        coroutine protect stack failed
10012 OpenSwoole\Constant::ERROR_CO_STD_THREAD_LINK_ERROR       coroutine std thread link error
10013 OpenSwoole\Constant::ERROR_CO_DISABLED_MULTI_THREAD       coroutine disabled multi thread
```

Full updated list available in the predefined-constants and source code.
