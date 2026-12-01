# Lifecycle and Operations

Use this file for the work around the design: turning requirements into constraints, checking feasibility, explaining decisions, operating the system after launch, handing it over and showing its value. Guidelines marked as conventions are design choices of this skill; the others cite their sources.

## 1. Requirements and assumptions

Conventions of this skill:
- Treat descriptive wishes ("fast", "simple", "safe") as prompts for more questions, not as requirements. Keep asking until each one becomes a constraint that can be tested and has a bound.
- Ask explicitly about what the system must never do, what it may cost (latency, money, volume) and what it must be able to prove; these rarely come up unprompted and are the most expensive to discover late.
- Record every requirement with its source. Anything the design relies on that nobody stated is an assumption: label it, give it an owner and a date by which it is confirmed or dropped.
- Finish the questions before proposing an architecture; a confident sketch tends to end the discovery that would have changed it.

## 2. Feasibility before design

A convention of this skill. Before committing to a design, check the use case against what models do poorly and state which constraint decides the outcome:
- Input size against the context budget, and whether progressive loading or retrieval is needed (`context-retrieval-caching.md`).
- Knowledge the model cannot have: private, recent or live data, and whether retrieval or a tool call can supply it within the latency budget.
- Variability of output against the tolerance for error, and whether validation, evals or human review can close the gap (`evals-and-production.md`, `safety-controls.md`).
- Cost and latency at production volume, not at prototype volume, including retries, reasoning tokens and cache behaviour.

Report the result as one of: viable as described, viable only with named controls, or not viable until a named constraint changes. Name the deciding constraint in every case.

## 3. Explaining decisions

A convention of this skill, using the decision record in `review-checklist.md`: present each significant choice with what it gains, what it costs (at expected production volume), what it would cost to undo once other parts depend on it, and its effect on compliance. Lead with the business consequence and state the limits honestly; an approval given without the cost of reversal is not an informed approval.

## 4. Service levels and monitoring

From Google's Site Reliability Engineering guidance:
- Separate indicators (what is measured), objectives (target values) and agreements (the commitment, including what happens when it is missed). Choose indicators from what users care about, not from what is easy to measure, and use percentiles rather than averages for latency [1].
- An error budget (the tolerated rate of misses against an objective) turns reliability into a decision rule for how much change to ship [1].
- Monitor latency, traffic, errors and saturation; alert on symptoms rather than causes; every alert that pages a person must require human judgement and be actionable [2].
- Alert on how fast the error budget is being consumed, with a fast tier for sudden failures and a slow tier for gradual degradation [3].

Conventions of this skill for LLM systems:
- Add model-specific indicators: quality score on a sampled share of production traffic graded by the eval suite, cost per task, cache hit rate, refusal and fallback rates, and the rate of human overrides.
- Treat slow quality drift as a first-class alert; it rarely crosses an error-rate threshold.
- Before launch, map each indicator to a threshold, an owner and a required action, including which ones escalate beyond the engineering team.
- Some reviews must run on a calendar regardless of metrics (for example periodic audits required by a regulation or contract); schedule them as part of the same plan.
- Give the budget owner a cost forecast at production volume and the spend controls (caching, model tiering, limits, alerts) before the first invoice.

### Statistical triggers and tiered autonomy

When an agent is started by a monitoring signal instead of a person, detection must stay deterministic and the agent's autonomy must scale with the strength of the signal. Control charts from statistical process control give the baseline [9]:
- Compute a rolling baseline (for example the mean and standard deviation σ of the last 30 days of hourly readings) and express each new reading as a distance from it.
- Under a normal distribution, about 1 reading in 6 lands above 1σ, 1 in 44 above 2σ and 1 in 740 above 3σ by chance; with hundreds of readings a month, even a 3σ threshold trips occasionally on noise.
- Run rules catch slow drift that never crosses a high threshold, for example four of the last five readings above 1σ, or eight in a row above the mean (the Western Electric rules) [9].

Conventions of this skill:
- **Keep detection in code**: a versioned, unit-tested script decides the tier; no model is involved in deciding that something is wrong.
- **Map tiers to permissions in versioned configuration**: the lowest tier only logs; the middle tier (including drift rules) starts the agent read-only to diagnose; the top tier lets it act only through gated routes, such as opening a change request or triggering a runbook approved in advance (rollback).
- **The agent's output is a structured problem statement** (anomaly with evidence, proposed outcome, affected systems, open questions, actions already taken) that enters the normal triage queue. People triage the work instead of having to start it.
- **Dismissals tune the bands**, and each fixed incident adds a regression eval (`evals-and-production.md`).
- Measure the time from breach to a triaged problem statement, the share of findings that become merged fixes, and repeat incidents of the same class.

The same tiering applies to triggers other than metrics (a ticket, a chat message, a schedule): read-only diagnosis by default, actions only through routes approved in advance, a person approving anything irreversible.

## 5. Handover documentation

Decision records capture the context, the decision and its consequences, so later readers understand why the system is shaped as it is [4], [5]. Conventions of this skill:
- Write for three readers: the engineer who inherits the system, the reviewer who checks controls, and the original author returning months later.
- Record the alternatives that were rejected and why, date every decision, label assumptions as assumptions, and give open items an owner.
- Keep the compliance register (`safety-controls.md` §8) with live links to evidence; a statement that a control exists is not evidence.
- Completeness test: a competent engineer who was not involved can make a safe change after reading the documentation.

## 6. Showing value

