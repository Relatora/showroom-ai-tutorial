# 4. Embeddings and pgvector

**You'll build:** an embedder that turns text into vectors in batches, and a `chunks` table that holds each passage with a vector column and a full-text column.

## Why

To find passages that *mean* the same as a question, even when they share no words ("tow a
boat" and "pulls a 2,000 lb fishing boat"), you compare **embeddings**. An embedding is a list of
numbers that places a piece of text in a space where similar meanings sit close together.

To find the exact words too, like trim names, jargon and policy codes, you also want ordinary
full-text search. Postgres does both, in the same table.

## The idea

```
"Offers are valid for 7 days"  ──embed──▶  [0.012, -0.044, 0.31, … 768 numbers]
"How long is an appraisal good for?" ──embed──▶ [0.015, -0.041, 0.29, …]   ← close by: similar meaning
```

- **Cosine distance** measures how far apart two vectors point. pgvector computes it in SQL, and an **HNSW index** makes "the 30 nearest passages" fast.
- **A generated `tsvector` column** is Postgres' full-text index of the same text. Because Postgres generates it, it can't drift out of sync with the text.
- **Task prefixes:** `nomic-embed-text` was trained to tell documents from questions with a prefix (`search_document:` or `search_query:`). Retrieval is noticeably better with them.

## Build it

### 1. The chunks table

```php
// database/migrations/xxxx_create_chunks_table.php
public function up(): void
{
    Schema::ensureVectorExtensionExists();

    Schema::create('chunks', function (Blueprint $table) {
        $table->id();
        $table->morphs('source');                  // a Document, Vehicle, Lead or Activity
        // For lead knowledge, the lead it belongs to. Retrieval filters on this (chapter 6).
        $table->foreignId('lead_id')->nullable()->constrained()->cascadeOnDelete();
        $table->unsignedInteger('position')->default(0);
        $table->string('heading')->nullable();
        $table->text('content');
        $table->string('content_hash', 64);        // skip re-embedding unchanged text (chapter 5)
        $table->vector('embedding', dimensions: 768)->nullable();
        $table->timestamps();
    });

    // The vector half of hybrid search: a cosine HNSW index.
    Schema::table('chunks', fn (Blueprint $table) => $table->vectorIndex('embedding'));

    // The keyword half: generated, weighted so a match in the heading counts more.
    DB::statement(<<<'SQL'
        ALTER TABLE chunks ADD COLUMN search tsvector GENERATED ALWAYS AS (
            setweight(to_tsvector('english', coalesce(heading, '')), 'A') ||
            setweight(to_tsvector('english', content), 'B')
        ) STORED
    SQL);
    DB::statement('CREATE INDEX chunks_search_index ON chunks USING gin (search)');
}
```

### 2. The Chunk model

```php
// app/Models/Chunk.php
use Illuminate\Database\Eloquent\Casts\AsVector;

class Chunk extends Model
{
    protected $fillable = ['source_type', 'source_id', 'lead_id', 'position', 'heading', 'content', 'content_hash', 'embedding'];
    protected $hidden = ['search', 'embedding'];   // for Postgres to search, not for PHP to read

    protected function casts(): array
    {
        return ['embedding' => AsVector::class];
    }
}
```

### 3. The embedder

```php
// app/Services/Knowledge/Embedder.php
use Laravel\Ai\Embeddings;

/** One HTTP request per chunk is mostly overhead; 32 at a time keeps a full re-index quick. */
class Embedder
{
    private const BATCH_SIZE = 32;
    public const DOCUMENT_PREFIX = 'search_document: ';
    public const QUERY_PREFIX = 'search_query: ';

    /** @param list<string> $texts @return list<array<int, float>> */
    public function documents(array $texts): array
    {
        return $this->embed(array_map(fn ($t) => self::DOCUMENT_PREFIX.$t, $texts));
    }

    /** @return array<int, float> */
    public function query(string $question): array
    {
        return $this->embed([self::QUERY_PREFIX.$question])[0];
    }

    private function embed(array $texts): array
    {
        $vectors = [];
        foreach (array_chunk($texts, self::BATCH_SIZE) as $batch) {
            $response = Embeddings::for($batch)->timeout(120)->generate();
            array_push($vectors, ...$response->embeddings);
        }
        return $vectors;
    }
}
```

## Check it

```bash
sail artisan migrate
sail artisan tinker
```

```php
$v = app(App\Services\Knowledge\Embedder::class)->query('how long is a trade-in offer good for?');
count($v);   // 768
```

## In showroom-ai

- `database/migrations/2026_11_14_100000_create_knowledge_tables.php`: documents and chunks.
- `app/Services/Knowledge/Embedder.php` and `app/Models/Chunk.php`.
- `docs/adr/002-pgvector-over-a-vector-database.md`: why there's no separate vector database.

## Say it

> "Each passage is stored once, with a 768-number embedding for meaning and a generated
> full-text column for exact words, both indexed in Postgres. There's no separate vector store
> to keep in sync, and the access rule is just another clause in the same query."
