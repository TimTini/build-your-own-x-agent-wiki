# Search Engine
## When to Use
Use this page when the user wants to...
- build full-text search from indexing to ranking
- understand crawler/index/query pipelines
- implement retrieval features before using managed search
## Recommended Project Order
1. Finding Important Words in Text Using TF-IDF - https://stevenloria.com/tf-idf/
2. Building a Vector Space Indexing Engine in Python - https://boyter.org/2010/08/build-vector-space-search-engine-python/
3. Building a search engine using Redis and redis-py (catalog entry)
## Important Concepts
- tokenization and normalization
- inverted index
- ranking and query processing
## Beginner Project
Index local text files and support keyword search.
First milestone: return top 5 documents for one query.
## Intermediate Project
Add TF-IDF/BM25 scoring and phrase matching.
First milestone: rank results better than raw term frequency.
## Advanced Project
Add incremental indexing and feedback-based reranking.
First milestone: reindex changed files without full rebuild.
## Agent Guidance
Start with offline corpora and deterministic scoring tests. Keep ranking explainable (show term contributions) before adding advanced ML rerankers.
