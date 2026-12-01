# Context, Retrieval, Caching and Model Choice

Use this file to decide what enters the model's context, where it comes from, how to keep repeated context cheap, and which model tier runs each step.

## 1. Context is a finite budget

Models lose focus as context grows; context should be treated as a finite resource with diminishing returns, and good context engineering looks for the smallest set of high-signal tokens that makes the desired outcome likely [1].

Practical consequences [1]:
- System prompts should be clear and pitched at the right level of abstraction: neither hard-coded brittle logic nor vague guidance.
- Prefer a minimal set of well-separated tools over a large overlapping set.
- Use a few canonical examples instead of a list of every edge case.
- Let agents retrieve context just in time (file paths, queries, links) instead of loading everything up front; a hybrid of some up-front retrieval plus exploration is common.

For long tasks, three documented techniques [1]:
- **Compaction**: summarize a conversation near the limit and continue in a fresh window; clearing old raw tool results is the lightest form.
- **Structured note-taking**: the agent writes notes outside the context window and reads them back later.
- **Sub-agents**: focused workers with clean context windows return condensed results to a coordinating agent.

Implementation detail: `../harness/context-memory-compaction.md`, `../context-engineering/context-fundamentals/guide.md`, `../context-engineering/context-compression/guide.md`, `../context-engineering/filesystem-context/guide.md`.

## 2. Retrieval or tool call

Decision convention of this skill:

| Data | Fetch with | Reason |
|---|---|---|
| Stable knowledge (policies, manuals, product docs) | Retrieval index, or the whole corpus in the prompt if it is small | Changes rarely; can be pre-processed |
| Live state (account, order, ticket, inventory) | Tool call against the system of record at run time | An index built earlier will be stale |
| Small corpus that fits comfortably in context | Put it in the prompt and cache it | Anthropic notes that a knowledge base under roughly 200,000 tokens can be included in full, with prompt caching keeping cost down [2] |

When retrieval is needed, adding chunk-specific context before embedding and combining embeddings with lexical (BM25) search reduced retrieval failures in Anthropic's published experiments, and reranking reduced them further [2]. Measure on your own data before adopting any of these steps.

Chunk size, chunk boundaries and overlap all affect retrieval quality, and there is no universal setting [2]. Conventions of this skill:
- Choose boundaries from the structure of each document type: split documents with explicit sections along those sections so each unit stays whole; split free-form prose at paragraph or topic boundaries rather than at a fixed length that cuts ideas in half.
- Keep the document title, section path, version and access metadata with every chunk; they feed contextual retrieval, filtering and citations.
- Choose the index from the queries: exact identifiers need lexical search, conceptual questions need embeddings; a mixed query set is the usual reason for a hybrid index.
- Build a retrieval eval (questions with the expected source documents, scored on recall at k) before tuning any of these settings.

Retrieved content is untrusted input: documents in a vector store can carry injected instructions, and access control must hold at retrieval time too (OWASP LLM08 Vector and Embedding Weaknesses) [5].

## 3. Prompt caching

Facts from the Anthropic documentation, which may change; verify against the current page before relying on numbers [3]:
- Caching applies to the prompt prefix in the order tools, system, messages; a change early in the prefix invalidates everything after it.
- The default cache lifetime is 5 minutes, refreshed on use; a 1-hour lifetime is available at a higher write price.
- Cache writes cost more than base input tokens and cache reads cost much less; explicit breakpoints are limited in number; prompts below a minimum length are not cached.

Design rules that follow:
- Put stable content first (tool definitions, system instructions, reference documents), volatile content last (timestamps, request ids, user turn).
- Keep tool definitions and their order stable across requests.
- Track cache read and write token counts per request and alert on drops in hit rate.
- Expect silent misses: changing any single tool definition invalidates the cached tool list, and a prefix below the minimum length is simply not cached, with no error.
- Count cost from all usage fields. Where the provider reports cached tokens separately from regular input tokens, the request's real input is the sum of uncached, cache-read and cache-write tokens [3].

### Keep tool results out of the context

