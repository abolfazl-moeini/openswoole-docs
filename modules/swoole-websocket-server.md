# WebSocket Server

Full-duplex persistent connection protocol on top of TCP (often on 80/443).

Use cases: realtime dashboards, gaming, chat, notifications.

## Quick Example

```php
$server = new OpenSwoole\WebSocket\Server("0.0.0.0", 9502);

$server->on("Start", function($server){ ... });

$server->on('Open', function($server, $req){
    $server->tick(1000, fn() => $server->push($req->fd, json_encode(["hello", time()])));
});

$server->on('Message', function($server, OpenSwoole\WebSocket\Frame $frame){
    $server->push($frame->fd, "echo: " . $frame->data);
});

$server->on('Close', ...);

$server->start();
```

Inherits most Server methods.

Special events: Handshake, Open, Message, Close, Disconnect.

Classes: Frame, CloseFrame.

Supports compression, ping/pong, etc. (see dedicated config pages).
