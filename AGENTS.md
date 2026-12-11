# Engineering instructions

- Prioritize the maintainer's learning. Explain the problem, underlying mechanism, alternatives and failure modes before implementing.
- Keep each change small, reviewable and testable. Do not scaffold an entire application or introduce dependencies without justification.
- Follow version-based branches (v0, v1, etc.). Do not create future branches prematurely.
- Keep educational cryptography and plaintext networking experiments isolated from production code; use synthetic data only.
- Use established cryptographic protocols and reviewed implementations for actual messaging. Never invent a production cipher, key exchange or ratchet.
- Never send private messaging keys or plaintext messages to the backend. Never log secrets, plaintext or tokens. Fail closed on authentication and integrity errors.
- Document design choices, threat model changes, tests and limitations. Do not claim security properties that are not verified.
- Do not add AI co-author trailers or AI attribution boilerplate to commit messages. Preserve accurate Git authorship and any required legal or license notices.
- Do not change licenses, visibility, default branch or repository settings without maintainer direction.
