# 2. Talking to a local model

**You'll build:** the Laravel AI SDK configured for Ollama, your first agent, and a command that proves the model answers.

## Why

Every AI feature in this course calls a model. Put that call behind one SDK and one config file,
so switching from a local model to a hosted one never touches application code.

## The idea

- **An agent** is a class that holds one job's instructions and settings: a system prompt, a temperature, a token limit and a timeout. One agent per job keeps each prompt short and readable in one place.
- **Temperature** controls how adventurous the model is. Keep it low (0 to 0.2) for answers that must stick to facts, and higher (around 0.6) for writing that should sound human.
- **The provider** is a setting. The default here is Ollama.

## Build it

### 1. Install the SDK

```bash
sail composer require laravel/ai
sail artisan vendor:publish   # choose the laravel/ai config
```

### 2. Point it at Ollama

In `config/ai.php`, make Ollama the default for chat and embeddings, and read the models from `.env`:

```php
'default' => env('AI_PROVIDER', 'ollama'),
'default_for_embeddings' => env('AI_EMBEDDINGS_PROVIDER', 'ollama'),

'providers' => [
    'ollama' => [
        'driver' => 'ollama',
        'key' => env('OLLAMA_API_KEY', ''),
        'url' => env('OLLAMA_URL', 'http://localhost:11434'),
        'models' => [
            'text' => ['default' => env('AI_CHAT_MODEL', 'qwen2.5:7b')],
            // The chunks table (chapter 4) has a fixed vector size, so changing this model
            // means a migration and a full re-index.
            'embeddings' => [
                'default' => env('AI_EMBED_MODEL', 'nomic-embed-text'),
                'dimensions' => (int) env('AI_EMBED_DIMENSIONS', 768),
            ],
        ],
    ],
    // anthropic, openai, ... stay configured, unused until AI_PROVIDER points at them
],
```

### 3. Your first agent

```php
// app/Ai/Agents/HealthCheckAgent.php
namespace App\Ai\Agents;

use Laravel\Ai\Attributes\MaxTokens;
use Laravel\Ai\Attributes\Temperature;
use Laravel\Ai\Attributes\Timeout;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Promptable;

/** The smallest possible agent: proves the chat model answers. */
#[MaxTokens(10)]
#[Temperature(0)]
#[Timeout(180)]
class HealthCheckAgent implements Agent
{
    use Promptable;

    public function instructions(): string
    {
        return 'You are a health check. Follow instructions exactly.';
    }
}
```

The attributes put the settings next to the prompt. A local model loading into memory can take a while the first time, so the timeout is generous.

### 4. A command to prove it

```php
// app/Console/Commands/CheckAi.php: signature 'showroom:ai-check'
public function handle(): int
{
    $reply = HealthCheckAgent::make()->prompt('Reply with the single word: ready');
    $this->info("Chat model says: {$reply}");

    $vector = \Laravel\Ai\Embeddings::for(['hello'])->generate()->embeddings[0];
    $this->info('Embedding has '.count($vector).' numbers');

    return self::SUCCESS;
}
```

## Check it

```bash
sail artisan showroom:ai-check
# Chat model says: ready
# Embedding has 768 numbers
```

If chat fails with a GPU error, your driver may be too old for Ollama's GPU build. Run it on the
CPU instead (Ollama's `num_gpu` option set to 0). It's slower, but it works.

## In showroom-ai

- `config/ai.php`: every provider configured, Ollama the default.
- `app/Ai/Agents/HealthCheckAgent.php` and `app/Console/Commands/CheckAi.php`.
- `app/Ai/LocalModelOptions.php`: the CPU fallback, kept in one place.
- `docs/adr/001-local-llm-via-ollama.md`.

## Say it

> "Each model call is an agent class: the instructions, temperature and limits for one job, in
> one place. The provider is configuration: Ollama locally by default, and a hosted model is an
> environment variable away, with no code change."
