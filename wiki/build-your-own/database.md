# Database
## When to Use
Use this page when the user wants to...
- understand storage engines and indexing internals
- build a persistent key-value store or mini SQL engine
- practice WAL/transactions for backend systems
## Recommended Project Order
1. Let's Build a Simple Database - https://cstack.github.io/db_tutorial/
2. Build Your Own Database from Scratch: From B+Tree To SQL in 3000 Lines - https://build-your-own.org/database/
3. Code a database in 45 steps - https://trialofcode.org/database/
## Important Concepts
- storage engine
- indexing and query planning
- wal and transactions
## Beginner Project
Implement a tiny file-backed key-value store with set/get/delete.
First milestone: persist records to disk and reload on restart.
## Intermediate Project
Add a B+Tree index and a tiny SQL-like parser for reads.
First milestone: support indexed lookup with a simple `SELECT key`.
## Advanced Project
Add WAL recovery, basic transactions, and compaction.
First milestone: recover cleanly from an unclean shutdown.
## Agent Guidance
Prefer projects that expose file format decisions early. Keep scope tight: data model first, then indexing, then durability; avoid full SQL compatibility in v1.
