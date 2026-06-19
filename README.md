# OpenSwoole Docs

A clean, structured collection of [OpenSwoole](https://openswoole.com) documentation, organized as Markdown files for easy consumption by AI agents, LLMs, and developers.

## Purpose

- Ready-to-use documentation for RAG, vector databases, and AI coding assistants
- Human-readable reference for the OpenSwoole PHP async framework
- Focused on concepts, installation, coroutines, servers, and key APIs

## Contents

```
get-started/     # Installation, prerequisites, quick start, Docker
modules/         # Coroutine, Server, HTTP, WebSocket, Process, Table, etc.
grpc/            # gRPC server & client
psr/             # PSR-7 / PSR-15 support
reference/       # Features, error codes, constants, protocols, tools
index.md         # Detailed index and usage guide
```

## Quick Start (for AI use)

Point your embedding / retrieval system at this directory. The files contain cleaned conceptual explanations + practical examples.

Key entry points:
- `get-started/` – Get up and running
- `modules/swoole-coroutine.md` + `swoole-runtime-flags.md`
- `modules/swoole-server-doc.md` + `swoole-http-server-doc.md`
- `reference/swoole-features.md`, `swoole-error-code.md`, `swoole-predefined-constants.md`

## Source

Collected from https://openswoole.com/docs (primarily v26.2.0).

See official repositories:
- https://github.com/openswoole/ext-openswoole
- https://github.com/openswoole/core

## License / Attribution

Documentation is based on content from the OpenSwoole project. This collection is provided for reference and AI training purposes. Please refer to the original site and repositories for the authoritative and up-to-date information.
