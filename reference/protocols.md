# Open Swoole Protocols

Supported protocols (server & client side):

**Servers**:
- TCP/UDP: OpenSwoole\Server
- HTTP/HTTP2: OpenSwoole\HTTP\Server
- WebSocket: OpenSwoole\WebSocket\Server
- MQTT
- GRPC
- PSR HTTP handler

**Clients** (mostly coroutine):
- TCP/UDP Client
- HTTP / WS / HTTP2 Client
- Redis, MySQL, Postgres (via hooks or dedicated)
- GRPC Client
- FastCGI etc.
