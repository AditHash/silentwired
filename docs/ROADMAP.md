# Roadmap

The versions are learning milestones, not deadlines or release promises.

| Version | Goal | Exit criteria |
| --- | --- | --- |
| v0 | Networking and cryptography fundamentals | Explain TCP framing, WebSockets, AEAD, key exchange, identity verification; record experiments and failure cases. |
| v1 | Encrypted one-to-one relay | Two CLI clients exchange authenticated ciphertext using an evaluated established protocol implementation; wrong-key and tampering tests fail safely. |
| v2 | Reliable messaging | Offline queue, acknowledgments, retries, deduplication, reconnect and retention tests. |
| v3 | Desktop client | Local encrypted history, device key storage, identity-change handling and usable interface. |
| v4 | Mobile client | Secure storage, notifications without plaintext, device lifecycle and encrypted attachments. |
| Later | Hardening and possible beta | Independent security review, privacy controls, abuse prevention and operational readiness. |

## v0 learning sequence

1. TCP client/server, byte streams and framing.
2. Multiple clients, disconnects, backpressure and WebSocket comparison.
3. Isolated authenticated-encryption and key-exchange demonstrations.
4. Identity authentication and key-substitution threat demonstration.
5. Evaluate established messaging protocols and libraries for security properties, support, platforms and licensing.

Do not deploy v0 or use real private messages. No production stack is locked in; Node.js/TypeScript is a candidate for relay experiments.