Conventions of this skill:
- Pick the business metric the use case is meant to move and measure its baseline before launch; without a baseline there is no result to report.
- Measure the same metric after launch with the same definition, and name the control that makes the comparison verifiable (logs, records, sampling method).
- Name who owns the measurement after the project team leaves, and note which parts of the design can be reused elsewhere.
- Technical health metrics show that the system runs; they do not show what it is worth.

## 7. Hosting routes and data residency

Dated content: provider behaviour changes; verify against current documentation.
- When a workload uses more than one model provider or hosting route, document which route serves which task and why, with its authentication, logging and failure behaviour, before integration starts (convention of this skill).
- Set the processing region explicitly. Default or global routing can process requests outside the intended jurisdiction: on AWS Bedrock, global inference profiles route to regions worldwide, while geographic profiles stay within a geography and are the documented choice for residency requirements [6]; Google Vertex AI states that endpoints alone do not guarantee data residency or in-region processing and points to multi-region endpoints for jurisdictional processing [7].
- Confirm that logs, caches, traces and backups stay within the same boundary as the requests.

## 8. Operational support

- Turn recurring incidents into runbooks that connect a symptom to its likely cause in the architecture and to a first action, plus an escalation path for what the runbook does not cover (convention of this skill).
- Run blameless postmortems and track their follow-up actions [8]; feed each production failure into the eval suite (`evals-and-production.md` §6).
- When quality degrades without a code change, check what else changed: model version, prompt, retrieval corpus, tool behaviour or input mix.

## 9. Team adoption

Conventions of this skill:
- Start every team from a shared, versioned baseline configuration (instructions, tools, permissions) rather than individual setups that drift apart.
- Distribute reusable procedures through a channel that supports versioning, targeting and rollback, chosen by who needs them: everyone, specific groups, one repository, or other software calling them.
- Set spend controls (default models, allowed models, per-user and per-team limits, alerts) with the rollout, not after it.
- Roll out through a few people per team who prove the workflow first, then expand in stages.
- Hold AI-assisted code to the same bar as any other code before it ships: tests that pass and cover the requirement, a security review, readable and conventional code, and an author who can explain what it does and why.
- Widen in rings: a pilot space the platform team uses itself, then one team with real work, then the rest; move to the next ring only when the previous one has become uneventful.

## 10. Organization rollout decisions

Conventions of this skill for rolling out a model platform to many people. Each decision has an owner and is recorded before access is granted.

**Visibility and retention, decided before first access.** Gaps in the record between first access and the day recording starts cannot be filled later.
- Separate three records: conversation content (what was said and shared), audit metadata (who did what and when) and operational telemetry (how the system runs). Metadata cannot answer a request for content.
- Route the content record into a review process that already exists (security monitoring, eDiscovery) with a named reader; a record nobody reviews is not a control.
- Retention is usually organization-wide, so the strictest group's requirement applies to everyone; shortening it deletes history irreversibly, so agree on it once with the owner of the data policy.
- Where content must never reach the model, propose a pre-inference allow-or-deny check rather than relying on retention after the fact; data that must be fully separated belongs in a separate tenant, not in a retention setting.

**Spend governance.**
- Set defaults before caps: the default model and effort level drive most consumption because most people never change them, so a mid-range default and per-role effort limits move more spend than any cap.
- Treat a cap-increase request as a prompt to look: check whether the spend comes from an expensive default on routine work (fix the setting) or from a cap set below real need (re-base the cap).
- Review on a cadence in both directions (who hits caps, who under-uses them), more often during rollout, and give regulated groups their own review and owner.
- Agentic and scheduled work keeps consuming while nobody watches; make reviewing and retiring scheduled tasks a habit.

**Governance of shared customizations** (packaged procedures, plugins, shared workspaces, organization-wide instructions). Unmanaged sharing produces near-duplicate procedures, untested workflows that others assume were reviewed, and sensitive workspaces shared too widely. Decide who may build, who may share with individuals or groups, and how something becomes organization-wide:

| Posture | Fits when | Typical settings |
|---|---|---|
| Open build, reviewed spread | You want experimentation and have a group that can vet what spreads | Personal building and sharing on; publishing to everyone requires review; no self-approval |
| Centralized | A staffed central team already owns internal tooling | Sharing off; only administrators publish |
| Fully open | Small or high-trust organization | All sharing on; publishing unreviewed |

Loosening is free; tightening is not symmetric. Making shared workspaces private reaches existing ones, while a stricter publishing rule usually leaves already published items in place, so review the ones in heavy use against the new rule.

## Sources

1. Google, Site Reliability Engineering, "Service Level Objectives": https://sre.google/sre-book/service-level-objectives/
2. Google, Site Reliability Engineering, "Monitoring Distributed Systems": https://sre.google/sre-book/monitoring-distributed-systems/
3. Google, The Site Reliability Workbook, "Alerting on SLOs": https://sre.google/workbook/alerting-on-slos/
4. Michael Nygard, "Documenting Architecture Decisions" (2011): https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
5. Architectural Decision Records (community resources): https://adr.github.io/
6. AWS documentation, Amazon Bedrock cross-Region inference: https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html
7. Google Cloud documentation, Vertex AI generative AI locations: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/locations
8. Google, Site Reliability Engineering, "Postmortem Culture: Learning from Failure": https://sre.google/sre-book/postmortem-culture/
9. NIST/SEMATECH e-Handbook of Statistical Methods, Univariate and Multivariate Control Charts (control limits and run rules): https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc3.htm

Product-specific detail for rollout decisions on Claude plans (connector gates, content record, retention, spend and sharing controls): `claude-platform-2026.md`.
