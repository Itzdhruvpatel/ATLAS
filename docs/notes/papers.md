# Paper notes

Four papers ATLAS gets compared against. Notes come from the arXiv abstracts, read on 27 Nov 2026. I still need to read the full papers.

## AgentDojo (Debenedetti et al., 2024) arxiv.org/abs/2406.13352

- An evaluation environment for agents that call tools over untrusted data, with 97 realistic tasks and 629 security test cases.
- It is a framework, so you can add your own tasks, defenses and adaptive attacks.
- The authors found that strong models fail many tasks even with no attack present.
- Existing attacks broke some security properties, but not all of them.
- For ATLAS: Phase 1 plugs the firewall in as an AgentDojo defense and reports utility next to attack success.

## CaMeL: Defeating Prompt Injections by Design (Debenedetti et al., 2025) arxiv.org/abs/2503.18813

- CaMeL pulls the control flow and data flow out of the trusted user query, so data the agent retrieves can't change what the program does.
- Capabilities on each value enforce security policies when a tool gets called, which stops private data from leaving.
- The paper reports 77% of AgentDojo tasks solved with provable security, against 84% for an undefended agent.
- The cost: you have to rewrite the agent to run inside CaMeL's interpreter.
- For ATLAS: the origin layer asks the same question ("who chose this destination?") but works as a proxy, without rewriting the agent. Proving that difference is the wedge.

## LlamaFirewall (Chennabasappa et al., Meta, 2025) arxiv.org/abs/2505.03574

- An open-source guardrail framework with three parts: PromptGuard 2 (jailbreak detector), Agent Alignment Checks (a chain-of-thought auditor for injection and goal drift) and CodeShield (static analysis of generated code).
- The abstract makes no numeric claims. It calls PromptGuard 2 state of the art and the alignment check stronger than earlier approaches, though "still experimental".
- The build brief cites a report of over 90% attack reduction on AgentDojo. I need to confirm that figure in the full paper before I compare against it.
- For ATLAS: this is the comparison row in the Phase 1 table, and PromptGuard is a baseline for the Phase 2 classifier.
- Gap ATLAS can fill: no supply chain scan, no MCP pinning, no red team in CI.

## The Attacker Moves Second (Nasr, Carlini et al., 2025) arxiv.org/abs/2510.09023

- Adaptive attackers tuned gradient descent, reinforcement learning, random search and human-guided search against each defense's design.
- They bypassed 12 recent defenses against jailbreaks and prompt injection, with attack success above 90% for most.
- Most of those defenses had originally reported near-zero attack success.
- Lesson: a static attack list proves little. Any ATLAS number needs an adaptive attacker next to it.
- For ATLAS: Phase 4 builds an attacker that sees which layer blocked it, and the README reports rounds to first bypass, failures included.
