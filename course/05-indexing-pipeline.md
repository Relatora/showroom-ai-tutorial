# 5. Keeping the index current

**You'll build:** an `Indexable` contract, an indexer that masks, skips unchanged text and embeds in batches, and an observer that re-indexes records on the queue after they change.

## Why

An assistant that answers from last week's data is worse than no assistant. When a salesperson
logs a call, the assistant should know about it within seconds. But embedding is slow, and must
never happen inside a web request.

## The idea

```
lead saved ──▶ observer ──▶ IndexSource job (queued, after commit, unique per record)
                                │
                                ▼
         toChunks() ─▶ mask ─▶ hash each chunk ─▶ embed only the new hashes ─▶ replace in one transaction
```

Three details make it robust:

- **After the commit.** The job is dispatched only once the transaction commits, so it never reads a row that was rolled back.
- **Unique per record.** Five quick edits to the same note collapse into one job.
- **Hashes.** A chunk whose text hasn't changed keeps its old embedding, so editing one note re-embeds one passage, not the whole lead.

## Build it

### 1. The contract

```php
// app/Contracts/Indexable.php
interface Indexable
{
    /** @return list<ChunkDraft> The text to make searchable. Empty means "remove from the index". */
    public function toChunks(): array;

    /** The lead this knowledge belongs to, if any: retrieval uses it to apply the access rule. */
    public function indexLeadId(): ?int;
}
```

Implement it on `Lead` (one chunk: `new ChunkDraft($this->summary(), "Lead: {$this->customer->name}")`,
and `indexLeadId()` returns `$this->id`), and on `Document` (chunk the file's text with the
`Chunker`, and `indexLeadId()` returns `null`, because policies are shared by everyone).

### 2. The indexer

```php
// app/Services/Knowledge/Indexer.php
class Indexer
{
    public function __construct(private Embedder $embedder, private PiiMasker $masker) {}

    public function index(Indexable&Model $source): int
    {
        $drafts = array_map(
            fn (ChunkDraft $d) => new ChunkDraft($this->masker->mask($d->content), $d->heading),
            $source->toChunks(),
        );

        $existing = Chunk::where('source_type', $source->getMorphClass())
            ->where('source_id', $source->getKey())
            ->get(['id', 'content_hash', 'embedding'])
            ->keyBy('content_hash');

        // Only text we haven't embedded before costs an embedding.
        $toEmbed = [];
        foreach ($drafts as $d) {
            if (! $existing->has($d->hash())) $toEmbed[$d->hash()] = $d->textForEmbedding();
        }
        $vectors = $toEmbed ? array_combine(array_keys($toEmbed), $this->embedder->documents(array_values($toEmbed))) : [];

        // Replace the source's chunks in one transaction, so a search never sees half an update.
        DB::transaction(function () use ($source, $drafts, $existing, $vectors) {
            Chunk::where('source_type', $source->getMorphClass())->where('source_id', $source->getKey())->delete();
            foreach ($drafts as $position => $d) {
                Chunk::create([
                    'source_type' => $source->getMorphClass(),
                    'source_id' => $source->getKey(),
                    'lead_id' => $source->indexLeadId(),
                    'position' => $position,
                    'heading' => $d->heading,
                    'content' => $d->content,
                    'content_hash' => $d->hash(),
                    'embedding' => $vectors[$d->hash()] ?? $existing->get($d->hash())?->embedding,
                ]);
            }
        });

        return count($toEmbed);
    }
}
```

### 3. The job

```php
// app/Jobs/Knowledge/IndexSource.php
class IndexSource implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 3;
    public array $backoff = [10, 60];

    public function __construct(public Model&Indexable $source) {}

    /** Unique while queued: five quick edits to the same record become one re-index. */
    public function uniqueId(): string
    {
        return $this->source->getMorphClass().':'.$this->source->getKey();
    }

    public function handle(Indexer $indexer): void
    {
        $indexer->index($this->source);
    }
}
```

### 4. The observer

```php
// app/Observers/KnowledgeObserver.php
class KnowledgeObserver
{
    public function created(Model&Indexable $model): void
    {
        IndexSource::dispatch($model)->afterCommit();
    }

    public function updated(Model&Indexable $model): void
    {
        // A lead is touched on every call (last_contacted_at). Only fields that end up in its
        // chunk are worth an embedding.
        if ($model instanceof Lead && ! $model->wasChanged(['interest', 'budget_max', 'stage', 'assigned_user_id'])) {
            return;
        }
        IndexSource::dispatch($model)->afterCommit();
    }

    public function deleted(Model&Indexable $model): void
    {
        Chunk::where('source_type', $model->getMorphClass())->where('source_id', $model->getKey())->delete();
    }
}
```

Register it on `Lead` and `Document` with `#[ObservedBy(KnowledgeObserver::class)]`. Add a
`showroom:index` command that indexes everything once, for a fresh database.

## Check it

```bash
sail artisan queue:work --once     # in one terminal, or run Horizon
sail artisan tinker
```

```php
$lead = App\Models\Lead::first();
$lead->update(['interest' => 'A minivan with sliding doors, call me at 416-555-0199']);
// after the job runs:
App\Models\Chunk::where('lead_id', $lead->id)->value('content');   // "… call me at [phone]"
```

## In showroom-ai

- `app/Services/Knowledge/Indexer.php`: `indexMany()` shares embedding batches between many sources.
- `app/Observers/KnowledgeObserver.php`, `app/Jobs/Knowledge/IndexSource.php` and `IndexDocument.php` (uploaded PDFs: stored, extracted, chunked, embedded).
- `app/Console/Commands/IndexKnowledge.php`.

## Say it

> "Indexing runs on the queue, after the transaction commits, one job per record. Text is masked
> first, and each chunk is keyed by a hash of its text, so unchanged passages keep their
> embeddings. Editing one note costs one embedding, not a re-index."
