# 0. Before you start

**You'll set up:** a Laravel app running in Docker, with PostgreSQL and pgvector, Redis for the queue, and Ollama with two local models.

## Why this stack

The setup chooses **local and boring**:

- **Ollama runs the models on your machine.** That means no API keys, no bill, and no customer data leaving the building. Swapping in a hosted model later is a config change (chapter 2).
- **PostgreSQL with pgvector holds the vectors** next to the data they describe. You don't add a separate vector database. The access rule becomes one `WHERE` clause in the same query (chapter 6), and backups, transactions and joins work as they always have.
- **Redis runs the queue.** Indexing is slow, and it never runs inside a web request (chapter 5).

## Build it

### 1. A new Laravel app with Sail

```bash
laravel new showroom    # pick Pest, no starter kit, PostgreSQL
cd showroom
php artisan sail:install --with=pgsql,redis
```

### 2. Postgres with pgvector

Sail's default Postgres image doesn't include pgvector. Open `compose.yaml` and change the
`pgsql` service's image:

```yaml
    pgsql:
        # Postgres with the pgvector extension baked in. One database for the CRM and its vectors.
        image: 'pgvector/pgvector:pg18'
```

### 3. Ollama and the two models

Install [Ollama](https://ollama.com) on the host, so it can use your GPU. Then pull a chat model and an embedding model:

```bash
ollama pull qwen2.5:7b          # chat: about 4.7 GB, good at reading a passage and citing it
ollama pull nomic-embed-text    # embeddings: 768 numbers per passage, about 270 MB
```

In `.env`, tell the app where Ollama is. From inside Docker, the host is `host.docker.internal`.

```dotenv
QUEUE_CONNECTION=redis
OLLAMA_URL=http://host.docker.internal:11434
AI_CHAT_MODEL=qwen2.5:7b
AI_EMBED_MODEL=nomic-embed-text
AI_EMBED_DIMENSIONS=768
```

### 4. Start it

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate
```

From here on, `sail` means `./vendor/bin/sail`. Add an alias if you like.

## Check it

```bash
curl http://localhost:11434/api/tags        # lists both models
sail psql -c "select '[1,2,3]'::vector"      # fails until chapter 4 enables the extension
```

The second command fails for now. That's expected.

## In showroom-ai

- `compose.yaml`: the full stack, plus RustFS for uploaded files and an optional CPU-only Ollama container.
- `docs/adr/001-local-llm-via-ollama.md` and `docs/adr/002-pgvector-over-a-vector-database.md`: the reasoning for both choices, with the trade-offs.

## Say it

> "Everything runs locally: Ollama for the models, Postgres with pgvector for the vectors. The
> vectors sit next to the data they describe, so access control is just part of the same SQL
> query, and moving to a hosted model later is a config change."
