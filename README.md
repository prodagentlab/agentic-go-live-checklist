# 15-Point Production Agent Go-Live Checklist (v1.0)

**ProdAgentLab** | Pre-deployment security & compliance verification mapped to the OWASP Top 10 for Agentic Applications (2026) (ASI01–ASI10), ISO/IEC 42001:2023, and EU AI Act readiness.

_Count a point only if every part of it is true today and you can show evidence (a config, a log, a test run)._

## Part 1: Pre-Deploy Guardrails & Access Control

- [ ] **1. Goal Hijack Isolation (ASI01):** Untrusted ingestion sources (emails, PDFs, web content, CRM notes) are structurally separated from system directives, and state-changing tools enforce out-of-band intent checks.
- [ ] **2. Fail-Closed Tool Allowlist (ASI02):** The tool gateway enforces `default_action: deny`, strict JSON parameter schemas, read-only database bounds, and explicit outbound URL/SSRF allowlists.
- [ ] **3. Short-Lived Non-Human Identities (ASI03):** Each agent runs under a dedicated Non-Human Identity (never a shared admin credential or raw user session) with task-scoped tokens that expire in <= 900s.
- [ ] **4. MCP & Supply-Chain Pinning (ASI04):** Every external MCP server and tool manifest is pinned to an immutable SHA-256 digest and verified before execution, to block silent descriptor rug pulls.
- [ ] **5. Ephemeral Code Sandbox (ASI05):** Any agent-executed code runs in an isolated microVM or hardened container with `network_egress: deny_all` and immediate termination on blocked syscalls.
- [ ] **6. Provenance-Tagged Memory (ASI06):** Persistent RAG/vector stores enforce tenant namespace isolation, mandatory provenance tags, instruction-pattern sanitization, and expiry for unverified entries (baseline: 168h).
- [ ] **7. Authenticated Agent-to-Agent Channels (ASI07):** Inter-agent communication uses mutually authenticated endpoints and explicit delegation allowlists, not unverified peer payloads.

## Part 2: Runtime Resilience & Human Oversight

- [ ] **8. Hard Budget & Loop Circuit Breakers (ASI08):** The gateway enforces per-session token, cost, and call caps and trips a breaker on repeated policy blocks (baseline: 3 blocked calls in 300s).
- [ ] **9. Fail-Closed Policy Latency Guard (ASI02 / ASI08):** Policy-evaluation timeouts fail closed (baseline: a 250ms timeout defaults to deny); controls are never silently bypassed under load.
- [ ] **10. Anti-Fatigue HITL Controls (ASI09):** High-risk tool calls show raw JSON parameters to human approvers, require dual control above risk thresholds, and alert on rubber-stamping (dwell < 5s, or approval rate > 98% across >= 50 decisions).
- [ ] **11. Out-of-Band Kill Switch (ASI10):** Containment runs at the gateway, identity provider, and network policy layers, never through prompt instructions, with a tested time-to-contain of < 5 minutes.

## Part 3: Verification, Telemetry & Audit Readiness

- [ ] **12. Adversarial CI/CD Regression Gate (ASI01–ASI10):** Every model, prompt, or tool update passes automated multi-step agentic red-team cases covering all 10 OWASP risks in staging before promotion.
- [ ] **13. PII-Redacted Audit Trail:** Immutable gateway logs record original user-intent hashes, PII-redacted tool arguments, policy outcomes, HITL approver IDs, and dwell seconds.
- [ ] **14. Quarantine-Before-Cleanup IR Runbook:** On-call responders follow a graded L0–L5 containment ladder that snapshots memory and telemetry before resetting state, preserving forensic evidence (see EU AI Act Art. 73(6) for high-risk providers).
- [ ] **15. Regulatory & ISO Evidence Baseline:** System ownership, risk classification, ISO/IEC 42001 applicability, and statutory serious-incident clocks (2 / 10 / 15 days under EU AI Act Art. 73, for high-risk systems) are documented before launch.

## Scorecard

| Score | Verdict |
| :--- | :--- |
| **15/15** | Ready for controlled rollout |
| **10–14/15** | Fix gaps before production |
| **< 10/15** | High exposure: block go-live |

Your score: ____ / 15

---

Printable checklist, runtime YAML guardrails, and a 50-case red-team suite: [prodagentlab.com](https://prodagentlab.com)

_All numeric thresholds are recommended engineering baselines; calibrate them to your organization's risk appetite and production telemetry. This checklist is a self-assessment and engineering aid, not a certification or legal advice._
