# 10. Code filters, the model judges

**You'll build:** stock matching for a lead. Code shortlists vehicles with hard rules, the model ranks the shortlist as structured JSON, and code checks the answer.

## Why

Ask a model "which of our cars fits this customer?" and it may recommend a sold car, one
$15,000 over budget, or one that doesn't exist. Small models are especially weak at arithmetic
across passages ("which of these is under $30,000?").

The fix is a division of labour: **code applies the rules, and the model judges and explains.**
A rule in a prompt is a suggestion. A rule in a `WHERE` clause is a guarantee.

## The idea

```
lead.interest ──▶ search vehicles (ch. 6) ──▶ SQL: available, price ≤ budget × 1.10 ──▶ shortlist (≤ 6)
                                                                                          │
                                       model: pick ≤ 3, fit + one-line reason, as JSON ◀──┘
                                                          │
                              code: drop any stock number not on the shortlist ──▶ UI
```

**Structured output** means giving the model a JSON schema and getting back an object you can
validate, not prose you'd have to parse.

## Build it

### 1. The agent, with a schema

```php
// app/Ai/Agents/InventoryMatcher.php
#[MaxTokens(400)]
#[Temperature(0.1)]
#[Timeout(300)]
class InventoryMatcher implements Agent, HasStructuredOutput
{
    use Promptable;

    public function instructions(): string
    {
        return <<<'PROMPT'
            You help a car salesperson choose which vehicles to show a customer.
            You get a description of the customer and a shortlist of vehicles in stock.
            Pick up to 3 that best fit what the customer asked for, best first.
            - fit is "strong" when it matches every stated need, "good" when it matches most, "stretch" when it misses something important (say what).
            - reason is one short sentence a salesperson could say to the customer.
            - Only use stock numbers from the shortlist.
            PROMPT;
    }

    public function schema(JsonSchema $schema): array
    {
        return [
            'matches' => $schema->array()->max(3)->items($schema->object([
                'stock_number' => $schema->string()->required(),
                'fit' => $schema->string()->enum(['strong', 'good', 'stretch'])->required(),
                'reason' => $schema->string()->max(220)->required(),
            ]))->required(),
        ];
    }

    public static function promptFor(Lead $lead, iterable $shortlist): string
    {
        $lines = collect($shortlist)->map(fn (Vehicle $v) => "- {$v->stock_number}: {$v->keyFacts()}")->implode("\n");
        return "Customer: {$lead->summary()}\n\nShortlist:\n{$lines}";
    }
}
```

### 2. The service around it

```php
// app/Services/Leads/VehicleMatcher.php
class VehicleMatcher
{
    public const BUDGET_STRETCH = 1.10;   // customers often stretch a little

    public function __construct(private HybridRetriever $retriever) {}

    public function shortlist(Lead $lead, User $user): Collection
    {
        $ids = collect($this->retriever->search($lead->interest, $user, limit: 20, types: ['vehicle']))->pluck('source_id')->all();

        $vehicles = Vehicle::query()
            ->where('status', 'available')
            ->whereKey($ids)
            ->when($lead->budget_max, fn ($q, $b) => $q->where('price', '<=', (int) round($b * self::BUDGET_STRETCH)))
            ->get()->keyBy('id');

        // Keep search order: the best match should be the first one the model reads.
        return collect($ids)->map(fn ($id) => $vehicles->get($id))->filter()->take(6)->values();
    }

    public function match(Lead $lead, User $user): array
    {
        $shortlist = $this->shortlist($lead, $user);
        if ($shortlist->isEmpty()) return [];

        $response = InventoryMatcher::make()->prompt(InventoryMatcher::promptFor($lead, $shortlist));
        $byStock = $shortlist->keyBy('stock_number');

        $matches = [];
        foreach ($response['matches'] ?? [] as $m) {
            $vehicle = $byStock->get($m['stock_number'] ?? '');
            // Trust, but verify: drop made-up or mistyped stock numbers, and duplicates.
            if (! $vehicle || isset($matches[$vehicle->id])) continue;
            $matches[$vehicle->id] = ['vehicle' => $vehicle, 'fit' => $m['fit'], 'reason' => trim($m['reason'])];
        }
        return array_values($matches);
    }
}
```

## Check it

```php
it('drops a vehicle the model invented', function () {
    InventoryMatcher::fake([['matches' => [
        ['stock_number' => 'S9999', 'fit' => 'strong', 'reason' => 'Does not exist.'],
        ['stock_number' => $inStock->stock_number, 'fit' => 'good', 'reason' => 'Seven seats, within budget.'],
    ]]]);

    expect(app(VehicleMatcher::class)->match($lead, $rep))->toHaveCount(1);
});
```

## In showroom-ai

- `app/Services/Leads/VehicleMatcher.php` and `app/Ai/Agents/InventoryMatcher.php`.
- `app/Http/Controllers/Leads/LeadAssistantController.php`: the "Find matches" button.
- `tests/Feature/Assistant/LeadAssistantTest.php`.

## Say it

> "Business rules live in code, not in the prompt. Search finds candidates, SQL keeps only
> what's available and within budget, and the model ranks that shortlist and explains each pick,
> as JSON that matches a schema. Then code checks the answer and drops anything that wasn't on
> the shortlist. The model can't recommend a car we don't have."
