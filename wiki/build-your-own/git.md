# Git
## When to Use
Use this page when the user wants to...
- understand Git internals instead of only porcelain commands
- build a tiny VCS with snapshots and commit history
- learn content-addressed storage and commit graphs
## Recommended Project Order
1. Write yourself a Git! - https://wyag.thb.lt/
2. ugit: Learn Git Internals by Building Git Yourself - https://www.leshenko.net/p/ugit/
3. Reimplementing "git clone" in Haskell from the bottom up - http://stefan.saasen.me/articles/git-clone-in-haskell-from-the-bottom-up/
## Important Concepts
- content addressing
- commit graph and branching
- diff and merge basics
## Beginner Project
Implement `init`, `hash-object`, and object storage.
First milestone: store blobs by hash and retrieve them.
## Intermediate Project
Add `add`, `commit`, and `log` on top of a simple tree model.
First milestone: create commits and print linear history.
## Advanced Project
Implement clone/fetch over a minimal pack-like transfer.
First milestone: clone a small local repository correctly.
## Agent Guidance
Use tiny repos and deterministic fixtures for testing. Keep object format stable early; do not attempt full Git parity in first iterations.
