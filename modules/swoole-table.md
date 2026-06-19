# OpenSwoole\Table

High performance in-memory shared table using shared memory + spinlock. Usable across multiple workers / processes.

- Row based 2D table
- Columns: string, int, float
- Fast: >2M ops/sec single thread
- Supports set/get/incr/decr/exists/del/count/iterator

**Note**: From v4.7.0 cannot treat Table object directly as array in some ways (use methods).

```php
$table = new OpenSwoole\Table(1024);
$table->column('name', OpenSwoole\Table::TYPE_STRING, 64);
$table->column('id', OpenSwoole\Table::TYPE_INT, 4);
$table->column('num', OpenSwoole\Table::TYPE_FLOAT);
$table->create();

$table->set('key', ['id'=>1, 'name'=>'foo', 'num'=>3.14]);
var_dump($table->get('key'));
```

Can be iterated and counted. See full methods and example page.
