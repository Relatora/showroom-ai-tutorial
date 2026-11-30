# 7. Measuring retrieval

**You'll build:** a question set with known answers, and a command that scores each search on hit@1, hit@k and MRR.

## Why

"It seems to work" isn't a measurement. You'll change the chunk size, the weights or the
embedding model, and you need to know whether it got better. Retrieval is the part of RAG you
*can* measure cheaply and exactly, because for each question you know which passage holds the
answer.

This is also where the weights in chapter 6 came from. In showroom-ai, equal-weight fusion
first scored **worse than vector search alone**. The eval showed why: an exact code like a stock
number was found by keyword search, then out-voted by passages that only sounded similar. A
third search just for identifiers, and half the keyword weight, fixed it.

## The idea

| Metric | Means | Why it matters |
|---|---|---|
| **hit@1** | The right passage came first | The best case |
| **hit@5** | The right passage was in the top 5 | The model reads the top 5, so this is the number that decides answers |
| **MRR** | Mean reciprocal rank: 1 for first, ½ for second, ⅓ for third… averaged | Rewards getting it near the top, not just somewhere |

Write questions **the way users ask them**, not in the policy's wording ("my customer's trade got
appraised last week, is that number still good?"). Include some with exact identifiers, the
case keyword search exists for.

## Build it

### 1. The question set

```json
// evals/questions.json
{
  "questions": [
    { "question": "My customer's trade got appraised last week, is that number still good?", "document": "F-204", "section": "How long an offer is valid" },
    { "question": "Can someone take a car home overnight?", "document": "S-105", "section": "Overnight test drives" },
    { "question": "What's in stock as S1046?", "vehicle": "S1046" }
  ]
}
```

Aim for 30 or more. In showroom-ai, 7 of the 35 use exact identifiers.

### 2. The command

```php
// app/Console/Commands/EvaluateRetrieval.php: signature 'showroom:eval {--k=5} {--min=0.8} {--write}'
public function handle(HybridRetriever $retriever): int
{
    $k = (int) $this->option('k');
    $questions = json_decode(File::get(base_path('evals/questions.json')), true)['questions'];
    // A manager sees everything: this measures search quality, not access rules. Never saved.
    $evaluator = new User(['role' => UserRole::Manager]);

    $ranks = ['vector' => [], 'keyword' => [], 'hybrid' => []];
    foreach ($questions as $q) {
        $candidates = $retriever->candidates($q['question'], $evaluator);
        $relevant = $this->relevantChunkIds($q);   // chunks of that document section, or that vehicle
        $ranks['vector'][] = $this->rankOfFirst($candidates['vector'], $relevant);
        $ranks['keyword'][] = $this->rankOfFirst($candidates['keyword'], $relevant);
        $ranks['hybrid'][] = $this->rankOfFirst(array_keys(HybridRetriever::fuse($candidates)), $relevant);
    }

    $this->table(['Search', 'hit@1', "hit@{$k}", 'MRR'], collect($ranks)->map(fn ($r, $mode) => [
        $mode,
        $this->rate($r, 1),
        $this->rate($r, $k),
        number_format(collect($r)->avg(fn ($rank) => $rank && $rank <= 10 ? 1 / $rank : 0), 2),
    ])->values()->all());

    // A quality gate: fail when hybrid drops below the bar.
    return $this->rate($ranks['hybrid'], $k) >= (float) $this->option('min') ? self::SUCCESS : self::FAILURE;
}

private function rankOfFirst(array $ids, array $relevant): ?int
{
    foreach ($ids as $i => $id) if (in_array($id, $relevant, true)) return $i + 1;
    return null;
}

private function rate(array $ranks, int $k): string
{
    return number_format(collect($ranks)->filter(fn ($r) => $r !== null && $r <= $k)->count() / count($ranks), 2);
}
```

## Check it

```bash
sail artisan showroom:index
sail artisan showroom:eval
```

Showroom-ai's results, for comparison:

| Search  | hit@1 | hit@5 |  MRR |
| ------- | ----: | ----: | ---: |
| vector  |  0.83 |  0.94 | 0.87 |
| keyword |  0.60 |  0.74 | 0.68 |
| hybrid  |  0.80 |  0.97 | 0.86 |

Try a different keyword weight and see what moves. That's the experiment that produced the
weights in chapter 6.

## In showroom-ai

- `app/Console/Commands/EvaluateRetrieval.php`: also takes `--keyword-weight`, and writes `evals/results.md`.
- `evals/questions.json` and `evals/results.md`.

## Say it

> "I measure retrieval, not vibes: 35 questions with known answers, scored on hit@1, hit@5 and
> MRR for each search on its own and fused. That's how I found that equal weights did worse
> than vector search alone, and fixed it with an identifier search. Hybrid now finds the right
> passage in the top five 97% of the time."
