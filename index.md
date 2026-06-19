# OpenSwoole Full Documentation Collection (for AI / RAG)

Collected from https://openswoole.com/docs for use by AI coding agents and LLMs.

**Version**: Primarily documents OpenSwoole 26.x (PECL 26.2.0 + Core)

**Date collected**: 2026-06-19

## Directory Structure

```
README.md         # GitHub landing page (start here)
index.md          # Detailed guide for AI use
get-started/
  get-started-swoole.md
  prerequisites.md
  installation.md
  try-docker.md
modules/
  swoole-coroutine.md
  swoole-runtime-flags.md
  swoole-server-doc.md
  swoole-http-server-doc.md
  swoole-websocket-server.md
  swoole-process.md
  swoole-table.md
grpc/
  grpc.md
psr/
  psr.md
reference/
  core.md
  swoole-features.md
  swoole-error-code.md
  swoole-predefined-constants.md
  protocols.md
  tools.md
examples/         # Add your own code samples here
```

## How to use with AI agents

- Point your RAG / vector DB / context loader at this directory.
- The files contain cleaned conceptual + API overview content.
- For exhaustive low-level API (every method param), cross-reference the original site or generate IDE stubs.
- Key starting points: get-started/* , modules/* overviews, reference/features + constants + error codes.

## Main Topics Covered

- Installation & prerequisites (PECL, source, Docker, PPA, WSL)
- Coroutines + Hooks (recommended way to async-ify existing code)
- Server model (multi-process + coroutines)
- HTTP / WebSocket / TCP/UDP servers
- Process management, Table (shared memory), Atomic, Locks
- Clients (via hooks or dedicated)
- gRPC + PSR integration via Core package
- Error codes + constants reference
- Debugging tools

## Additional Recommended Sources

- GitHub: https://github.com/openswoole/ext-openswoole
- Core: https://github.com/openswoole/core
- IDE Helper: https://github.com/openswoole/ide-helper
- Official site for latest updates

This collection aims to give an AI a solid self-contained understanding of the OpenSwoole project architecture, APIs, and usage patterns.

(Scraped and lightly cleaned for readability and token efficiency.)
