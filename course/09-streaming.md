# 9. Streaming the answer

**You'll build:** an endpoint that answers with server-sent events (sources first, then the answer piece by piece, then timings), and a small client that reads it.

## Why

A local model can take several seconds to finish, and longer on a CPU. Waiting behind a spinner
feels broken. **Sending the sources first** gives people something useful to read within a
fraction of a second. **Streaming the words** shows progress. **Sending timings** shows where the
time went.

## The idea

```
POST /assistant/ask
  ◀── event: sources   {sources: [...], ms: 128}      after retrieval, before the model starts
  ◀── event: delta     {text: "A customer"}
  ◀── event: delta     {text: " can take"}  …          as the model writes
  ◀── event: done      {retrieval_ms, first_token_ms, total_ms}
  ◀── event: error     {message}                       only if something failed
```

**Server-sent events** are a plain HTTP response that stays open and sends named events. They're
simpler than WebSockets, and enough here, because data only flows one way.

## Build it

### 1. The endpoint

```php
// app/Http/Controllers/Assistant/AssistantController.php
use Illuminate\Http\StreamedEvent;
use Laravel\Ai\Streaming\Events\TextDelta;

public function ask(Request $request, HybridRetriever $retriever)
{
    $user = $request->user();
    $question = $request->string('question')->trim()->toString();

    return response()->eventStream(function () use ($retriever, $user, $question) {
        set_time_limit(330);   // PHP's 30 seconds would cut a slow answer off mid-sentence
        $started = hrtime(true);
        $ms = fn () => (int) ((hrtime(true) - $started) / 1e6);

        try {
            $sources = $retriever->search($question, $user, 5);
            $retrievalMs = $ms();
            yield new StreamedEvent('sources', [
                'sources' => array_map(fn ($c) => ['heading' => $c->heading, 'type' => $c->source_type], $sources),
                'ms' => $retrievalMs,
            ]);

            $firstToken = null;
            foreach ((new ShowroomAssistant($user))->stream(ShowroomAssistant::promptFor($question, $sources)) as $event) {
                if ($event instanceof TextDelta) {
                    $firstToken ??= $ms();
                    yield new StreamedEvent('delta', ['text' => $event->delta]);
                }
            }

            yield new StreamedEvent('done', ['retrieval_ms' => $retrievalMs, 'first_token_ms' => $firstToken, 'total_ms' => $ms()]);
        } catch (Throwable $e) {
            report($e);
            yield new StreamedEvent('error', ['message' => 'The assistant is unavailable right now. Check that Ollama is running.']);
        }
    }, endStreamWith: null);
}
```

```php
// routes/web.php
Route::post('/assistant/ask', [AssistantController::class, 'ask'])->middleware('auth')->name('assistant.ask');
```

### 2. Reading it in the browser

`EventSource` only does GET requests, so read the POST response's stream yourself:

```ts
// resources/js/composables/useEventStream.ts (the core of it)
const response = await fetch('/assistant/ask', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-XSRF-TOKEN': csrf() },
  body: JSON.stringify({ question }),
});
const reader = response.body!.pipeThrough(new TextDecoderStream()).getReader();
let buffer = '';
for (;;) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value;
  let end;
  while ((end = buffer.indexOf('\n\n')) !== -1) {            // one event per blank line
    const raw = buffer.slice(0, end); buffer = buffer.slice(end + 2);
    const name = raw.match(/^event: (.*)$/m)?.[1];
    const data = JSON.parse(raw.match(/^data: (.*)$/m)?.[1] ?? '{}');
    if (name === 'sources') showSources(data.sources);
    if (name === 'delta') appendText(data.text);
    if (name === 'done') showTimings(data);
    if (name === 'error') showError(data.message);
  }
}
```

## Check it

```bash
curl -N -b cookies.txt -H "X-XSRF-TOKEN: …" -X POST localhost/assistant/ask -d question="Can a customer take a car home overnight?"
```

Or open the browser's Network tab and watch the events arrive. `sources` comes first, well
before the first `delta`.

## In showroom-ai

- `app/Http/Controllers/Assistant/AssistantController.php`: also logs one line per answer with the source ids and timings, but never the question itself.
- `resources/js/composables/useEventStream.ts` and `resources/js/pages/assistant/Index.vue`.
- `tests/Feature/Assistant/AskShowroomTest.php`: proves the event order (chapter 14).

## Say it

> "Answers stream as server-sent events. Retrieval finishes first, so the citations show up
> before the model has written a word. Then the text streams in, and a final event carries the
> timings, so it's obvious whether search or the model is the slow part."
