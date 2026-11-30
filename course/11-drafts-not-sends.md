# 11. Drafts, not sends

**You'll build:** a follow-up email writer that drafts from the lead's timeline, with personal details masked, into an editable box that a person sends.

## Why

Some AI output goes to customers under a person's name. The right amount of trust for that is
**a draft**: the model saves the salesperson ten minutes, and the salesperson reads, fixes and
sends it. The app never emails a customer by itself.

## The idea

- **Context, not a template.** Give the model the customer's summary, the last five timeline entries in order, and the vehicles to mention, so the email is clearly about this customer.
- **A warmer temperature** (0.6), because this time the job is writing, not looking up facts.
- **Masking on the way in.** The email doesn't need anyone's phone number, and the model shouldn't see it.
- **Rules against invention.** Only quote numbers that appear in the prompt, and never invent specs, prices or promotions.

## Build it

```php
// app/Ai/Agents/FollowUpWriter.php
#[MaxTokens(350)]
#[Temperature(0.6)]
#[Timeout(300)]
class FollowUpWriter implements Agent
{
    use Promptable;

    public function __construct(private User $rep) {}

    public function instructions(): string
    {
        return <<<PROMPT
            You write follow-up emails for {$this->rep->name}, a salesperson at a car dealership.
            Write the email body only: no subject line, no placeholders in square brackets.
            - Warm, specific and short: 80 to 140 words. Start with the reason you're writing.
            - Refer to something concrete from the customer's history so it's clearly not a template.
            - If vehicles are listed, mention them with one detail that matters to this customer. Only quote numbers that appear above; never invent specs, prices, rates or promotions.
            - End with one clear, low-pressure next step, then sign off with "{$this->rep->name}".
            PROMPT;
    }

    public static function promptFor(Lead $lead, iterable $vehicles = []): string
    {
        $masker = app(PiiMasker::class);

        // Newest five, then flipped, so the model reads the story in order.
        $timeline = $lead->activities()->latest('occurred_at')->limit(5)->get()->reverse()
            ->map(fn ($a) => "- {$a->occurred_at->format('M j')}, {$a->type}: ".$masker->mask($a->body))
            ->implode("\n");

        $suggest = collect($vehicles)->map(fn (Vehicle $v) => "- {$v->keyFacts()}")->implode("\n");

        return implode("\n\n", array_filter([
            "Customer: {$lead->summary()}",
            "Customer's first name: ".strtok($lead->customer->name, ' '),
            $timeline !== '' ? "Recent history, oldest first:\n{$timeline}" : 'No contact yet; this is the first email.',
            $suggest !== '' ? "Vehicles to suggest:\n{$suggest}" : null,
            'Write the follow-up email.',
        ]));
    }
}
```

In the UI, put the result in an editable textarea, with **Copy** and **Log as sent email**
buttons. Above the assistant panel, say plainly: *Suggestions only. Nothing is sent for you.*

## Check it

```php
it('never shows the model a phone number', function () {
    $lead->activities()->create(['type' => 'call', 'body' => 'Call me at 416-555-0199', 'occurred_at' => now()]);
    expect(FollowUpWriter::promptFor($lead))->toContain('[phone]')->not->toContain('416-555-0199');
});
```

## In showroom-ai

- `app/Ai/Agents/FollowUpWriter.php`.
- `app/Http/Controllers/Leads/LeadAssistantController.php`: streams the draft, like the assistant.
- On the lead page in the app: the *"Suggestions only. Nothing is sent for you."* label.

## Say it

> "Anything that reaches a customer stays a draft. The model writes from the customer's real
> history, with contact details masked, and is told never to invent numbers. A person reads,
> edits and sends it. The app has no code path that emails a customer."
