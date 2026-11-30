# Build an AI CRM: RAG, guarded model calls and MCP, in Laravel

A learn-by-building course. Over 14 chapters you build **Showroom**, a small CRM for a car dealership. It gets an AI assistant that:

- answers questions from the dealership's own policies, stock and customer notes, with a citation for every claim
- never shows a salesperson a customer they aren't allowed to see
- matches stock to a customer without inventing cars
- drafts follow-up emails that a person sends
- opens the whole CRM to AI clients like Claude Desktop through the Model Context Protocol (MCP)

Everything runs on your machine, for free. The models are local (Ollama), the database is PostgreSQL with pgvector, and Docker runs the stack through Laravel Sail. You need no API keys.

The finished version of everything you build here is
[showroom-ai](https://github.com/Relatora/showroom-ai). Each chapter ends with the files to read in
that repo, so you can compare your version with one that has been measured, tested and hardened.

## What you'll be able to explain at the end

| Idea | Where you build it |
|---|---|
| **RAG**: retrieve, augment, generate | Chapters 3 to 9 |
| **Embeddings** and vector search, in the database you already have | Chapters 4 and 6 |
| **Hybrid search** and reciprocal rank fusion, and why one ranking isn't enough | Chapter 6 |
| **Measuring** retrieval with an eval, instead of guessing | Chapter 7 |
| **Citations**, and the prompt rules that keep a small model honest | Chapter 8 |
| **Prompt injection**, and treating retrieved text as data | Chapter 8 |
| **Streaming** answers with server-sent events | Chapter 9 |
| **Structured output**, and checking it in code | Chapter 10 |
| **People decide**: drafts, not automatic sends | Chapter 11 |
| **MCP**: tools, resources and prompts for AI clients | Chapters 12 and 13 |
| **Access control** that holds for pages, search and AI clients alike | Chapters 1, 6 and 13 |
| **Privacy**: masking personal data before any model sees it | Chapters 3 and 13 |
| **Testing AI features** without calling a model | Chapter 14 |

## The chapters

| # | Chapter | You build |
|---|---|---|
| 0 | [Before you start](course/00-before-you-start.md) | The stack: Sail, Postgres with pgvector, Redis, Ollama |
| 1 | [The CRM and the one rule](course/01-the-one-rule.md) | Leads, a `visibleTo()` scope, a policy |
| 2 | [Talking to a local model](course/02-local-models.md) | The Laravel AI SDK, Ollama, a health-check agent |
| 3 | [Chunks and masking](course/03-chunks-and-masking.md) | A chunker, and a PII masker |
| 4 | [Embeddings and pgvector](course/04-embeddings-and-pgvector.md) | The `chunks` table: a vector column, and a generated full-text column |
| 5 | [Keeping the index current](course/05-indexing-pipeline.md) | An indexer, an observer and a queued job |
| 6 | [Hybrid retrieval](course/06-hybrid-retrieval.md) | Vector, keyword and identifier searches, fused with RRF |
| 7 | [Measuring retrieval](course/07-measuring-retrieval.md) | An eval command: hit@k and MRR |
| 8 | [Cited answers](course/08-cited-answers.md) | The assistant agent and its prompt |
| 9 | [Streaming the answer](course/09-streaming.md) | Server-sent events: sources first, then the answer |
| 10 | [Code filters, the model judges](course/10-code-filters-model-judges.md) | Stock matching with structured output |
| 11 | [Drafts, not sends](course/11-drafts-not-sends.md) | A follow-up email writer |
| 12 | [An MCP server](course/12-mcp-server.md) | Tools, a resource and a prompt for AI clients |
| 13 | [MCP, safely](course/13-mcp-security.md) | Personal tokens, acting as the user, the one tool that writes |
| 14 | [Testing AI features](course/14-testing-ai.md) | Fakes, and tests for the stream, the scope and MCP |

Then read [Explain it](explain-it/README.md): how to talk through RAG, MCP and AI guardrails in
30 seconds, in 2 minutes, and on a whiteboard, with the questions people usually ask. The
[glossary](explain-it/glossary.md) defines every term the course uses.

## How each chapter works

Every chapter has the same parts:

1. **Why.** The problem, in a paragraph.
2. **The idea.** The concept, with a diagram where it helps.
3. **Build it.** Steps with complete code. Type it out rather than pasting it; you'll remember it.
4. **Check it.** A command or a test that proves it works.
5. **In showroom-ai.** The files to read for the finished, hardened version.
6. **Say it.** One or two sentences that explain what you built, the way you'd say it to a colleague or in an interview.

## Walkthrough videos

There are four narrated videos of the finished app:
- **The codebase.** 15 stops through the code, with real excerpts.
- **The architecture.** Animated diagrams of indexing, retrieval, a streamed answer and MCP.
- **The screens.** The app, screen by screen.
- **Usability.** Eight choices that make an AI feature trustworthy.

Watch the architecture video before chapter 3, and the codebase video after chapter 14. The
videos live in the `showroom-walkthrough` folder next to this one, under `videos/`.

## Prerequisites

- **PHP and Laravel.** Comfortable with routes, controllers, Eloquent, migrations and queues. You don't need to know anything about AI.
- **Docker, Node 22+ and [Ollama](https://ollama.com).**
- **A GPU helps but isn't required.** On a CPU, answers take 20 to 60 seconds instead of a few.

## A note on versions

The course uses Laravel 13, PHP 8.4, `laravel/ai` 1.x and `laravel/mcp` 1.x. These packages are new and move quickly. If a class or method has been renamed in your version, the idea in the chapter still holds: check the package's docs for the new name, and compare with the working code in showroom-ai.
