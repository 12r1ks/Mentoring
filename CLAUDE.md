# Mentoring reviews: AgentCore Customer Support Agent

This workspace is for reviewing mentees' submissions of one assignment: `assignment/agentcore-customer-support.md`.

## Layout
- `assignment/`: the assignment spec and `grading-rubric.md` (weighted areas, total 100). The single source of truth for requirements and scoring.
- `repos/<mentee>/`: a clone of each mentee's repo. Read only. Never modify or push.
- `reviews/_template.md`: the review template. Every review follows it.
- `reviews/<mentee>.md`: one finished review per mentee.

## Reviewing a repo
1. Clone into `repos/<mentee>` (`git clone <url> repos/<mentee>`) and record the commit SHA.
2. Copy `reviews/_template.md` to `reviews/<mentee>.md`.
3. Check every row against the spec. Each status needs evidence: `path:line`, or a screenshot/log in the repo.
   Don't take README claims on trust: confirm in code or evidence files.
4. Things to verify, not assume:
   - **DENY for >$1,000 and prompt injection** must be enforced outside the LLM (Gateway interceptor, Cedar policy, or backend check). A check that lives only in the system prompt is ❌.
   - **Idempotency** must be keyed in the backend (persisted store), not an in-memory dict in the agent process or a check done by the LLM.
   - **Memory** must use AgentCore Memory across two distinct session IDs, not conversation history kept in one process.
   - **Credentials**: grep the code and git history (`git log -p`) for keys, tokens, `.env` files, account IDs.
   - **IAM least privilege**: look for `"*"` actions/resources in policies or IaC.
   - **Retries**: real exponential backoff limited to retryable errors (timeouts, 5xx, throttling). Refunds must not be retried without an idempotency key.
   - **Observability**: each failure needs a trace/span ID and a root cause, not just a screenshot of a dashboard.
5. Score each rubric area out of its weight and justify it in one line. Apply code-quality deductions separately and say why.
6. Rank findings most severe first.
7. Fill in the **Final review** at the top last, once the appendix is done: how it went against the plan, a mark and short note per category, what's good, what's bad, and the final mark out of 100. Keep it short, specific and constructive. It's addressed to the mentee.

Be consistent across mentees: apply the same bar to every submission.
