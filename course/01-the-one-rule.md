# 1. The CRM and the one rule

**You'll build:** users with roles, customers and leads, a `visibleTo()` scope and a policy that agree with each other.

## Why

Before any AI, decide **who can see what**, and put that decision in exactly one place. Every
feature after this one uses it: the pages, the assistant's search (chapter 6), and the tools an
AI client calls (chapter 13). If the assistant had its own idea of who can see a customer, it
would eventually show a salesperson a lead that isn't theirs, and quote their phone number while
it was at it.

## The idea

A **sales rep** sees only the leads assigned to them. A **manager** sees the whole pipeline.
The rule is written once, as a query scope, so the database does the filtering:

```
pages ─────────┐
search (ch. 6) ┼──▶ Lead::visibleTo($user) ──▶ WHERE assigned_user_id = ?
MCP (ch. 13) ──┘
```

## Build it

### 1. A role on each user

```bash
sail artisan make:enum UserRole
```

```php
// app/Enums/UserRole.php
enum UserRole: string
{
    case Rep = 'rep';
    case Manager = 'manager';

    /** Managers see every lead. Reps see their own. */
    public function seesWholePipeline(): bool
    {
        return $this === self::Manager;
    }
}
```

Add a `role` string column to `users` in a migration. Then cast it, and add a helper:

```php
// app/Models/User.php
protected function casts(): array
{
    return [/* ... */ 'role' => UserRole::class];
}

public function seesWholePipeline(): bool
{
    return $this->role->seesWholePipeline();
}
```

### 2. Customers and leads

```bash
sail artisan make:model Customer -mf
sail artisan make:model Lead -mf
```

A customer has a `name`, `email` and `phone`. A lead belongs to a customer, has an `assigned_user_id`, and records what they want:

```php
// the leads migration
$table->foreignId('customer_id')->constrained()->cascadeOnDelete();
$table->foreignId('assigned_user_id')->nullable()->constrained('users');
$table->string('stage')->default('new');      // new, contacted, test_drive, negotiation, won, lost
$table->text('interest');                     // "a 3-row SUV that tows 2,000 lb, around $45,000"
$table->unsignedInteger('budget_max')->nullable();
$table->timestamp('last_contacted_at')->nullable();
```

### 3. The one rule, as a scope

```php
// app/Models/Lead.php
use Illuminate\Database\Eloquent\Attributes\Scope;

#[Scope]
protected function visibleTo(Builder $query, User $user): void
{
    if (! $user->seesWholePipeline()) {
        $query->where('assigned_user_id', $user->id);
    }
}
```

The filter is part of the SQL. Nothing out of scope is ever loaded into PHP, so there's
nothing to forget to filter out later.

### 4. A policy that agrees with the scope

```bash
sail artisan make:policy LeadPolicy --model=Lead
```

```php
public function view(User $user, Lead $lead): bool
{
    // Must match Lead::visibleTo(), so a list never shows a lead that would 403 when clicked.
    return $user->seesWholePipeline() || $lead->assigned_user_id === $user->id;
}

public function update(User $user, Lead $lead): bool
{
    return $this->view($user, $lead);
}
```

**The scope answers "which leads may I list?" The policy answers "may I open or change this one?"** They must agree.

### 5. Something to summarise a lead

Later chapters describe a lead to a model in one paragraph. Add the method now:

```php
public function summary(): string
{
    return implode(' ', array_filter([
        "{$this->customer->name} is in the {$this->stage} stage.",
        "Looking for: {$this->interest}",
        $this->budget_max ? 'Budget up to $'.number_format($this->budget_max).'.' : null,
    ]));
}
```

## Check it

```php
// tests/Feature/LeadVisibilityTest.php
it('shows a rep only their own leads, and a manager all of them', function () {
    $rep = User::factory()->create(['role' => UserRole::Rep]);
    $manager = User::factory()->create(['role' => UserRole::Manager]);
    Lead::factory()->create(['assigned_user_id' => $rep->id]);
    Lead::factory()->count(3)->create();

    expect(Lead::visibleTo($rep)->count())->toBe(1)
        ->and(Lead::visibleTo($manager)->count())->toBe(4);
});
```

```bash
sail artisan test --filter=LeadVisibility
```

## In showroom-ai

- `app/Models/Lead.php`: `visibleTo()`, `open()`, `stale()` and `summary()`.
- `app/Policies/LeadPolicy.php`: also says that reassigning and deleting are a manager's call.
- `tests/Feature/Crm/LeadVisibilityTest.php`.

## Say it

> "There's one place that decides who can see what: a query scope on leads, and a policy that
> matches it. The pages, the assistant's search and every MCP tool go through it, so the AI can
> never show someone a record they couldn't open themselves."
