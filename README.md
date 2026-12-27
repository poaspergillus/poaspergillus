# Pol Asper

Building Node.js tooling for Stellar Soroban: event ingestion, XDR decoding, checkpointing, and RPC consistency.

## Focus

- **Stack:** Node.js, TypeScript declarations, Stellar SDK / Soroban RPC, SQLite
- **Interests:** reliable data ingestion, developer tooling, open-source infrastructure
- **Open source:** contributor on Drips Stellar Wave; maintainer of the project below

## Featured project

### [soroban-events](https://github.com/poaspergillus/soroban-events)

Windowed event streaming and XDR decoding for Soroban RPC — a Node.js library for retrieving, decoding, processing, storing, replaying, and exporting Soroban contract events, with at-least-once delivery semantics documented in the README.

- Windowed retrieval and cursor pagination for large ledger ranges
- Event-ID deduplication and durable checkpointing
- Backfill, historical replay, and backfill/live handoff protection
- Ledger consistency tracking and RPC endpoint divergence recovery
- RPC failover, circuit breaking, and adaptive retries
- Memory and SQLite event stores, filtering, querying, and JSONL/CSV export
- CLI commands for status, backfill, replay, and health inspection
- TypeScript declarations included

```bash
npm install soroban-events
```

Requires Node.js 22.12.0 or newer (SQLite storage: 22.13.0 or newer). Contributions, bug reports, and feature proposals are welcome in the repository.

## Contact

- GitHub: [@poaspergillus](https://github.com/poaspergillus)
- Email: [poloniumaspergillus@proton.me](mailto:poloniumaspergillus@proton.me) — integration and consulting enquiries welcome
