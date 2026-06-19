# TCP/UDP Server

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

The TCP/UDP Server provides the API to run TCP, UDP, Unix Socket asynchronous servers. Supports IPv4, IPv6, SSL/TLS.

**Note:** Server API only in PHP CLI mode.

## Quick Start

```php
$server = new OpenSwoole\Server("127.0.0.1", 9501, OpenSwoole\Server::SIMPLE_MODE, OpenSwoole\Constant::SOCK_TCP);

$server->set([
    'worker_num' => 4,
    'daemonize' => false,
    'backlog' => 128,
]);

$server->on('connect', function($server, $fd) { ... });
$server->on('receive', function($server, $fd, $reactor_id, $data) { ... });
$server->on('close', function($server, $fd) { ... });

$server->start();
```

## Main Methods

See extensive list in the full doc: construct, set, on, listen, addListener, addProcess, start, reload, task*, send*, stats, close, etc.

## Events

Many on('Start'), on('WorkerStart'), on('Receive'), on('Close'), on('Task'), on('Finish'), on('ManagerStart'), etc.

Full details of every event and method are in the individual sub-pages linked from the source docs.

## Server Attributes

- $server->setting
- $server->master_pid / manager_pid / worker_pid / worker_id / taskworker
- $server->connections (iterator)
- $server->ports

## Additional

Supports task workers, heartbeat, sendMessage between workers, stats, etc.

See working examples and configuration pages for production use.
