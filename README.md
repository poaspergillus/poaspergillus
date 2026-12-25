# Pol Asper

Building reliable infrastructure for Soroban applications.

## Featured project

### [soroban-events](https://github.com/poaspergillus/soroban-events)

Resilient, windowed event streaming and XDR decoding for Soroban RPC — a Node.js library for retrieving, decoding, processing, storing, replaying, and exporting Soroban contract events.

It handles the reliability work event consumers usually have to build themselves:

- Windowed retrieval and cursor pagination for large ledger ranges
- Event-ID deduplication and durable checkpointing
- Backfill, historical replay, and backfill/live handoff protection
- Reorg detection and recovery
- RPC failover, circuit breaking, and adaptive retries
- Memory and SQLite event stores, filtering, querying, and JSONL/CSV export
- CLI commands for status, backfill, replay, and health inspection
- TypeScript declarations included

```bash
npm install soroban-events
```

Requires Node.js 22.12.0 or newer. Contributions, bug reports, and feature proposals are welcome in the repository.
