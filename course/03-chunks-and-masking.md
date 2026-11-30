# 3. Chunks and masking

**You'll build:** a chunker that cuts documents into passages that each answer one question, and a masker that removes personal details before anything is stored or sent to a model.

> Watch the **architecture video** now if you haven't: diagrams 3 and 4 show this chapter and the next five.

## Why

RAG stands for **retrieval-augmented generation**: find the right passages in your own data, put
them in the prompt, and have the model answer from them. Everything rests on the first step.
**If retrieval misses, the answer is wrong, however good the model is.**

Retrieval works on **chunks**: passages short enough to be about one thing. A whole 20-page
policy as one vector is a blur, and a single sentence loses its context. Somewhere between
the two, split along the document's own structure, works best.

And before any text is stored or sent to a model, **mask** what doesn't need to be there: phone
numbers, emails and card numbers.

## The idea

```
policy.md ──▶ split on headings ──▶ pack paragraphs (~1,800 chars) ──▶ carry last paragraph over ──▶ mask
                 a section is        small enough to be              so an answer that          [phone] [email]
                 about one thing     about one question              straddles a cut survives
```

Each chunk keeps its **heading** ("Trade-in Appraisal Policy (F-204): How long an offer is
valid"). The heading is shown in citations, and boosts keyword search in chapter 4.

## Build it

### 1. A draft chunk

```php
// app/Services/Knowledge/ChunkDraft.php
final readonly class ChunkDraft
{
    public function __construct(public string $content, public ?string $heading = null) {}

    /** Keyed by its text, so re-indexing unchanged text can skip the embedding (chapter 5). */
    public function hash(): string
    {
        return hash('sha256', ($this->heading ?? '')."\n".$this->content);
    }

    /** The heading travels with the text: "F-204: How long an offer is valid" helps the match. */
    public function textForEmbedding(): string
    {
        return $this->heading ? "{$this->heading}\n\n{$this->content}" : $this->content;
    }
}
```

### 2. The chunker

```php
// app/Services/Knowledge/Chunker.php
class Chunker
{
    public function __construct(private int $maxChars = 1800, private int $overlapChars = 300) {}

    /** @return list<ChunkDraft> */
    public function split(string $text, ?string $title = null): array
    {
        $drafts = [];
        foreach ($this->sections($text) as [$heading, $body]) {
            $heading = $heading && $title ? "{$title}: {$heading}" : ($heading ?? $title);
            foreach ($this->pack($this->paragraphs($body)) as $content) {
                $drafts[] = new ChunkDraft($content, $heading);
            }
        }
        return $drafts;
    }

    /** Markdown headings start a new section. */
    private function sections(string $text): array
    {
        $sections = []; $heading = null; $buffer = [];
        foreach (explode("\n", str_replace("\r\n", "\n", $text)) as $line) {
            if (preg_match('/^#{1,6}\s+(.+)$/', $line, $m)) {
                if (trim(implode("\n", $buffer)) !== '') $sections[] = [$heading, implode("\n", $buffer)];
                $heading = trim($m[1]); $buffer = [];
                continue;
            }
            $buffer[] = $line;
        }
        if (trim(implode("\n", $buffer)) !== '') $sections[] = [$heading, implode("\n", $buffer)];
        return $sections;
    }

    private function paragraphs(string $body): array
    {
        return array_values(array_filter(array_map('trim', preg_split("/\n{2,}/", $body))));
    }

    /** Fill each chunk up to maxChars; start the next with the last paragraph again (overlap). */
    private function pack(array $paragraphs): array
    {
        $chunks = []; $current = [];
        foreach ($paragraphs as $p) {
            if ($current && strlen(implode("\n\n", [...$current, $p])) > $this->maxChars) {
                $chunks[] = implode("\n\n", $current);
                $last = end($current);
                $current = strlen($last) <= $this->overlapChars ? [$last] : [];
            }
            $current[] = $p;
        }
        if ($current) $chunks[] = implode("\n\n", $current);
        return $chunks;
    }
}
```

### 3. The masker

```php
// app/Services/Knowledge/PiiMasker.php
/**
 * With a local model nothing leaves the building anyway, but the habit matters: the day someone
 * switches to a hosted model, customer phone numbers and emails still never go out. Names stay,
 * because "what did Natalie say about towing?" is exactly what people ask.
 */
class PiiMasker
{
    private const PATTERNS = [
        '/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/i' => '[email]',
        '/(?<!\d)(?:\+?1[\s.-]?)?\(?\d{3}\)?[\s.-]?\d{3}[\s.-]?\d{4}(?!\d)/' => '[phone]',
        '/(?<!\d)(?:\d[ -]?){13,19}(?!\d)/' => '[card number]',
    ];

    public function mask(string $text): string
    {
        return (string) preg_replace(array_keys(self::PATTERNS), array_values(self::PATTERNS), $text);
    }
}
```

## Check it

```php
it('masks contact details but keeps names', function () {
    expect(app(PiiMasker::class)->mask('Call Natalie at 416-555-0199 or nat@example.com'))
        ->toBe('Call Natalie at [phone] or [email]');
});

it('splits on headings and keeps the heading on every chunk', function () {
    $chunks = (new Chunker)->split("# Offers\nValid for 7 days.\n\n# Deposits\nRefundable for 48 hours.", 'F-204');
    expect($chunks)->toHaveCount(2)
        ->and($chunks[1]->heading)->toBe('F-204: Deposits');
});
```

## In showroom-ai

- `app/Services/Knowledge/Chunker.php`: also handles the numbered and all-caps headings that PDFs use, and normalises PDF whitespace.
- `app/Services/Knowledge/PiiMasker.php`, `ChunkDraft.php` and `TextExtractor.php` (PDF to text).

## Say it

> "Retrieval quality decides answer quality, so chunking matters: split on the document's own
> headings, pack paragraphs to a few hundred tokens, and overlap so nothing falls in a gap. And
> personal details are masked before anything is stored or sent to a model."
