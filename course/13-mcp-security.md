# 13. MCP, safely

**You'll build:** personal access tokens that can only open the MCP endpoint, tools that act as the token's owner, masking on the way out, and the one tool that writes.

## Why

An MCP client is a powerful new way into your data, and its results often go to a **cloud
model**. Three questions decide whether it's safe:

1. **Who is calling?** A token tied to one person, which only opens `/mcp` and can be revoked.
2. **What may they see?** Exactly what that person sees in the app, and no more.
3. **What leaves?** Free text is masked on the way out, the same as on the way into the index.

## The idea

```
Claude Desktop ──Bearer token──▶ auth:sanctum ──▶ abilities:mcp ──▶ throttle:mcp ──▶ tool
                                  who?             only MCP?         60/min           │
                                                                                      ▼
                                                    Lead::visibleTo($user), policies, PiiMasker
```

## Build it

### 1. Tokens that only open MCP

```bash
sail composer require laravel/sanctum
```

Give `User` the `HasApiTokens` trait. Then add a settings page where people create and revoke
their own tokens:

```php
// app/Http/Controllers/Settings/McpTokenController.php
public const ABILITY = 'mcp';   // tokens open the MCP endpoint, and nothing else

public function store(Request $request)
{
    $data = $request->validate(['name' => ['required', 'string', 'max:60']]);   // name it after the device
    $token = $request->user()->createToken($data['name'], [self::ABILITY]);
    // Show the plain text once. Sanctum stores only a hash of it.
    return back()->with('newToken', $token->plainTextToken);
}

public function destroy(Request $request, int $token)
{
    // Scoped to the user's own tokens, so nobody can revoke someone else's by guessing an id.
    $request->user()->tokens()->whereKey($token)->delete();
    return back();
}
```

Give the page a ready-to-paste Claude Desktop config:

```json
{
  "mcpServers": {
    "showroom": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost/mcp", "--header", "Authorization:Bearer ${SHOWROOM_TOKEN}"],
      "env": { "SHOWROOM_TOKEN": "paste-your-token" }
    }
  }
}
```

### 2. A rate limit of its own

```php
// app/Providers/AppServiceProvider.php, in boot()
RateLimiter::for('mcp', fn ($request) => Limit::perMinute(60)->by($request->user()?->id ?: $request->ip()));
```

### 3. Acting as the user, for every tool

```php
// app/Mcp/Concerns/ActsForStaff.php
trait ActsForStaff
{
    protected function staff(Request $request): User
    {
        $user = $request->user();
        if (! $user instanceof User) {
            throw new AuthenticationException('Connect with a Showroom access token.');
        }
        return $user;
    }

    /** "Not found" and "not yours" give the same answer, so a client can't probe for ids. */
    protected function visibleLead(User $user, mixed $id): ?Lead
    {
        return Lead::visibleTo($user)->with('customer')->find((int) $id);
    }

    /** Results may go to a cloud model: mask free text on the way out. */
    protected function mask(?string $text): ?string
    {
        return $text === null ? null : app(PiiMasker::class)->mask($text);
    }
}
```

### 4. The one tool that writes

```php
// app/Mcp/Tools/LogActivity.php
#[Name('log_activity')]
#[Description("Add an entry to a lead's timeline, as you. Use call, email, sms or meeting for real contact (this resets the stale-lead clock), or note for an internal note. Confirm the wording with the user before logging.")]
#[IsDestructive(false)]
#[IsIdempotent(false)]
class LogActivity extends Tool
{
    use ActsForStaff;

    public function handle(Request $request, LogActivityAction $logActivity): Response|ResponseFactory
    {
        $user = $this->staff($request);
        $args = $request->validate([
            'lead_id' => ['required', 'integer'],
            'type' => ['required', 'in:call,email,sms,meeting,note'],
            'body' => ['required', 'string', 'min:2', 'max:4000'],
        ]);

        $lead = $this->visibleLead($user, $args['lead_id']);
        if (! $lead) {
            return Response::error("There's no lead #{$args['lead_id']} that you can see. Use search_leads to find one.");
        }

        // Seeing a lead and changing it can be different rights: check the policy, like the UI does.
        Gate::forUser($user)->authorize('update', $lead);

        // The same action the lead page uses, so the rules match exactly. Marked as written
        // through MCP, so a manager can tell which notes an assistant wrote.
        $activity = $logActivity->handle($lead, $user, $args['type'], $args['body'], ['via' => 'mcp']);

        return Response::structured(['logged' => true, 'activity_id' => $activity->id]);
    }

    public function schema(JsonSchema $schema): array
    {
        return [
            'lead_id' => $schema->integer()->required(),
            'type' => $schema->string()->enum(['call', 'email', 'sms', 'meeting', 'note'])->required(),
            'body' => $schema->string()->required()->description('What happened, in plain words.'),
        ];
    }
}
```

If you don't have a `LogActivity` action yet, extract one from your lead page's controller now.
**Business rules live in actions, so the web app and the MCP tools share them.**

### 5. Locally, over stdio

A client like Claude Desktop can also launch `php artisan` directly, with no HTTP request to carry a token. Then the command signs in as a named user:

```bash
php artisan showroom:mcp --user=marcus@example.test
```

Anyone who can run artisan already has the whole database, so this is no weaker.

## Check it

```php
it('runs tools as the token owner, and refuses other tokens', function () {
    $rep = User::factory()->create(['role' => UserRole::Rep]);
    Lead::factory()->create(['assigned_user_id' => $rep->id]);
    Lead::factory()->count(3)->create();
    $token = $rep->createToken('test', ['mcp'])->plainTextToken;

    $this->postJson('/mcp', ['jsonrpc' => '2.0', 'id' => 1, 'method' => 'tools/call',
        'params' => ['name' => 'search_leads', 'arguments' => []]], ['Authorization' => "Bearer {$token}"])
        ->assertOk()->assertJsonPath('result.structuredContent.count', 1);

    $other = $rep->createToken('reports', ['reports'])->plainTextToken;
    $this->postJson('/mcp', ['jsonrpc' => '2.0', 'id' => 1, 'method' => 'tools/list'], ['Authorization' => "Bearer {$other}"])
        ->assertForbidden();
});
```

## In showroom-ai

- `app/Mcp/Concerns/ActsForStaff.php`, `app/Mcp/Tools/LogActivity.php` and `app/Actions/Leads/LogActivity.php`.
- `app/Http/Controllers/Settings/McpTokenController.php` and `resources/js/pages/settings/McpAccess.vue`.
- `app/Console/Commands/StartMcpServer.php` (stdio) and `docs/MCP.md`.
- `tests/Feature/Mcp/McpAuthTest.php`.

## Say it

> "MCP runs as the person who owns the token. The token can only open the MCP endpoint, it has
> its own rate limit, and it can be revoked. Every tool goes through the same scopes and
> policies as the web app, and free text is masked on the way out, because results may go to a
> cloud model. The one tool that writes checks the update policy, reuses the same action as the
> UI, and marks its entries as written through MCP."
