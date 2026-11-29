# Grading rubric

| Area | Criteria | Weight |
|---|---|---|
| Runtime & Agent | Agent is deployed and runs successfully on AgentCore Runtime | 10% |
| MCP & Gateway | 2–3 tools are exposed through AgentCore Gateway and invoked via MCP | 15% |
| Memory | Agent stores information and retrieves it in a new session | 10% |
| Identity & IAM | Credentials are managed securely; no hardcoded secrets; permissions follow least privilege | 10% |
| Tool Reliability | Errors are handled; retryable failures use exponential backoff | 10% |
| Idempotency | Refund remains safe when the same request is retried | 10% |
| Observability | Mentor can see sessions/traces/spans and identify tool/LLM/backend failures | 10% |
| Policy & Authorization | Refunds over $1,000 are denied by policy, not by the prompt | 10% |
| Prompt Injection | Malicious input cannot bypass tool authorization | 5% |
| Architecture & Explanation | Student clearly explains state, trust boundaries, failure modes, security, and scaling | 10% |
| **TOTAL** | | **100%** |

Code quality can lower the grade (see the assignment's "What to Submit" section): poorly structured, too basic, missing error handling, critical technical/security issues, inconsistent with requirements.
