# 12. An MCP server

**You'll build:** the CRM as a Model Context Protocol server, with read-only tools, a resource and a reusable prompt, so an AI client like Claude Desktop can work in it.

## Why

Your assistant lives inside your app. But people also use general AI clients, like Claude
Desktop, an IDE or their own agents, and want those to reach the CRM: "plan my calls for today",
"what's our deposit policy?", "log that I spoke to Natalie". Without a standard, every client
needs its own integration.

**MCP** is that standard: an open protocol through which an AI client discovers what a server
offers, then calls it. Build the server once, and any MCP client can use it.

## The idea

An MCP server offers three kinds of thing:

| Kind | What it is | In Showroom |
|---|---|---|
| **Tools** | Actions the model can call, with a JSON schema for their arguments | `search_leads`, `get_customer_timeline`, `find_matching_vehicles`, `search_knowledge_base`, `pipeline_summary`, `log_activity` |
| **Resources** | Things the client can read in full, by URI | `showroom://policies`, and each policy document |
| **Prompts** | Reusable instructions the user picks from a menu | `daily_lead_review`: who to call today, and what to say |

The conversation is JSON-RPC: the client calls `tools/list` to learn what exists, then
`tools/call` with a name and arguments. The client's model decides which tool to call from each
tool's **name, description and schema**, so write those for a model, the way you'd write
documentation for a new colleague.

```
Claude Desktop ──tools/list──▶ ShowroomServer ──▶ [6 tools, each with a description and schema]
               ──tools/call {search_knowledge_base, {query: "deposit refund"}}──▶ the same HybridRetriever
               ◀── passages, with a source label and a URL each
```

## Build it

### 1. Install

```bash
sail composer require laravel/mcp
```

### 2. A read-only tool

The tools reuse the app's own code. `search_knowledge_base` calls the same retriever as the
assistant, with the same user, so it returns the same scoped results.

```php
// app/Mcp/Tools/SearchKnowledgeBase.php
#[Name('search_knowledge_base')]
#[Description("Search the dealership's knowledge: policy documents, the vehicle inventory, and the notes on leads you can see. Returns the most relevant passages with their source. Answer from these and cite the source; don't guess at policy details.")]
#[IsReadOnly]
class SearchKnowledgeBase extends Tool
{
    public function handle(Request $request, HybridRetriever $retriever): Response|ResponseFactory
    {
        $user = $request->user();   // who the token belongs to (chapter 13)
        $args = $request->validate([
            'query' => ['required', 'string', 'min:2', 'max:500'],
            'limit' => ['nullable', 'integer', 'min:1', 'max:10'],
        ]);

        $results = $retriever->search($args['query'], $user, $args['limit'] ?? 5);
        if ($results === []) {
            return Response::text('Nothing in the knowledge base matches that.');
        }

        return Response::structured(['passages' => array_map(fn (Chunk $c) => [
            'source' => $c->heading,
            'type' => $c->source_type,
            'text' => $c->content,          // already masked when it was indexed
        ], $results)]);
    }

    public function schema(JsonSchema $schema): array
    {
        return [
            'query' => $schema->string()->required()->description('A question or keywords. Policy codes (F-204), stock numbers (S1046) and VINs match exactly.'),
            'limit' => $schema->integer()->min(1)->max(10)->description('How many passages (default 5).'),
        ];
    }
}
```

Build `search_leads` the same way, on `Lead::visibleTo($user)`. `get_customer_timeline` takes a
lead id, and `find_matching_vehicles` calls the `VehicleMatcher` from chapter 10.

### 3. A resource and a prompt

```php
// app/Mcp/Resources/PolicyIndex.php
#[Name('policies')]
#[Uri('showroom://policies')]
#[MimeType('text/markdown')]
#[Description('Every dealership policy, with the URI to read each one in full.')]
class PolicyIndex extends Resource
{
    public function handle(Request $request): Response
    {
        $lines = Document::where('status', 'ready')->orderBy('title')->get()
            ->map(fn ($d) => "- [{$d->title}](showroom://policies/{$d->id})")->implode("\n");
        return Response::text("# Dealership policies\n\n{$lines}");
    }
}
```

```php
// app/Mcp/Prompts/DailyLeadReview.php
#[Name('daily_lead_review')]
#[Description('Start-of-day review: who needs a call today, what to say, and what stock to mention.')]
class DailyLeadReview extends Prompt
{
    public function handle(Request $request): Response
    {
        return Response::text(<<<'PROMPT'
            Help me plan my day in the Showroom CRM.
            1. Call pipeline_summary and tell me in two sentences how the pipeline looks.
            2. Call search_leads with stale_only=true and pick the 3 leads that most need attention.
            3. For each: get_customer_timeline, then find_matching_vehicles, then suggest a next step and an opening line.
            Don't log anything to the CRM unless I ask you to.
            PROMPT);
    }
}
```

### 4. The server, and its route

```php
// app/Mcp/Servers/ShowroomServer.php
#[Name('Showroom')]
#[Version('0.1.0')]
#[Instructions(<<<'TEXT'
    Showroom is a car dealership's CRM. You act as the signed-in staff member and see only the leads they can see.
    - Start broad with pipeline_summary or search_leads, then drill into one lead with get_customer_timeline.
    - Answer policy questions from search_knowledge_base and name the policy. Never guess at rates, prices or rules.
    - log_activity writes to a customer's timeline under the user's name. Confirm the exact text with the user first.
    TEXT)]
class ShowroomServer extends Server
{
    protected array $tools = [PipelineSummary::class, SearchLeads::class, GetCustomerTimeline::class,
        FindMatchingVehicles::class, SearchKnowledgeBase::class, LogActivity::class];
    protected array $resources = [PolicyIndex::class];
    protected array $prompts = [DailyLeadReview::class];
}
```

```php
// routes/ai.php (laravel/mcp loads this file)
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp', ShowroomServer::class)->middleware(['auth:sanctum', 'abilities:mcp', 'throttle:mcp']);
Mcp::local('showroom', ShowroomServer::class);   // stdio, for a client that launches artisan
```

The middleware is chapter 13's subject.

## Check it

Use the MCP Inspector, the protocol's official debugging client:

```bash
npx @modelcontextprotocol/inspector
```

Connect it to `http://localhost/mcp` with a token from chapter 13. List the tools, call
`search_knowledge_base` with `deposit refund`, and read the passages that come back.

## In showroom-ai

- `app/Mcp/`: the server, six tools, two resources and a prompt.
- `routes/ai.php` and `docs/MCP.md` (connecting Claude Desktop, and the security model).
- `tests/Feature/Mcp/ShowroomToolsTest.php`.

## Say it

> "The CRM is also an MCP server: six tools, policy documents as resources, and a daily-review
> prompt. Any MCP client, like Claude Desktop, discovers them and calls them by name. The tools
> reuse the app's own code: the same retriever, the same matching, the same scopes. It's a
> second front door into the same rules, not a back door around them."
