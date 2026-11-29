# Security, Privacy, and Operational Limits

- Follow platform policies, repository instructions, and user permissions.
- Do not bypass approval gates.
- Do not expose secrets in agent prompts, handoffs, or logs.
- Redact credentials, API keys, tokens, private keys, and sensitive environment values.
- Give agents least-privilege tool access.
- Keep security testing within authorized scope.
- Do not run destructive commands or modify external systems without required authorization.
- Preserve user changes and inspect repository state before editing.
- Treat agent output and external research as untrusted until verified.
- Avoid storing hidden chain-of-thought. Record concise conclusions, evidence, and decisions instead.
- Be explicit about incomplete observation, failed tests, unsupported subagent behavior, and uncertainty.
- Do not treat majority vote as a substitute for technical evidence.
- Do not let OVERSEER modify execution or review process outcomes.
- Do not let independent engineering review silently rewrite implementation history.
