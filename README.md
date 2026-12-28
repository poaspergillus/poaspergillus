# Pol Asper

Node.js tooling for Stellar Soroban event ingestion.

## [soroban-events](https://github.com/poaspergillus/soroban-events)

Reliable Soroban event streaming for Node.js: checkpoints, backfill, dedupe, retries, SEP-41 decoding, SQLite and Postgres stores, watch and doctor CLI, and a verify command that compares stored event IDs against RPC.

```bash
npm install soroban-events
```

Proof, not promises:
- Mock loss test, seeds 1 to 5: 0 missing events under kills, 500s, 429s and socket drops, with a broken adapter control that must fail.
- Mainnet kill and resume run: 88,029 unique events, checkpoint resumed after kill.
- Mainnet verify run: 3,843 expected, 3,843 stored, 0 missing.
- 434 tests, live testnet check every 6 hours.

Status: experimental, at-least-once delivery. Your handler must be idempotent. See the repository README for limits.

Paid support: ingestion review, setup and monthly support are listed in the repository README.

## Contact

- Email: poloniumaspergillus@proton.me
- GitHub: [@poaspergillus](https://github.com/poaspergillus)
