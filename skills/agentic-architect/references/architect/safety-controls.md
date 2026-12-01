# Safety Controls

Use this file to place controls in an LLM or agent design: which threats apply, where each control runs, what happens when a control fails, and where humans step in. Regulatory material here is design guidance, not legal advice.

## 1. Threat checklist (OWASP Top 10 for LLM Applications, 2025)

For each item, decide whether it applies, name the control, and name where it is enforced (code, infrastructure, model call, human) [1].

| Risk | Typical controls |
|---|---|
| LLM01 Prompt Injection (direct and indirect) | Separate untrusted content from instructions; least privilege; screen inputs and tool outputs; human approval for high-impact actions; adversarial testing |
| LLM02 Sensitive Information Disclosure | Minimize data sent to the model; redact or mask; access control on retrieval; output filtering; clear data-use terms |
| LLM03 Supply Chain | Vet models, datasets, plugins, connectors and packages; pin versions; keep an inventory of components |
| LLM04 Data and Model Poisoning | Provenance of training, fine-tuning and retrieval data; validation before ingestion; anomaly monitoring |
| LLM05 Improper Output Handling | Treat model output as untrusted input to downstream systems; validate against schemas; encode for the target (SQL, shell, HTML) |
| LLM06 Excessive Agency | Fewest tools, narrowest permissions, no open-ended "run anything" tools; authorization in downstream systems; approval for high-impact actions |
| LLM07 System Prompt Leakage | Keep secrets and authorization logic out of prompts; enforce rules outside the model |
| LLM08 Vector and Embedding Weaknesses | Permission-aware retrieval; tenant separation; validate documents before indexing |
| LLM09 Misinformation | Grounding in sources, citations, permission to say "I don't know", human review where errors are costly |
| LLM10 Unbounded Consumption | Rate limits, token and step budgets, timeouts, cost alerts |

## 2. Prompt injection: concrete measures

Anthropic distinguishes two threat models [2]:
- **Direct injection and jailbreaks**: the user is the adversary. Mitigations: lightweight harmlessness screens on input with a constrained output format, input validation against known patterns, system prompts that state boundaries and how to refuse, monitoring and escalation for repeat abuse.
- **Indirect injection**: the user is trusted, but content the model reads (web pages, emails, documents, tool results) carries adversarial instructions. Mitigations: deliver third-party content only as tool results, label its source, state in the system prompt that such content is data and never overrides instructions, wrap untrusted strings in structured (for example JSON) form, do not put your own instructions inside tool results, apply least privilege and sandboxing, and screen tool outputs before acting on them.

No single measure is sufficient; layer them, and assume some injections will succeed. The damage a successful injection can do is bounded by permissions, not by prompts.

## 3. Reducing confabulation

Documented techniques [3]: allow the model to say it does not know; for long documents, extract direct quotes before answering; require citations and verify each claim against a quote; compare several runs for inconsistencies; restrict answers to provided documents when that is the requirement. Confabulation is also one of the risks listed in the NIST Generative AI Profile [5].

## 4. Where controls run and how they fail

Design conventions of this skill:
- **The model's own safety behaviour is a baseline, not your policy.** Providers shape general values and refusals during training; Anthropic, for example, publishes the constitution that guides Claude's values and priorities, and it favours broad judgement over narrow rules [7]. Training has never seen your domain rules, tenant boundaries, approval limits or scripts. List every rule the application depends on and give each one an enforcement point in your own layers (prompt, validation, authorization, human review); a rule that lives in no layer is not enforced.
- **Enforce in code, not in prompts.** Authorization, limits and approvals are checked by the harness or downstream system before execution. A prompt can describe a rule; it cannot enforce it (see LLM06 and LLM07 above).
- **Fail closed by default.** If a guardrail, classifier, policy check or approval service errors or times out, the risky action does not run. Failing open is an explicit, documented exception, limited to low-impact and reversible actions, with an owner.
- **Draft and commit are separate steps** for external messages, payments, deletions, security changes and regulated actions: the model prepares, code validates, a human or a policy approves, then code executes.
- **Every tool call gets a recorded result**, including denials, timeouts and aborts, so the trace is complete and replayable.
- **Identity and tenancy come from the server.** Derive the user, role and tenant from the authenticated session, never from text in the user message or model output; treat any client-supplied tenant identifier as a selector to verify, isolate data per tenant at the storage layer, and use per-tenant credentials or keys where isolation requires it [8].
- **Pass the minimum data and keep it out of logs.** Send the model only the fields the step needs, prefer references over raw identifiers, and remove, mask or hash secrets and sensitive personal data before anything is logged; protect logs against tampering and restrict who can read them [9].

