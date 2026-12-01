# Review Checklist and Decision Records

Use this file to review a design or an existing system, and to record decisions that are costly to reverse. The checklist is an original synthesis; each group points to the file and sources that justify it.

Answer each item yes, no or not applicable. For every "no", give the consequence, an owner and a fix. Report blocking items first.

## Group 1: Scope and ownership (see `patterns-and-decomposition.md`)

- [ ] Each step has an owner: code or existing system, model, or human.
- [ ] Deterministic rules, exact calculations, authorization and live state are handled by code or systems, not by the model.
- [ ] The model's output is validated before any downstream system uses it.
- [ ] The simplest pattern that could work was considered first, and each move to a more complex pattern names its evidence.
- [ ] An agent is used only where the path cannot be enumerated and errors are recoverable; a multi-agent design is justified by context or permission limits, not by preference.
- [ ] Any framework in use is understood well enough to debug the prompts and calls it makes.
- [ ] Every requirement traces to a source; unconfirmed assumptions are labelled with an owner (see `lifecycle-and-operations.md`).
- [ ] Feasibility was checked against context size, missing knowledge, error tolerance and cost at production volume, and the deciding constraint is named.
- [ ] In fan-out designs, synthesis checks that every dispatched unit returned, and missing or failed units are retried or reported.
- [ ] Work is delegated to sub-agents only where the intermediate work does not matter to the main thread; delegated workers have a defined output format and the fewest tools, and parallel sessions are isolated and split by the files they touch.

## Group 2: Tools and context (see `context-retrieval-caching.md`)

- [ ] Tools are few, clearly named, namespaced, typed and documented; no open-ended "run anything" tools.
- [ ] Tool results are concise, high-signal, paginated or truncated, and errors explain how to recover.
- [ ] Live state comes from tool calls; retrieval is used for stable knowledge only.
- [ ] Context carries only what the current step needs; long tasks use compaction, notes or sub-agents deliberately.
- [ ] Prompt prefix is ordered for caching (stable content first); cache hit rate is measured.
- [ ] Model per step is chosen and confirmed by evals; cost is modelled on the token distribution, latency on a high percentile.
- [ ] Prompt technique matches the task (instructions first, examples for format, reasoning only where it helps); hard rules are enforced by the output structure and validated in code.
- [ ] Chunking follows document structure, the index type follows the query mix, and a retrieval eval exists.
- [ ] Tool descriptions say when not to use each tool, overlapping tools are merged, and tool selection is measured with a labelled eval.
- [ ] Input tokens per request are measured, and caching or code-side aggregation of tool results is applied to the part that dominates.

## Group 3: Safety (see `safety-controls.md`)

- [ ] Each OWASP LLM Top 10 item is marked applicable or not, with a control and its enforcement point.
- [ ] Untrusted content (web, email, documents, tool results, connector output) is separated from instructions and labelled.
- [ ] Permissions follow least privilege; side effects are authorized in code, outside the model.
- [ ] Guardrail failures fail closed; any fail-open exception is documented with owner and scope.
- [ ] Draft and commit are separate for external, financial, destructive or regulated actions.
- [ ] Human reviewers see input, proposed action and reason; approvals are recorded.
- [ ] Regulatory classification (for example under the EU AI Act) was checked before the architecture was fixed.
- [ ] Every domain rule has an enforcement point in the application; none relies on the model's general safety training.
- [ ] Identity and tenant come from the authenticated session; sensitive data is minimized in context and removed or masked before logging.
- [ ] Outcomes are measured per relevant group, and any single decision can be reconstructed from the logs.
- [ ] Every rule that must always hold has a deterministic enforcement layer, backed by a second check where the first can be bypassed (for example shell writes versus file-edit hooks, tool denies versus network egress).
- [ ] Required human approvals are gates in code that read records the agent cannot write; unattended runs treat a pending approval as a denial; autonomy and credentials are separated per environment.
- [ ] Shared agents act under their own scoped accounts, with credentials kept outside the model's reach, deterministic scope resolution and a second reviewer for changes they author.

## Group 4: Evals and operations (see `evals-and-production.md`)

- [ ] Success criteria are specific and measurable, with thresholds tied to a requirement.
- [ ] A regression suite gates changes to model, prompt, tools, retrieval and context assembly.
- [ ] Graders are calibrated; model-based graders are checked against human judgement.
- [ ] Model versions are pinned where the provider allows it.
- [ ] Traces record every model and tool call with versions, tokens, latency and cost.
- [ ] Timeouts, bounded retries, idempotent side effects and per-task budgets are in place.
- [ ] Rollout is staged (shadow or small share first) and production failures feed new eval tasks.
- [ ] Errors are classified before retry; a circuit breaker and a tested fallback exist for the model provider and slow tools; truncation at the token limit is handled.
- [ ] Online experiments define the primary metric, guardrail metrics and sample size before they start.
- [ ] Service objectives come from user-relevant indicators; each indicator has a threshold, owner and action, including alerts for slow quality drift.
- [ ] A baseline of the target business metric was measured before launch.
- [ ] Changes to agent configuration (instructions, procedures, hooks) run a regression suite that replays real tasks with the agent kept away from its own checks; each incident adds an eval.
- [ ] Unattended runs are verified from the change itself, through checks the agent cannot skip or edit, and by a reviewer context that did not produce the work.
- [ ] Monitoring-triggered agents use deterministic detection, and their permissions scale by tier from logging to read-only diagnosis to pre-approved routes.

## Group 5: Governance (only for regulated, high-impact or multi-team systems)

- [ ] Every risk has an owner, a context description, a metric or test, and a response (NIST AI RMF Govern, Map, Measure, Manage).
- [ ] Obligations are tracked in a register with control, owner and evidence.
- [ ] Decisions that are costly to reverse have a decision record, including rejected alternatives.
- [ ] Reviews required on a schedule (audits, residency confirmation) are planned independently of metrics.
- [ ] Processing region is set explicitly for every hosting route, and logs, caches and backups stay within the same boundary.
- [ ] Documentation lets an engineer who was not involved make a safe change.
- [ ] For organization rollouts: the content record, retention window, spend defaults and sharing posture were decided with their owners before first access.

## Decision record template

Based on the architecture decision record format described by Michael Nygard [1], with fields added for LLM systems. Write one per decision that would be expensive to reverse; keep it short.

```markdown
# <number>. <short decision title>

Date: <YYYY-MM-DD>
Status: proposed | accepted | superseded by <number>

## Context
The forces at play: requirement, constraint, measured evidence.

## Options considered
- <simpler option>: why it was insufficient (cite the eval or requirement).
- <chosen option>
- <other option>: why rejected.

## Decision
What we will do, in active voice.

## Consequences
- Benefits and costs, including cost at expected production volume.
- Reversal cost: what it would take to undo once the system depends on it.
- Controls and eval gate tied to this decision.
- Owner and review date.
```

## Sources

1. Michael Nygard, "Documenting Architecture Decisions" (2011): https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
2. Anthropic, "Building effective agents": https://www.anthropic.com/engineering/building-effective-agents
3. OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
4. NIST AI 100-1, AI Risk Management Framework: https://doi.org/10.6028/NIST.AI.100-1
5. Anthropic, "Demystifying evals for AI agents": https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
