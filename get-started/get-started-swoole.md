# Get Started with Open Swoole

> Latest version: pecl install openswoole-26.2.0 | composer require openswoole/core:26.2.0

Open Swoole is released as a PHP PECL (PHP Extension Community Library) extension (written in C++) and runs as a PHP CLI application, simply by running `$ php server.php`. You can read more about the PECL Repository and even browse extensions like Open Swoole.

There are a few ways to install Open Swoole on different systems.

## Try it with Docker

Please check the [Try Open Swoole with Docker](./try-docker.md) guide.

## OpenSwoole Components

- [OpenSwoole Extension](https://github.com/openswoole/ext-openswoole)
- [OpenSwoole Core](https://github.com/openswoole/core)
- [OpenSwoole Psr](./psr) (Provided within OpenSwoole Core)
- [OpenSwoole GRPC](https://github.com/openswoole/grpc)
- [OpenSwoole IDE Helper](https://github.com/openswoole/ide-helper)
- [OpenSwoole Dashboard](/dashboard)

## OpenSwoole Extension Installation

Please check the [prerequisites](./prerequisites.md) first and then the [installation](./installation.md) guide.

Open Swoole can be installed via [PECL](https://pecl.php.net/package/openswoole), [Open Swoole PPA Repository](https://launchpad.net/~openswoole/+archive/ubuntu/ppa) (Ubuntu or Debian) or manually by compiling source code from GitHub.

## OpenSwoole Core Installation

```
composer require openswoole/core
```

## Hello World

The following code is an Open Swoole HTTP Server returning a `Hello World` response:

```php
<?php

use OpenSwoole\Http\Server;
use OpenSwoole\Http\Request;
use OpenSwoole\Http\Response;

$server = new OpenSwoole\HTTP\Server("127.0.0.1", 9501);

$server->on("Start", function(Server $server)
{
    echo "OpenSwoole http server is started at http://127.0.0.1:9501\n";
});

$server->on("Request", function(Request $request, Response $response)
{
    $response->header("Content-Type", "text/plain");
    $response->end("Hello World\n");
});

$server->start();
```

To run the server, put the code into a file named `server.php`.

Then execute on the command line:

```bash
# Start the HTTP server
$ php server.php

# On another terminal...
$ curl http://127.0.0.1:9501/
```

## Incompatibilities

Because Open Swoole uses multiple processes and uses a stateful program model, some PHP applications rely heavily on super globals which could lead to a process crash when using Open Swoole, so currently the following software is incompatible with Open Swoole:

- Xdebug
- phptrace
- aop
- molten
- xhprof
- Phalcon
- BlackFire

You should read [Open Swoole Tools](../reference/tools.md) for more information on alternatives.

## Run all ext-openswoole tests at local

```bash
export PHP_VERSION=8.2
export CI_BRANCH=master
./ci/route.sh
```