### Layers of enforcement

A convention of this skill, built on the enforcement points that agent runtimes expose (lifecycle hooks, managed settings, sandboxing) [10], [11], [12]. Rank each control by how it can be bypassed:

| Layer | Example | Holds when |
|---|---|---|
| Advisory | Instructions, project memory files, packaged procedures (skills) | The model follows them, which is usually but not always |
| Deterministic at the action | A lifecycle hook or policy check that runs before or after every matching tool call | Every action goes through the matched tool |
| Deterministic at integration | A required check on the pull request or deployment pipeline | Every change reaches the branch or environment through that pipeline |
| Organization-managed | Permission rules, hooks and server allowlists set centrally that local settings cannot widen | The managed configuration is deployed and enforced on every machine |
| Operating system or network | Sandbox with filesystem and egress allowlists, credentials withheld from the process | The sandbox initializes; make that a precondition rather than optional |

Rules that follow:
- A rule that must always hold needs at least one deterministic layer. An advisory layer makes violations rare; a deterministic one makes them close to impossible.
- Pair a check at the action with the same check at integration: an action-level check bound to file-edit tools does not fire when a shell command rewrites the file, and the integration check catches what arrived another way.
- Tool permissions and sandboxing enforce one objective at two layers. A deny on a web-fetch tool does not stop a shell command from reaching the network; an OS-level egress allowlist does. Likewise, denying file tools access to a secrets path does not stop a shell command from reading it unless the sandbox withholds it.
- Keep checks at the action fast and scoped to what changed; heavier checks (full test suite) belong at commit or integration.
- A check that only reports after the fact (a hook that runs after the edit) cannot undo the action; it can feed the failure back so the agent corrects it.

### Approval gates as code

Conventions of this skill, consistent with the draft-and-commit rule above:
- **Express each required human approval as a gate that runs before the action**: allow, ask the person running the session, or deny until an approval recorded elsewhere exists (an approved change ticket for this exact version, a release manager's sign-off). The agent must have no way to write the record the gate reads.
- **Write the deny reason for the agent and the ask reason for the person.** A denial should name the route to approval so the agent can pass it on; an ask should state what the person is approving.
- **In unattended runs nobody can answer an ask**, so treat it as a deny and decide where the approval comes from instead (for example a merged and reviewed change).
- **Tier autonomy by environment**: free in development, gated in staging, release only through the recorded approval in production; let pre-approved, rehearsed operations such as rollback through without a new approval.
- **Separate credentials and endpoints per environment.** Allowlists usually match a tool, not its arguments; one deployment endpoint per environment, each with its own scoped token, is what lets a rule tell staging from production.
- **Place non-negotiable gates in the organization-managed layer** so an individual cannot switch them off, and log every gate decision with a timestamp.

### Automatic approval by a classifier

Some agent runtimes offer a mode where a separate model reviews each proposed action and blocks the ones that escalate beyond the request (production deploys, force pushes, piping downloads into a shell, sending data out, destroying pre-existing files). A convention of this skill: such a reviewer judges intent and danger, not correctness, so pair it with a correctness gate (tests that must pass before the agent may finish), and keep a mode that skips all checks for isolated, disposable environments only.

### Shared agents with their own identity

An agent that a team uses together (in a chat channel, a ticket queue or a repository) acts as itself, not as the person who asked [13]. Conventions of this skill:
- **Give it its own account per connected system**, scoped to what the shared work needs, so every action is attributable to the agent and revocable in one place. Keep personal credentials for personal requests, with the person's consent each time.
- **Attach credentials at a boundary the model cannot read**, such as an egress proxy that matches each request against rules and injects the credential; block requests that match no rule.
- **Grant access per scope and resolve it deterministically.** When access is layered (organization, team, single channel), narrower scopes should only add; when two scopes hold a credential for the same host, define which one wins and do not fall back silently on an authorization failure.
- **Membership is the access control.** Whoever can join a space where the agent holds credentials can use them; keep elevated credentials in restricted spaces and check for external members or guests.
- **Preserve separation of duties.** If the agent authors a change on someone's request, that person must not be able to approve it alone; require a second reviewer.
- **Distinguish behaviour settings from enforced limits.** "Reply only when mentioned" is guidance the agent follows; a spend limit, an access restriction or a disabled scope is enforced.

### Access to connected systems

A convention of this skill for connectors that let a model read or write another application on a user's behalf: treat availability (organization), entitlement (role or group) and authorization (the user's own account, or central provisioning through the identity provider) as separate gates, and grant read access before write. Write access lets the model change records as the user, so give it a named risk owner's sign-off, phase it in after a workflow has shown the need, and announce reductions in access because they break workflows built on it.

