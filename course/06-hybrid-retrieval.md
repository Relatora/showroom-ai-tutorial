# 6. Hybrid retrieval

**You'll build:** a retriever that runs three searches (by meaning, by words and by identifier), each scoped to the user, and fuses them with weighted reciprocal rank fusion.

## Why

Each kind of search misses something the others catch:

| Search | Good at | Bad at |
|---|---|---|
| **Vector** (meaning) | Paraphrases: "tow a boat" finds "pulls a 2,000 lb fishing boat" | Exact codes and jargon: "XLE", "S1046" blur into lookalikes |
| **Keyword** (words) | Trims, jargon, exact phrases | Questions worded differently from the policy |
| **Identifier** (codes) | Stock numbers, VINs, policy codes: an exact match means exactly that thing | Anything without a code |

So run all three, and merge them.

## The idea: reciprocal rank fusion (RRF)

Every passage scores `weight / (k + rank)` in each list that found it, and the scores add up.
`k = 60` comes from the original RRF paper.

```
passage A: 1st by vector, 4th by keyword  →  1.0/(60+1) + 0.5/(60+4) = 0.0242
passage B: 1st by keyword only            →                0.5/(60+1) = 0.0082
```

RRF uses **ranks, not scores**. A cosine distance and a full-text score are on different
scales, and you never have to compare them.

And **the access rule goes inside every search**, not after it. A passage the user can't see is
never retrieved, so it can't push a visible one out of the top five, and it can't leak.

## Build it

### 1. The access rule, for chunks

```php
// app/Models/Chunk.php
#[Scope]
protected function visibleTo(Builder $query, User $user): void
{
    if ($user->seesWholePipeline()) {
        return;
    }
    // Shared knowledge (policies, vehicles) has no lead. Lead knowledge follows the lead's rule.
    $query->where(fn (Builder $q) => $q
        ->whereNull('lead_id')
        ->orWhereIn('lead_id', Lead::visibleTo($user)->select('id')));
}
```

### 2. The retriever

```php
// app/Services/Knowledge/HybridRetriever.php
class HybridRetriever
{
    public const RRF_K = 60;
    /** From the eval (chapter 7): an exact identifier should beat anything that merely sounds similar. */
    public const WEIGHTS = ['vector' => 1.0, 'keyword' => 0.5, 'identifier' => 10.0];
    private const CANDIDATES = 30;

    public function __construct(private Embedder $embedder) {}

    /** @return list<Chunk> best first */
    public function search(string $question, User $user, int $limit = 5, ?array $types = null): array
    {
        $scores = array_slice(self::fuse($this->candidates($question, $user, $types)), 0, $limit, preserve_keys: true);
        $chunks = Chunk::whereKey(array_keys($scores))->get()->keyBy('id');

        return array_values(array_filter(array_map(fn ($id) => $chunks->get($id), array_keys($scores))));
    }

    public function candidates(string $question, User $user, ?array $types = null): array
    {
        return [
            'vector' => $this->vectorSearch($question, $user, $types),
            'keyword' => $this->keywordSearch($question, $user, $types),
            'identifier' => $this->identifierSearch($question, $user, $types),
        ];
    }

    /** Weighted RRF. Static and public, so it can be unit-tested, and the eval can try other weights. */
    public static function fuse(array $rankings, array $weights = self::WEIGHTS): array
    {
        $scores = [];
        foreach ($rankings as $name => $ids) {
            foreach ($ids as $index => $id) {
                $scores[$id] = ($scores[$id] ?? 0.0) + ($weights[$name] ?? 1.0) / (self::RRF_K + $index + 1);
            }
        }
        arsort($scores);
        return $scores;
    }

    private function vectorSearch(string $q, User $user, ?array $types): array
    {
        return $this->base($user, $types)->whereNotNull('embedding')
            ->orderByVectorDistance('embedding', $this->embedder->query($q))
            ->limit(self::CANDIDATES)->pluck('id')->all();
    }

    /** plainto_tsquery ANDs every word; OR them instead, and let ts_rank_cd reward more matches. */
    private function keywordSearch(string $q, User $user, ?array $types): array
    {
        $tsquery = "to_tsquery('english', replace(plainto_tsquery('english', ?)::text, ' & ', ' | '))";
        if (DB::scalar("select numnode({$tsquery})", [$q]) === 0) return [];   // only stop words

        return $this->base($user, $types)
            ->whereRaw("search @@ {$tsquery}", [$q])
            ->orderByRaw("ts_rank_cd(search, {$tsquery}) desc", [$q])
            ->limit(self::CANDIDATES)->pluck('id')->all();
    }

    /** Words mixing letters and digits (F-204, S1046, a VIN), searched on their own. */
    private function identifierSearch(string $q, User $user, ?array $types): array
    {
        preg_match_all('/\b(?=[A-Za-z-]*\d)(?=[\d-]*[A-Za-z])[A-Za-z0-9]+(?:-[A-Za-z0-9]+)*\b/', $q, $m);
        $ids = array_values(array_unique($m[0]));
        if ($ids === []) return [];

        $any = implode(' || ', array_fill(0, count($ids), "plainto_tsquery('english', ?)"));
        return $this->base($user, $types)
            ->whereRaw("search @@ ({$any})", $ids)
            ->orderByRaw("ts_rank_cd(search, {$any}) desc", $ids)
            ->limit(self::CANDIDATES)->pluck('id')->all();
    }

    private function base(User $user, ?array $types): Builder
    {
        return Chunk::query()->visibleTo($user)->when($types, fn ($q) => $q->whereIn('source_type', $types));
    }
}
```

## Check it

```php
it('fuses by rank, and an exact identifier wins', function () {
    $fused = HybridRetriever::fuse(['vector' => [1, 2], 'keyword' => [2], 'identifier' => [3]]);
    expect(array_key_first($fused))->toBe(3);
});

it("never retrieves another rep's lead", function () {
    // two leads, two reps, both indexed; search as rep A for rep B's customer
    expect(collect(app(HybridRetriever::class)->search('Natalie towing', $repA))->pluck('lead_id'))
        ->not->toContain($leadOfRepB->id);
});
```

## In showroom-ai

- `app/Services/Knowledge/HybridRetriever.php`: also returns where each search ranked a passage, which the UI and the eval show.
- `app/Services/Knowledge/RetrievedChunk.php`: a label, a section and a URL for each citation.
- `docs/adr/003-hybrid-retrieval.md`: the full story of the weights.

## Say it

> "Retrieval runs three searches in Postgres: vectors for meaning, full text for words, and an
> exact search for codes like stock numbers. They're fused with reciprocal rank fusion, which
> only uses ranks, so the scores never need to be comparable. The access rule is inside every
> query, so a passage you can't see is never even a candidate."
