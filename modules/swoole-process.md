# Process

OpenSwoole\Process can be used standalone or attached to Server via addProcess().

Replaces/augments pcntl with:

- Unix socket IPC (read/write, push/pop queue)
- Redirect stdio
- Can use Swoole\Event inside child
- exec() for external commands

Also see ProcessPool and ProcessManager for groups of processes.

Key methods: start, exec, write, push/pop, wait, kill, daemon, signal, etc.

Example in the doc page.
