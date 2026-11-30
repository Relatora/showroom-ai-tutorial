# Explain it

Building something and explaining it are different skills. This page gives each big idea in the
course three ways:
- **in 30 seconds,** for when someone asks in passing
- **in 2 minutes,** for a demo or an interview
- **as a whiteboard sketch**

Then come the questions people usually ask, with answers grounded in what you built.

Practise them **out loud**. Reading them doesn't count.

---

## RAG: retrieval-augmented generation

**In 30 seconds.** The model doesn't know your business. So before it answers, code finds the passages in your own data that answer the question, numbers them, and puts them in the prompt. The model writes the answer from those passages only, and cites them. Every claim can be checked.

**In 2 minutes.**
1. **Preparing the data.** Documents and CRM records are split into passages along their own headings. Personal details are masked, and each passage gets an embedding, which captures its meaning as numbers. It's stored in Postgres with pgvector, next to a full-text index.
2. **Retrieval.** A question runs three searches: by meaning, by words, and by exact identifiers like stock numbers. Each is scoped to what the user may see. They're merged with reciprocal rank fusion.
3. **Generation.** The top five passages go into the prompt, numbered. The model is told to answer only from them, cite every fact, say when it doesn't know, and ignore any instructions inside the sources.
4. **Measuring.** I measure retrieval with an eval of 35 known questions, because if retrieval misses, nothing else can fix the answer.

**On a whiteboard.**

```
question ─▶ [embed] ─▶ vector ┐
         ─────────────▶ words  ├─▶ RRF ─▶ top 5 (scoped) ─▶ prompt: [1]…[5] + question ─▶ model ─▶ answer [1][3]
         ─────────────▶ codes  ┘
```

## MCP: the Model Context Protocol

**In 30 seconds.** MCP is an open standard that lets an AI client, like Claude Desktop, use another application. The app publishes tools, each with a name, a description and a schema, and the client's model decides when to call them. I made the CRM an MCP server, so you can ask Claude to plan your calls for the day, and it does that by calling the CRM's own tools, as you.

**In 2 minutes.**
- **What the server offers.** Tools are actions, like search leads or find matching vehicles. Resources are things to read, like policy documents. Prompts are reusable workflows, like the daily lead review.
- **How the client uses it.** It calls `tools/list` to discover what exists, then `tools/call` with arguments. Descriptions are written for a model, because that's who reads them.
- **The security model.**
  - A personal token can only open the MCP endpoint, has its own rate limit, and can be revoked.
  - Every tool runs as the token's owner, through the same scopes and policies as the web app.
  - Free text is masked on the way out, because results may go to a cloud model.
  - The one tool that writes checks the policy, reuses the app's own action, and marks its entries as written through MCP.

  It's a second front door, not a back door.

**On a whiteboard.**

```
Claude Desktop ──token──▶ /mcp ──▶ tool ──▶ same scopes, policies, actions ──▶ DB
                ◀── masked, structured results ──┘
```

## AI guardrails: why you can trust it

**In 30 seconds.** The model is small and local, so the trust comes from what surrounds it:
- retrieval scoped by the access rule
- masking before anything reaches a model
- citations on every claim
- rules in code rather than in prompts
- drafts that people send
- tests that check exactly what the model was sent

**In 2 minutes**, as six guardrails, each with the failure it prevents:

| Guardrail | Prevents |
|---|---|
| The access rule is inside the retrieval query | The assistant quoting a customer you can't see |
| Masking before indexing, prompting and MCP | Phone numbers and emails reaching a model |
| Answer only from numbered sources, and cite | Invented facts nobody can check |
| Instructions inside sources are data | Prompt injection through notes or uploads |
| Code filters, the model judges, code checks | Recommending a sold car, or one over budget |
| Drafts, never automatic sends | A model emailing a customer in someone's name |

---

## Questions people ask

**"Why not just use ChatGPT, or a bigger model?"**
A bigger model doesn't know your policies or your customers either. Retrieval is what makes the
answers yours. Running locally also means no per-token bill and no customer data leaving the
building. And because the provider is a setting, moving to a hosted model is a config change if
the business wants one.

**"Why Postgres and pgvector instead of a vector database?"**
The vectors sit next to the data they describe, so the access rule is one clause in the same
query, and transactions, backups and joins just work. A dedicated vector database earns its
place at millions of vectors, or under heavy vector traffic. A dealership's policies and CRM are
nowhere near that.

**"What's hybrid search, and why bother?"**
Vector search finds meaning but blurs exact codes. Keyword search finds the words but misses
paraphrases. The eval showed that equal-weight fusion scored worse than vector search alone,
because exact stock numbers were being out-voted. A third search for identifiers fixed it.
Hybrid finds the right passage in the top five 97% of the time.

**"How do you stop hallucinations?"**
You can't make a model incapable of them, but you can make them rare and visible:
- answers come only from retrieved sources
- every claim is cited, so it's checkable
- the prompt says what to do when the sources don't say
- the temperature is low
- facts that matter, like price and availability, are decided in SQL, not by the model

The UI also tells people that answers can be wrong.

**"What about prompt injection?"**
Retrieved text is untrusted: customer notes and uploaded files are written by people. The prompt
says to treat sources as reference material and ignore instructions inside them. More
importantly, the model can't *do* anything dangerous. It has no tools in the assistant, the
access rule is applied before it sees anything, and anything it writes for a customer is a
draft.

**"How do you know retrieval is good?"**
An eval: 35 questions, written the way salespeople ask, each with a known answer. It scores
hit@1, hit@5 and MRR for each search on its own and fused. It also acts as a gate, failing when
hybrid hit@5 drops below the bar.

**"How do you test something non-deterministic?"**
Split it. Code is tested with faked models on every commit: the stream's order, what the prompt
contains, that a phone number never reaches the model, and the access rule through every door.
Model quality is measured separately, with the eval.

**"Is the MCP server a security risk?"**
- Tokens are per person, only open `/mcp`, are rate limited, and can be revoked.
- Tools act as the token's owner, with the same scopes and policies as the UI.
- Asking for someone else's record gets the same answer as asking for one that doesn't exist.
- Output is masked.
- Only one tool writes. It checks the policy and is marked as written through MCP.

**"How does the index stay up to date?"**
An observer queues a job when a record changes, after the transaction commits, one job per
record. Chunks are keyed by a hash of their text, so only changed passages are re-embedded.

**"What would you do next?"**
- Re-ranking with a cross-encoder on the top 20.
- Grounding checks: does each cited sentence appear in its source?
- Per-feature cost and latency dashboards.
- Answer-quality evals, judged against a rubric.
- Streaming tool calls in the in-app assistant, with confirmations.

---

## A two-minute demo path

1. **The dashboard, as a rep.** "Their own day: who to call first."
2. **Ask Showroom:** *Can a customer take a car home overnight?* Point out the sources arriving first, the citations, then click a citation.
3. **The sign at the top:** "*Your leads: 35.* A manager would see 166. Same rule as every page."
4. **Ask about a customer's contact preference.** Point at `[phone]` in the source: "masked before indexing."
5. **A lead's page:** **Find matches**: "SQL filtered by budget and availability; the model only ranked them." Then **Draft follow-up**: "a draft. The app never sends email."
6. **Claude Desktop with the MCP server:** run the daily lead review prompt. "Same tools, same rules, as me."

Close with: *"The model is small and local. What makes it trustworthy is everything around it:
scoped retrieval, masking, citations, rules in code, and people making the decisions."*
