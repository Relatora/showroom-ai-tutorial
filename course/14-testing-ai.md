# 14. Testing AI features

**You'll build:** tests for every AI feature that never call a model: the stream's order, the prompt's contents, the access rule in search, and MCP end to end.

## Why

Tests that call a real model are slow, cost money (or need a GPU), and don't give the same
answer twice. So split the question:

- **"Is my code right?"** That's deterministic, so test it with faked models, on every commit.
- **"Is the model good enough?"** That's statistical, so measure it with an eval (chapter 7), when you change something.

## The idea

The Laravel AI SDK can fake agents and embeddings. A faked agent returns the text you script,
and records the prompt it was given, so a test can check both what came out and **what was
sent**. That second part is where privacy and prompt rules get tested.

## Build it

### 1. Fake embeddings for every AI test

```php
beforeEach(function () {
    Embeddings::fake();   // vectors without a model

    Chunk::create([
        'source_type' => 'document', 'source_id' => 1, 'position' => 0,
        'heading' => 'Trade-in Appraisal Policy (F-204): How long an offer is valid',
        'content' => 'A written trade-in offer is valid for 7 days or 500 additional kilometres.',
        'content_hash' => 'x',
        'embedding' => array_fill(0, 768, 0.01),
    ]);
});
```

### 2. The stream's order

```php
it('streams the sources first, then the answer, then timings', function () {
    ShowroomAssistant::fake(['Offers are valid for 7 days [1].']);

    $body = $this->actingAs(User::factory()->create())
        ->post(route('assistant.ask'), ['question' => 'How long is a trade-in offer valid?'])
        ->assertOk()
        ->assertHeader('Content-Type', 'text/event-stream; charset=UTF-8')
        ->streamedContent();

    $events = sseEvents($body);   // a helper in tests/Pest.php: parses the body into [[name, data], ...]
    expect($events[0][0])->toBe('sources')
        ->and(end($events)[0])->toBe('done');
});
```

### 3. A broken model gives a clear error

```php
it('sends an error event when the model is down', function () {
    ShowroomAssistant::fake(fn () => throw new RuntimeException('Connection refused'));

    $body = $this->actingAs(User::factory()->create())
        ->post(route('assistant.ask'), ['question' => 'anything'])->streamedContent();

    expect(array_column(sseEvents($body), 0))->toContain('error');
});
```

### 4. What the model was sent

```php
it('never sends a phone number to the model', function () {
    // a lead whose note contains 416-555-0199, indexed
    ShowroomAssistant::fake(['…']);
    $this->actingAs($rep)->post(route('assistant.ask'), ['question' => 'How does Natalie prefer to be contacted?']);

    ShowroomAssistant::assertPrompted(fn (AgentPrompt $prompt) => str_contains($prompt->prompt, '[phone]')
        && ! str_contains($prompt->prompt, '416-555-0199'));
});
```

### 5. The access rule, through every door

Write one test per door, each asking for another rep's customer:
- the lead page returns 403
- `Lead::visibleTo()` leaves it out
- the retriever never returns its chunks
- the MCP `get_customer_timeline` tool answers "no lead that you can see"

If all four agree, the one rule holds.

### 6. A quality gate

Run everything before you merge: formatting, static analysis, tests and the front-end build.

```json
// package.json
"scripts": {
  "ci": "vendor/bin/pint --test && vendor/bin/phpstan analyse && php artisan test && npm run lint && npm run build"
}
```

## Check it

```bash
sail artisan test --filter=Assistant
sail artisan test --filter=Mcp
```

Both run in seconds, offline, with Ollama stopped.

## In showroom-ai

- `tests/Feature/Assistant/AskShowroomTest.php` and `LeadAssistantTest.php`.
- `tests/Feature/Knowledge/HybridRetrieverTest.php` and `IndexingTest.php`.
- `tests/Feature/Mcp/McpAuthTest.php` and `ShowroomToolsTest.php`.
- `tests/Feature/Crm/LeadVisibilityTest.php`.
- `npm run ci`: Pint, Larastan level 7, Pest, ESLint, Prettier, vue-tsc and a production build.

## Say it

> "Tests never call a real model. Agents and embeddings are faked, so a test scripts the answer
> and checks what the model was sent: that sources are numbered, that a phone number never
> reaches it, and that a rep's search never returns another rep's customer. Model quality is a
> separate question, measured with the retrieval eval."

---

**Done.** You've built a CRM with RAG, guarded model calls and an MCP server. Next:

1. Watch the codebase walkthrough video, and compare your version with showroom-ai, file by file.
2. Read [Explain it](../explain-it/README.md) and practise the two-minute versions out loud.