## 5. Human oversight

- Route actions to a human by impact and reversibility, not by volume. OWASP recommends human approval for high-impact actions [1].
- Reviewers need to see the input, the proposed output or action, and the reason; otherwise review becomes rubber-stamping. The EU AI Act requires that people assigned to oversee high-risk systems can understand the system's capacities and limitations, remain aware of automation bias, correctly interpret output, and decide not to use it, override it or stop the system [4].
- Record who approved what, when, against which policy version.

## 6. Fairness and explainability

NIST lists harmful bias among the risks of generative AI and describes trustworthy AI as fair with harmful bias managed, accountable and transparent, and explainable [5], [6]. Conventions of this skill that make this testable:
- Look for bias in every input the system controls, not only in the model: data sources and retrieval corpus, instructions, examples, and the rules that route cases to different paths.
- Measure outcomes per relevant group, not only in aggregate; an average can hide unequal treatment.
- Log enough to reconstruct any single decision on request: inputs, retrieved context, routing choices, output, and the versions of model, prompt and tools, tied to one identifier and retained for the required period. Without reconstruction there is no reliable explanation to give an affected person, a reviewer or the team.
- Decide in advance who can ask for an explanation and what each of them needs to see.

## 7. Risk management frameworks

**NIST AI Risk Management Framework (AI RMF 1.0)** [5] organizes risk work into four functions: Govern (culture, roles, policies), Map (context and risks), Measure (analysis, assessment, tracking) and Manage (prioritized response). It describes trustworthy AI as valid and reliable, safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with harmful bias managed. The Generative AI Profile (NIST AI 600-1) lists risks specific to generative AI, including confabulation, data privacy, harmful bias and homogenization, human-AI configuration, information integrity, information security, intellectual property and value-chain and component integration [6].

Use the four functions as a coverage check: every identified risk should have an owner (Govern), a documented context (Map), a metric or test (Measure), and a response (Manage).

**EU AI Act (Regulation (EU) 2024/1689)** [4], in outline:
- Prohibited practices (Article 5).
- High-risk systems (Article 6 and Annex III) must meet requirements on risk management (Art. 9), data governance (Art. 10), technical documentation (Art. 11), record-keeping and logging (Art. 12), transparency to deployers (Art. 13), human oversight (Art. 14), and accuracy, robustness and cybersecurity (Art. 15). Deployers have their own obligations (Art. 26).
- Transparency obligations for certain systems, such as informing people they are interacting with an AI system and marking synthetic content (Art. 50).
- Separate obligations for providers of general-purpose AI models (Chapter V).
- Application is staged over several years (Art. 113). Amendments to the timeline have been proposed; check the consolidated text and current guidance before relying on any date.

Use these as a filter at design time: determine whether the use case could fall into a prohibited or high-risk category before choosing an architecture, because the answer changes logging, oversight and documentation requirements.

## 8. Compliance register (optional, for regulated or multi-team systems)

A design convention of this skill. One row per obligation:

| Obligation (source, article or control id) | Control | Where enforced | Owner | Evidence (test, log, document) | Review date |
|---|---|---|---|---|---|

A control without an owner and an evidence artifact is a claim, not a control. A compliant hosting route or certified vendor is a prerequisite, not evidence that the application meets its obligations.

## Sources

1. OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
2. Anthropic documentation, Mitigate jailbreaks and prompt injections: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks
3. Anthropic documentation, Reduce hallucinations: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
4. Regulation (EU) 2024/1689 (AI Act), official text: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
5. NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0): https://doi.org/10.6028/NIST.AI.100-1 (overview: https://www.nist.gov/itl/ai-risk-management-framework)
6. NIST AI 600-1, Generative Artificial Intelligence Profile: https://doi.org/10.6028/NIST.AI.600-1
7. Anthropic, Claude's constitution: https://www.anthropic.com/constitution
8. OWASP Cheat Sheet Series, Multi-Tenant Security: https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html
9. OWASP Cheat Sheet Series, Logging: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
10. Claude Code documentation, Hooks: https://code.claude.com/docs/en/hooks
11. Claude Code documentation, Sandboxing: https://code.claude.com/docs/en/sandboxing
12. Claude Code documentation, Deploy managed settings: https://code.claude.com/docs/en/managed-settings
13. Claude documentation, Work with Claude Tag (a shared agent in team chat channels): https://code.claude.com/docs/en/claude-tag

Product-specific detail for these patterns (hook events and exit codes, permission modes, managed settings keys): `claude-platform-2026.md`.
