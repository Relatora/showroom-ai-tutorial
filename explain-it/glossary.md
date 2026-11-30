# Glossary

| Term | Meaning | Chapter |
|---|---|---|
| **Agent** | A class holding one job's model instructions and settings (temperature, token limit, timeout). | 2 |
| **BM25 / ts_rank_cd** | Keyword-relevance scoring. Postgres' `ts_rank_cd` rewards more matching words, and words closer together. | 6 |
| **Chunk** | A passage of text short enough to be about one thing: the unit retrieval finds and the assistant cites. | 3 |
| **Citation** | A number like `[2]` after a claim, pointing at the passage it came from. | 8 |
| **Cosine distance** | How differently two vectors point. Smaller means closer in meaning. | 4 |
| **Embedding** | A list of numbers (768 here) that places text in a space where similar meanings are close together. | 4 |
| **Eval** | A fixed set of questions with known answers, used to measure a change instead of guessing. | 7 |
| **Grounding** | Making a model's answer rest on supplied sources rather than its training. | 8 |
| **Hallucination** | A confident statement with no basis in the sources or in fact. | 8 |
| **hit@k** | The share of questions whose right passage appears in the top *k* results. | 7 |
| **HNSW** | Hierarchical navigable small world: the graph index that makes nearest-neighbour vector search fast. | 4 |
| **Hybrid search** | Combining several rankings (vector, keyword, identifier) into one. | 6 |
| **MCP** | Model Context Protocol: an open standard for AI clients to discover and call an app's tools, read its resources and use its prompts. | 12 |
| **MCP prompt** | A reusable, parameterised instruction a user picks from the client's menu. | 12 |
| **MCP resource** | Something a client can read in full, by URI. | 12 |
| **MCP tool** | An action with a name, a description and a JSON schema, called by the client's model. | 12 |
| **Masking (PII)** | Replacing personal details, like phone numbers, emails and card numbers, with placeholders before text is stored or sent to a model. | 3 |
| **MRR** | Mean reciprocal rank: 1 for first place, ½ for second… averaged over questions. | 7 |
| **Ollama** | Runs open models locally, behind an HTTP API. | 0, 2 |
| **pgvector** | The Postgres extension that adds a vector column type, distance operators and vector indexes. | 4 |
| **Prompt injection** | Text inside data (a note, a document) that tries to give the model instructions. | 8 |
| **RAG** | Retrieval-augmented generation: retrieve relevant passages, add them to the prompt, generate an answer from them. | 3 to 9 |
| **RRF** | Reciprocal rank fusion: each result scores `weight / (k + rank)` in every list that found it, summed. It only uses ranks. | 6 |
| **Server-sent events (SSE)** | An HTTP response that stays open and sends named events, one way, from server to browser. | 9 |
| **Structured output** | Asking a model for JSON that matches a schema, then validating it. | 10 |
| **Temperature** | How varied a model's output is. Low for facts, higher for writing. | 2 |
| **Token (model)** | A piece of text the model reads or writes, roughly four characters of English. | 3 |
| **Token (access)** | A personal credential, here a Sanctum token that can only open the MCP endpoint. | 13 |
| **tsvector** | Postgres' full-text representation of a document: stemmed words and their positions. | 4 |