In a tool loop every request resends the tool definitions, instructions and all earlier tool results, so cost grows with each call. Two levers act on different parts of that payload [3], [10]:
- **Caching** cuts the repeated stable prefix (tool definitions, instructions); start here, it is usually a one-line change.
- **Programmatic tool calling** lets the model write a script that calls the tools inside a code-execution sandbox; only what the script prints reaches the model. It fits many independent lookups whose results are aggregated (for example scanning a list of records against a threshold) and helps little when the model must reason over each result before choosing the next call. Describe each tool's result format, because code has to parse it.

A convention of this skill: measure input tokens per request before choosing a lever, so you know whether the stable prefix or the accumulated results dominate.

Other providers offer similar prefix caching with different rules; check their documentation. Implementation detail: `../harness/prompt-caching-and-cost.md`, `../context-engineering/context-optimization/guide.md`.

## 4. Model choice and tiering

Anthropic documents two starting strategies [4]: start with a fast, low-cost model and move up where it falls short, or start with the most capable model and optimize down once the task works. Either way, the choice is settled by evals on your own tasks, not by default.

Further levers [4]:
- Some models expose an effort or reasoning setting that trades quality for latency and cost within one model; tuning it is often cheaper than switching models.
- Different steps can use different models; routing easy cases to smaller models is itself a documented workflow pattern [6].

Effort versus model (conventions of this skill, consistent with [11]):
- Effort sets how hard a model works, not what it knows. Work that stops early and unfinished suggests effort set too low; overthinking, invented extra tasks and slow answers suggest too high.
- Diagnose before switching: if the model knew enough but did not try hard enough, raise effort; if it fails even at high effort, move to a more capable model.
- Start every model at its default effort and move one level at a time; after switching models, start again from the default, since the same level name does not mean the same amount of work on another model.
- When a new model or version ships, rerun existing tasks at lower effort; the same result may now be cheaper.
- Choose the tier with a small eval of real examples, starting from the cheapest tier and stopping at the cheapest output you would ship.

Cost and latency sizing (convention of this skill): model cost on the measured distribution of input and output tokens per task, including retries and cache behaviour, not on an average request; set latency targets on a high percentile (for example p95), not on the mean.

## 5. Prompt techniques

Pick the technique from the task, starting with the cheapest. From Anthropic's prompting guidance [7], [8]:

| Technique | Use when | Cost and caveats |
|---|---|---|
| Clear, direct instructions | Always first: state the task, the audience, the output format and the constraints explicitly; use numbered steps when order or completeness matters | A useful test is whether a colleague with no context could follow the prompt |
| Examples (few-shot) | Format, tone or structure is easier to show than to describe | Use a few (the guidance suggests 3 to 5), relevant and varied, clearly delimited; similar examples teach unintended patterns |
| Step-by-step reasoning or extended thinking | Multi-step analysis, math, code, decisions that depend on a reasoning path | Adds output tokens and latency; skip it for simple tasks and prefer general "think it through" guidance or an effort setting over hand-written step plans |
| Defined output format (template, XML or JSON) | Downstream code parses the result | An example of the format works better than an abstract description [8] |
| Schema-constrained output (structured outputs or strict tool use) | Output must always match a schema | Where the provider supports it, constrained decoding guarantees schema conformance in normal cases; refusals and responses cut off at the token limit can still break it, so check the stop reason [9] |

Conventions of this skill:
- **Put rules in the structure, not only in the prose.** A constraint the output format enforces (allowed values, required fields, no field for content that must never appear) holds better than a sentence in the role description, and code can validate it before anything is sent.
- **Keep instructions about what to do separate from data**, and keep the stable part of the prompt first so it can be cached (section 3).
- **Check each prompt change with the eval suite**; a technique that helps one model or task can hurt another.

## Sources

1. Anthropic, "Effective context engineering for AI agents": https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
2. Anthropic, "Introducing Contextual Retrieval": https://www.anthropic.com/news/contextual-retrieval
3. Anthropic documentation, Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
4. Anthropic documentation, Choosing a model: https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
5. OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
6. Anthropic, "Building effective agents" (Routing): https://www.anthropic.com/engineering/building-effective-agents
7. Anthropic documentation, Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct
8. Anthropic documentation, Increase output consistency: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency
9. Anthropic documentation, Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
10. Anthropic documentation, Programmatic tool calling: https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling
11. Anthropic documentation, Effort: https://platform.claude.com/docs/en/build-with-claude/effort
