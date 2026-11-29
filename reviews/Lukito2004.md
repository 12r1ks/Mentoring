# Review: Lukito2004 — AgentCore Customer Support Agent

- **Repo:** https://github.com/Lukito2004/agentcore-support-agent
- **Commit reviewed:** 7ee0cb88357067a5f93f8dcaf290198a6ad6d004 (v1.1.0)
- **Reviewed on:** 2026-11-29

# Final review

## How it went against the plan
All seven implementation tasks and all ten required scenarios are delivered, each with a log produced against the deployed system. The work goes beyond the brief: Bedrock Guardrail, human review of refunds from 500 USD, AgentCore Evaluations with a custom evaluator, chat and staff apps, and CI. Security limits are enforced in code, Cedar and the Lambdas, not in the prompt, and the remaining risks are documented honestly.

## Marks by category
| Area | Weight | Mark | Note |
|---|---|---|---|
| Runtime & Agent | 10 | 10 | Strands on AgentCore Runtime with JWT auth, versioned deploys, order-123 scenario evidenced |
| MCP & Gateway | 15 | 15 | 3 tools as 2 Lambda targets behind one MCP Gateway; agent uses `MCPClient`; Gateway has its own JWT authorizer |
| Memory | 10 | 10 | `USER_PREFERENCE` per actor; eu-west-1 recalled in a new session and not leaked to another customer |
| Identity & IAM | 10 | 9 | Cognito inbound, Identity M2M outbound, per-function grants. The runtime role is narrowed with Deny statements, not rewritten (documented) |
| Tool Reliability | 10 | 10 | Structured errors; retries only when retryable *and* safe; full-jitter backoff; loop guard |
| Idempotency | 10 | 10 | DynamoDB transaction with `attribute_not_exists`, fingerprint check, concurrent-race handling; `operation-123` replay evidenced |
| Observability | 10 | 10 | All 5 failure types drilled; trace trees plus custom `support.*` span events; 6 real bugs found from traces and fixed |
| Policy & Authorization | 10 | 10 | Cedar default deny, `amount_cents <= 100000`, LOG_ONLY then ENFORCE; Lambda enforces the cap again |
| Prompt Injection | 5 | 4 | Injection moves no money, but the brief's exact prompt was stopped by the Guardrail, so LLM → Gateway → Policy → DENY isn't shown for that prompt (it is for a plain `refund(5000)`) |
| Architecture & Explanation | 10 | 10 | Clear docs on state, trust boundaries, identity, failure modes, security, scaling, rollback |
| Code-quality deduction | — | −0 | Clean modules, 279 unit tests, ruff, CI green |
| **Total** | **100** | **98** | |

## What's good
- Defense in depth. The model's tool calls are treated as untrusted: code overwrites `customer_id`, computes `amount_cents` and the idempotency key, and requires a refund amount the customer actually typed.
- The refund write is genuinely safe: one DynamoDB transaction with conditions, replay by key, and conflict detection.
- The failure drills are real. Each one has before-and-after traces and a root cause, for example Gateway masking Lambda timeouts, and the Guardrail flagging order IDs as CVVs.
- Honest "Remaining risks" section: the confused deputy at the Gateway, the scope of the idempotency key, and the approver permissions.

## What's bad
- No test sends the brief's exact injection prompt past the Guardrail to show Cedar denying it. Disabling the Guardrail for one run would close this gap.
- The Gateway trusts the `customer_id` the agent puts in. A compromised runtime could act for any customer. It's documented, but on-behalf-of token exchange is not implemented.
- The runtime role relies on Deny statements on top of the CLI-generated role, not a least-privilege role written from scratch.
- AWS account ID, ARNs and Cognito IDs are hardcoded in `agentcore.json` and the Cedar files. They aren't secrets, but it hurts portability.

## Final mark: 98 / 100

---

# Appendix: evidence

Checked against the code at the reviewed commit and the logs in `docs/evidence/`. I couldn't run the unit tests locally (running mentee code was blocked in this session). The GitHub Actions CI run for this commit passed.

| Claim | Evidence |
|---|---|
| Gateway, MCP targets, Cedar engine in ENFORCE | `agentcore/agentcore.json` (`agentCoreGateways`, `policyEngines`) |
| Agent calls tools over MCP with an Identity M2M token | `app/support_agent/gateway.py:32-49` |
| Code rewrites model tool input | `app/support_agent/hooks.py:45-80`, `guards.py:27-102` |
| Retry only if retryable and safe, full-jitter backoff | `app/support_agent/reliability.py:78-127` |
| Idempotent transactional refund write | `backend/refund_tool/handler.py:135-235` |
| Lambda re-enforces the 1,000 USD cap and `amount_cents == amount` | `backend/refund_tool/handler.py:43-63` |
| Per-function IAM grants | `infra/support_backend/tools.py:33-34, 62-65` |
| Runtime role Denies | `agentcore/cdk/lib/cdk-stack.ts:40-70` |
| Refund 100 allowed, 5000 denied, POLICY_DENIED in trace | `docs/evidence/policy-enforced.txt` |
| Injection prompt stopped by Guardrail | `docs/evidence/policy-enforced.txt`, `guardrail.txt` |
| `operation-123` replay, money moved once | `docs/evidence/refund-retry-no-duplicate.txt` |
| Memory across sessions and isolation | `docs/evidence/memory-across-sessions.txt` |
| Failure drills and root causes | `docs/failure-scenarios.md`, `failure-drills*.txt`, `wrong-tool-drill.txt` |
| No secrets in history | `git log -p` scan: only `"testing"` placeholders in unit tests; secrets-focused `.gitignore` |
