# A grouping of the records by contribution

This is my own grouping, based on the abstracts and publisher pages summarised in [records.md](records.md). It is a reading aid, not an established taxonomy from the literature. A record can sit in more than one group. Numbers refer to records.md. I list a record only where its summary supports it.

## 1. Overviews, surveys and concept papers
What a harness is and how to organise its parts.
- 1: coding-agent harness design organised around feedforward guidance, feedback sensors and context isolation (conceptual).
- 20: survey of agent systems with harness engineering (workflows, memory, skills, orchestration, joint model-harness optimisation).
- 32: review proposing "loop engineering" with an architecture and pattern taxonomy.
- 13: book chapter on agent harness engineering (abstract only checked).
- 18: survey of AI coding agents (context, planning, tools, coordination, oversight).
- 17: older survey of LLM multi-agent systems (background, not an exact-term harness paper).

## 2. Control loop and verification
Who owns the loop, and how outputs are checked.
- 22: moves the repair loop into explicit harness-owned stages for small models.
- 2: Plan-Execute-Verify-Refine visualisation harness with rendered-image checks and recovery routing.
- 5: evolves harness components with an independent judge and regression checks.
- 6: deterministic checks, debate, failure memory, runtime checkpoints and audit logs for CFD workflows.
- 7: separates a frozen agent from a verifiable, non-learned kinematic harness.
- 14: execution constraints around multimodal decisions in smart agriculture (theoretical architecture).
- 21: maps search-control failures (revisiting failed solutions, exiting early) to harness mechanisms.

## 3. Memory, context and state
- 23: harness-managed virtual memory with typed pages and validated writeback.
- 16: survey of LLM memory mechanisms (adjacent infrastructure).
- 4: four-part harness with a guardrail and a cross-session knowledge-refinement loop.
- 9: network-automation agent with tools, skills, persistent memory and digital-twin validation.

## 4. Tools, portability and coordination
- 3: portable context-agent-tool layer, tested with 22 local models.
- 29: planning decoupled from the scaffold, because models tuned on one scaffold degrade on others.
- 25: pre-execution coordination so one tool result can serve several agents (poster).
- 38: layer connecting agents to formal-methods tools (details not recovered).
- 19: MCP-based framework mapping geographic services to agent capabilities.

## 5. Domain-specific harnesses
Applications, mostly with small or demo-scale evidence. See each summary for scope.
- 2 (data visualisation), 6 (CFD), 7 (robots), 8 (access-control testing), 9 (wireless networks), 10 (operations), 14 (agriculture), 19 (GIS), 21 (GPU kernels), 22 (repository repair), 24 (database functions), 26 (work-zone traffic, Chinese-language).

## 6. Evaluation, benchmarks and observability
Includes evaluation harnesses, kept separate from harnesses that run agents.
- 12: reproducible evaluation protocol for multi-agent tool-use harnesses.
- 11: visualising agent trajectories.
- 33: evaluation harness for an intrusion-detection agent (SecHarness).
- 34, 36, 37: evaluation frameworks in bookkeeping, cyber deception and malware (tangential).
- 35: exploratory comparison where three of four models did worse inside an agent harness than in a plain command line (shows harness choice can matter; not a harness proposal).
- 10: reports results across nine models and two harnesses.

## 7. Safety, oversight and human control
- 15: argues for an autonomy safety harness in self-driving laboratories.
- 31: editorial on human-in-the-loop control of agent harnesses (no abstract available, title and type only).
- 30: evolutionary search over multi-agent scaffolds, looking at safety and capability trade-offs.
- 7 and 4: safety constraints and guardrails built into the harness.

## Not placed
- 27: prompt-to-feature attribution for generated UI; harness engineering is the workshop theme, not the paper's contribution.
- 28: proceedings record for a workshop on harness engineering for generative UI. A container, not a paper.
