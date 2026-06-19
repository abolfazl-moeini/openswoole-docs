# OpenSwoole Core

> composer require openswoole/core

PHP implemented core library complementing the PECL extension.

Provides:

- PSR (PSR-7 / PSR-15)
- Coroutine client pools and factories for PDO, MySQLi, Redis
- Connection pool (ClientPool)
- WaitGroup and other helpers

Example usage for pool:

```php
$pool = new ClientPool(PDOClientFactory::class, new PDOConfig(), 8, true);
$client = $pool->get();
// use
$pool->put($client);
```
